# vireSpace

Платформа для продуктов, где автор владеет тем, что создал: своей страницей, ценой,
данными и связью с аудиторией — без посредника, решающего за него.

**VireMusic** — первый продукт на ней и пока единственный: независимая музыкальная
площадка для артистов и слушателей СНГ. Артист владеет своей музыкой, получает деньги
напрямую и выглядит как артист, а не как трек в чужом алгоритме.

Платформа здесь — не заявление о намерениях: ядро уже разделено на переиспользуемое
(`packages/core/src/platform/**` — идентичность, биллинг, уведомления, поиск, соцсвязи,
сообщения) и музыкальное (`music/**`), а барьер `check:layers` не даёт первому узнать
о втором. Раскладка — [`docs/platform-core.md`](docs/platform-core.md).

Текущее состояние проектов, планы и задачи живут вне этого репозитория (приватный HQ и
доска задач); здесь — код и документы о том, как он устроен.

---

## Документация

Читать в этом порядке:

1. [`docs/vision/concept.md`](docs/vision/concept.md) — продукт и видение: зачем, для кого, четыре этапа развития, юридика, фичи.
2. [`docs/foundation/architecture.md`](docs/foundation/architecture.md) — технический фундамент: стек, принципы, отказоустойчивость.
3. [`docs/foundation/data-schema.md`](docs/foundation/data-schema.md) — модель данных: сущности, связи, решения «на вырост».
4. [`docs/ops/deployment.md`](docs/ops/deployment.md) — деплой на VPS: Docker Compose, Caddy, CI/CD, бэкапы.

Инженерный аудит с решениями и дорожной картой — [`docs/architecture/audit-2026-08.md`](docs/architecture/audit-2026-08.md).
Карта всех документов — [`docs/README.md`](docs/README.md). Каждая фича описана файлом в [`docs/features/`](docs/features/).

---

## Стек

- **Монорепо:** Turborepo + pnpm workspaces
- **Фронт + API:** Next.js 16 (App Router), React 19, TypeScript strict
- **UI:** свой headless-кит на Tailwind v4 с OKLCH-токенами — без UI-фреймворка
- **База:** PostgreSQL 16 + Drizzle ORM
- **Очередь:** Redis + BullMQ
- **Хранилище:** S3-совместимое (MinIO локально и на проде, внешний S3 при росте)
- **Транскодинг:** ffmpeg-воркер (HLS-нарезка, waveform-пики, BPM/тональность, жанр через ONNX)
- **Аутентификация:** Auth.js v5 — email/пароль, magic link, Yandex OAuth; Bearer-токены устройств для нативных клиентов
- **Почта:** Brevo HTTP API (SMTP-порты у хостера закрыты)
- **Локализация:** ru / en через `next-intl`
- **Деплой:** Timeweb Cloud VPS + Docker Compose + Caddy (авто-TLS)

---

## Структура

```
apps/
  web/        — Next.js: фронт + API (Route Handlers /api/v1/*)
  worker/     — BullMQ: транскодинг, анализ аудио, рассылки, крон-задачи
  desktop/    — Tauri v2 (Windows / Linux), UI через системный WebView
packages/
  core/           — бизнес-логика и use-cases (чистый TS, не знает ни Next, ни БД)
  db/             — Drizzle: схема, миграции, репозитории, запросы чтения
  api-contracts/  — zod-схемы запросов/ответов, общие типы
  api-client/     — типизированный fetch-клиент
  ui/             — общие UI-примитивы
  storage/        — S3-адаптер (один клиент на web и worker)
  media/          — утилиты HLS
  i18n/           — словари ru/en и хелперы локали
  design-tokens/  — токены дизайна в платформо-нейтральном формате
  config/         — пресеты tsconfig / eslint / tailwind
docs/         — документация проекта
```

---

## Разработка

> Требования: Node >= 22, pnpm >= 10, Docker.

```bash
# поднять локальную инфраструктуру (postgres, redis, minio)
docker compose up -d

# установить зависимости
pnpm install

# запустить дев-режим (web + worker)
pnpm dev
```

Переменные окружения: скопируй `.env.example` в `.env` и заполни.

> ⚠️ Треки висят в `PROCESSING`? Не запущен **worker**. `pnpm dev` из корня поднимает
> и web, и worker; отдельно — `pnpm --filter @vire/worker dev`.

### Проверки качества

```bash
pnpm turbo run typecheck              # все пакеты
pnpm --filter @vire/web lint
pnpm --filter @vire/web test          # vitest
pnpm turbo run check:layers           # границы @vire/core
pnpm --filter @vire/web check:routes  # конфликты динамических сегментов
pnpm --filter @vire/web check:i18n    # кириллица вне словарей
pnpm --filter @vire/web audit:design  # Impeccable
pnpm audit --audit-level=high         # гейт CI, локально легко забыть
```

Действующие проверки перечислены в [CI](.github/workflows/ci.yml). Подробнее об инцидентах в [технической справке](docs/agent-notes.md).

---

## Ветки и CI/CD

Изменения готовятся в рабочих ветках. Триггеры и фильтры путей задают [CI](.github/workflows/ci.yml) и [деплой](.github/workflows/deploy.yml).

| Триггер | Что происходит |
|---|---|
| пуш в `main` или PR в `main` | CI проверяет изменения с учётом фильтров путей |
| пуш тега по маске `v*` или ручной запуск Deploy | полный цикл от проверок до production. Требуется отдельное разрешение на деплой |

Защита от ошибки — не процесс, а автоматика: восемь статических барьеров в CI,
каждый вырос из реального инцидента на проде.

Образы собираются в **GitHub Actions** (у сервера не хватит RAM на `next build`) и пушатся
в **GHCR** — сервер только тянет готовые. Подробности — [`docs/ops/deployment.md`](docs/ops/deployment.md).

---

## Лицензия

Приватный проект. Все права защищены.
