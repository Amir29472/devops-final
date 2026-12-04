# DevOps Final Project

## Описание

Node.js-приложение с Docker Compose, CI/CD
и мониторингом через Prometheus и Grafana.

Приложение предоставляет три HTTP-маршрута, экспортирует
метрики в формате Prometheus, автоматически проверяется
через GitHub Actions, а после слияния Pull Request в `main`
его Docker-образ публикуется в GitHub Container Registry.

## Стек технологий

- Node.js 20
- Express
- prom-client
- Docker
- Docker Compose
- GitHub Actions
- GitHub Container Registry
- Prometheus
- Grafana

## Структура проекта

```
devops-final/
├── .github/
│   └── workflows/
│       └── ci-cd.yml          # CI/CD pipeline (lint, test, build-and-push)
├── app/
│   ├── src/
│   │   ├── app.js             # Express-приложение и метрики
│   │   └── server.js          # Запуск HTTP-сервера
│   ├── tests/
│   │   ├── app.test.js        # Тесты маршрутов
│   │   └── postgres.test.js   # Тест подключения к PostgreSQL
│   ├── Dockerfile             # Образ приложения
│   ├── .dockerignore
│   ├── eslint.config.cjs
│   └── package.json
├── prometheus/
│   ├── Dockerfile
│   └── prometheus.yml         # Конфигурация сбора метрик
├── docker-compose.yml         # app + prometheus + grafana
└── README.md
```

## Маршруты

- `GET /` — имя проекта (`DevOps Final Project`)
- `GET /health` — статус приложения (`{"status":"ok"}`)
- `GET /metrics` — метрики Prometheus (`http_requests_total`, `process_resident_memory_bytes` и др.)

## Локальный запуск

Требования: Docker Desktop (Linux-контейнеры), порты 3000, 9090 и 3001 свободны.

1. Проверить конфигурацию Compose:

   ```powershell
   docker compose config --quiet
   ```

2. Собрать и запустить стек:

   ```powershell
   docker compose up -d --build
   ```

3. Открыть адресы:

   | Сервис     | Адрес                          |
   |------------|--------------------------------|
   | Приложение | http://localhost:3000          |
   | Prometheus | http://localhost:9090/targets |
   | Grafana    | http://localhost:3001         |

   Учётные данные Grafana: `admin` / `admin` (при первом входе
   Grafana предложит сменить пароль).

## CI/CD

Workflow `.github/workflows/ci-cd.yml` содержит три job:

| Job             | Когда запускается                       | Что делает                                             |
|-----------------|-----------------------------------------|--------------------------------------------------------|
| `lint`          | push и pull_request в `main`/`develop`  | Устанавливает Node.js 20 и запускает ESLint             |
| `test`          | после успешного `lint`                  | Поднимает PostgreSQL 16 и запускает `npm test`          |
| `build-and-push`| только push в `main` после `test`       | Собирает образ и публикует в GHCR (теги `latest`, `sha-<hash>`) |

Публикация использует встроенный `GITHUB_TOKEN`, отдельные секреты
не требуются. На Pull Request job `build-and-push` намеренно
пропускается.

## Мониторинг

- Prometheus собирает метрики с target `app:3000` (маршрут `/metrics`) каждые 15 секунд.
- В Grafana добавлен data source **Prometheus** с URL `http://prometheus:9090`.
- Дашборд **DevOps Final Monitoring** содержит две панели:
  - `HTTP requests per second` — запрос `rate(http_requests_total[5m])`
  - `Node.js memory (MiB)` — запрос `process_resident_memory_bytes / 1024 / 1024`

## Проверки

Проверка маршрутов (PowerShell):

```powershell
Invoke-WebRequest -UseBasicParsing http://localhost:3000/
Invoke-RestMethod http://localhost:3000/health
(Invoke-WebRequest -UseBasicParsing http://localhost:3000/metrics).Content
```

Просмотр логов Docker:

```powershell
docker compose logs --tail=50 app
docker compose logs --tail=50 prometheus
docker compose logs --tail=50 grafana
```

Остановка стека:

```powershell
docker compose down
```

## Автор

Амир, 2итр2, 04,12,2026.
