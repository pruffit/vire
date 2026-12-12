---
name: vire-architecture
description: Use when adding or refactoring backend code in VireMusic — route handlers, services/use-cases, repositories, or anything touching the handler→service→repository layering. Covers Clean/Hexagonal architecture rules, the Result<T,E> error-as-value pattern, dependency injection of effects (Clock/DB/S3), zod validation at the edge, and the FSD frontend layering. Use when deciding which layer code belongs in, where validation goes, how errors flow, or why packages/core must stay framework-free.
version: 1.0.0
user-invocable: true
---

# VireMusic — слоистая (гексагональная) архитектура

См. `docs/foundation/architecture.md`. Изменения проходят через сервисы. Для чтения используй `packages/db/src/queries` непосредственно из Server Component или Route Handler с сохранением проверок доступа и видимости. Если чтение требуется также нативному клиенту, предоставь тот же запрос через HTTP. Не создавай для простого чтения отдельный сервис.

## Путь записи

```
Route Handler (apps/web/app/api/**/route.ts)  — только HTTP
        ↓
Service / Use-case (packages/core/src/{music,platform}/*/services) — вся бизнес-логика
        ↓
Repository (packages/db/src/repositories)       — запросы к БД
        ↓
PostgreSQL
```

- На пути записи хендлер **не знает про БД**. Сервис **не знает про HTTP**. Репозиторий **не знает
  про бизнес-правила**.
- `packages/core` **не импортирует ничего из Next.js** (проверяется архитектурным
  аудитом). Только чистый TS + типы.
- Зависимости вниз: web → core + db; db → core (типы/интерфейсы); core → ни от кого.

На записи хендлер валидирует внешний ввод, собирает зависимости, вызывает сервис и маппит Result в HTTP. Учитывай действующие requireAccess и getCaller в затронутом маршруте.

## Ошибки как значения, не исключения сквозь слои

`packages/core/src/errors.ts`:

```ts
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };
const ok = (v) => ({ ok: true, value: v });
const err = (e) => ({ ok: false, error: e });
class NotFoundError extends Error { readonly _tag = 'NotFoundError'; ... }
```

Сервисы возвращают `Promise<Result<T, NotFoundError | Error>>`, а не бросают.
Хендлер различает ошибки через `instanceof` и маппит в статус. Бросать исключения
сквозь слои нельзя — они теряют типизацию и валятся в 500.

## Чистота и инъекция эффектов

- Бизнес-правила — **чистые функции** (одинаковый вход → одинаковый выход). Примеры
  чистых билдеров: `lib/structured-data.ts`, `lib/format.ts` — покрыты тестами.
- Все эффекты (БД, S3, время, случайность) — **за интерфейсами**, инъектируются в
  конструктор сервиса (`new ReleaseService(repo)`).
- **Время**: не `new Date()` в логике рендера/правил. На странице релиза
  `isReleased`/`releaseAtMs` считаются в `getPageData`, а не в компоненте — иначе
  `react-hooks/purity` ругается на `Date.now()` в рендере.
- Любой внешний вход валидируется **zod до попадания в логику** (схемы в
  `packages/api-contracts`). UUID из URL — гард `isUuid` (`@vire/core`) до запроса,
  иначе Postgres кидает `invalid input syntax for type uuid` → 500 вместо 404.

## Репозиторий — границы

- Реализует интерфейс из `packages/core/src/{platform,music}/*/repositories/*` (порт).
- Маппит строки Drizzle → доменные типы (`mapToRelease`, `mapRow`) — наружу не
  утекает форма таблицы.
- Гард синтаксиса id перед запросом по uuid-PK (`if (!isUuid(id)) return null`).

## FSD на фронте

```
app/ → pages/ → widgets/ → features/ → entities/ → shared/
```

Импорт только вниз по слоям. Публичный API слайса — только через `index.ts`.

## Чек-лист перед коммитом backend-изменения

- [ ] Бизнес-логика записи — в `packages/core`, не в хендлере и не в репозитории.
- [ ] Сервис возвращает `Result`, хендлер маппит на HTTP-коды.
- [ ] Вход провалидирован zod / гардом; UUID-параметры через `isUuid`.
- [ ] `packages/core` не тянет Next/Drizzle напрямую.
