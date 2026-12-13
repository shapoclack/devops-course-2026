# monitoring — стек наблюдаемости для VM devops-vm

Мониторинг сервера и Docker-контейнеров: Prometheus собирает метрики,
Grafana их визуализирует. Разворачивается через Docker Compose на VM.

Практическая работа № 14, дисциплина «Инструменты DevOps».

## Состав стека

| Сервис | Порт (только loopback) | Назначение |
|---|---|---|
| Node Exporter | 127.0.0.1:9100 | метрики ОС: CPU, RAM, диски |
| cAdvisor | 127.0.0.1:18080 | метрики контейнеров |
| Prometheus | 127.0.0.1:9090 | сбор, хранение временных рядов, PromQL |
| Grafana | 127.0.0.1:3000 | дашборды |
| monitoring-demo | — | учебный контейнер для нагрузочного теста (0.5 CPU, 128 МиБ, без сети) |

Prometheus работает по модели **pull**: опрашивает `/metrics` каждого источника
каждые 15 секунд. Grafana не собирает метрики — только запрашивает Prometheus.

## Файлы

| Файл | Назначение |
|---|---|
| `compose.yml` | пять сервисов, два именованных тома |
| `prometheus.yml` | интервал опроса, retention 7 дней / 1 ГБ, три job |
| `datasources.yml` | провижининг источника Grafana с фиксированным `uid: prometheus-lab` |
| `dashboard.json` | экспортированный дашборд «DevOps VM — Фролов», 5 панелей |

## Требования

- Ubuntu Server 24.04, обычный (rootful) Docker с `/var/lib/docker`
- Docker Compose V2 (2.15+)
- 2 vCPU, 4 ГиБ RAM, не менее 4 ГиБ свободного места
- Свободные порты 3000, 9090, 9100, 18080

## Запуск

```bash
# 1. Каталог проекта на VM
mkdir -p ~/monitoring && cd ~/monitoring
# скопировать сюда compose.yml, prometheus.yml, datasources.yml

# 2. Проверить конфигурацию до запуска
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml

# 3. Запустить
sudo docker compose up -d
sudo docker compose ps          # ожидается 5 контейнеров

# 4. Убедиться, что порты слушают только loopback
sudo ss -tlnp | grep -E ':(3000|9090|9100|18080)\b'
# каждая строка должна содержать 127.0.0.1, а не 0.0.0.0
```

## Доступ с управляющего узла

Порты привязаны к `127.0.0.1` VM, поэтому нужен SSH-туннель:

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<адрес-VM>
```

Затем в браузере: http://127.0.0.1:9090 (Prometheus) и http://127.0.0.1:3000 (Grafana).

Первый вход в Grafana: `admin` / `admin`, после чего **обязательно** задать новый пароль.

## Импорт дашборда

`dashboard.json` содержит запросы и разметку, но не исторические значения метрик.
Импорт: **Dashboards → New → Import → Upload JSON file**.
Дашборд ожидает источник с `uid: prometheus-lab` — он создаётся автоматически
из `datasources.yml` при старте Grafana.

## Запросы PromQL

```promql
# доля времени CPU VM, не относящаяся к idle (усреднение по логическим CPU)
100 * (1 - avg(rate(node_cpu_seconds_total{job="node",mode="idle"}[1m])))

# доля занятой RAM VM (MemAvailable, а не MemFree)
100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})

# CPU контейнеров, % от одного логического ядра (может быть >100%)
100 * sum by (name) (rate(container_cpu_usage_seconds_total{job="cadvisor",name!=""}[1m]))

# рабочий набор памяти контейнеров, МиБ
sum by (name) (container_memory_working_set_bytes{job="cadvisor",name!=""}) / 1024 / 1024

# состояние источников: 1 — последний опрос успешен, 0 — отказ
up
```

`rate(...[1m])` требует минимум двух измерений в окне — сразу после запуска
панель CPU может быть пустой. Это не ошибка.

## Нагрузочный эксперимент

Внутри контейнера `monitoring-demo` (ограничен 0.5 CPU и 128 МиБ):

```bash
sudo docker compose exec -T -d demo python -c '
import time
buf = bytearray(64 * 1024 * 1024)
for i in range(0, len(buf), 4096): buf[i] = 1
end = time.monotonic() + 120
while time.monotonic() < end: pass'
```

Разовый снимок потребления: `sudo docker stats --no-stream monitoring-demo`.

CPU контейнера растёт примерно до его лимита (≈50 % одного ядра), CPU всей VM —
примерно на вдвое меньшее значение на двухъядерной машине: это разные знаменатели,
а не противоречие.

## Диагностика

| Симптом | Причина и что проверить |
|---|---|
| Порт 3000 не слушается сразу после `up -d` | Grafana регистрирует плагины 30–60 с. Опрашивать `/api/health`, не перезапускать |
| Панель CPU пуста сразу после старта | `rate()` нужно два измерения. Подождать один `scrape_interval` |
| Target DOWN | Экспортёр остановлен или неверен адрес. `compose ps -a`, `/targets`, `/metrics` |
| `up=1`, но нет метрик контейнера | cAdvisor не распознал Docker/cgroups. Логи cAdvisor, монтирования, `privileged` |
| CPU контейнера >100 % | Процент от одного ядра, не от всей VM |
| Дашборд пропал после `down` + `up` | Том Grafana не подключён или применён `down -v` |

## Хранение данных

Два именованных тома: `prometheus-data` (база временных рядов) и `grafana-data`
(база Grafana с дашбордами и пользователями). Они переживают `docker compose down`
и пересоздание контейнеров. Команда `docker compose down -v` удаляет тома вместе
с данными — применять только осознанно.

Тома **не** хранятся в Git: они содержат базу метрик и учётные данные.
В репозитории лежат только конфигурационные файлы и экспортированный JSON дашборда.

## Безопасность

Все четыре интерфейса слушают только `127.0.0.1`. Публикация портов мониторинга
в сеть недопустима: метрики раскрывают имена контейнеров и сведения об инфраструктуре.

cAdvisor запущен с `privileged: true`, `cgroup: host` и монтированием Docker socket.
Это даёт широкие полномочия на узле: флаг `:ro` ограничивает монтирование, но не
возможности Docker API. Конфигурация допустима только на выделенной учебной VM.
