# CLAUDE.md — Knyha Platform

> Платформа самовидавництва для українських авторів. Аналог Ridero.
> Автор завантажує книгу → ISBN → публікує у електронному та/або друкованому форматі → магазин + зовнішні сервіси.
> **Прототип:** `docs/design/knyha-complete.html` — 24 екрани (автор + адмін + договір + KU-вибір)

---

## ⚡ QUICK RESUME

When the user says **"resume"** — show this status block immediately, using [`docs/ALPHA-SPRINTS.md`](./docs/ALPHA-SPRINTS.md) as the source of what is next (not the whole TASKS.md backlog):

```
✅ LAST DONE:    <last completed task — one line>
🔄 IN PROGRESS:  <current task being worked on>
📋 NEXT 3:
  1. <next task>
  2. <task after>
  3. <task after that>
```

### Порядок читання на старті задачі

1. [`PROJECT.md`](./PROJECT.md) — де ми зараз і що наступне (покажчик, до 5 КБ).
2. Цей файл — QUICK RESUME і правила нижче.
3. [`docs/ALPHA-READINESS.md`](./docs/ALPHA-READINESS.md) / [`docs/ALPHA-SPRINTS.md`](./docs/ALPHA-SPRINTS.md) — чекліст і план до альфи.
4. Спеки й документи саме цієї задачі (зміст — [`docs/README.md`](./docs/README.md)). Не читати наперед `docs/TASKS.md`, архіви й журнал цілком — лише потрібні записи.

### Після кожної завершеної задачі

- У тому ж коміті оновити в [`PROJECT.md`](./PROJECT.md) рядки «Зараз» і «Наступне».
- Позначки `[x]` ставити, як і раніше, у `docs/ALPHA-SPRINTS.md` / `docs/ALPHA-READINESS.md` (не в `PROJECT.md`).

---

## 📚 Довідка (окремі файли)

- Стек, структура проєкту, процес публікації, карта екранів прототипу — [`docs/dev/ARCHITECTURE.md`](./docs/dev/ARCHITECTURE.md)
- Схема бази даних (Prisma) — [`docs/dev/SCHEMA.md`](./docs/dev/SCHEMA.md); правда — `apps/api/prisma/schema.prisma`
- Маршрути API (Fastify) — [`docs/dev/API.md`](./docs/dev/API.md)
- Команди деплою, Docker Compose, `.env` — [`docs/dev/DEPLOY.md`](./docs/dev/DEPLOY.md)

---

## 🚀 Правила деплою на VPS

### VPS: `178.105.208.56` | проект: `/opt/knyha-platform`
### Reverse proxy: Caddy (`dddcore-caddy-1`) — **НЕ модифікувати dddcore проект**

Команди деплою, Docker Compose (dev) і змінні середовища — [`docs/dev/DEPLOY.md`](./docs/dev/DEPLOY.md).

### КРИТИЧНЕ ПРАВИЛО: `--force-recreate` ≠ rebuild
- `--force-recreate` — перезапускає контейнер з ІСНУЮЧИМ образом (нового коду немає)
- `--build` — будує НОВИЙ образ з поточного коду (потрібно після будь-яких змін файлів)
- **Якщо змінився код → завжди `--build`. Якщо тільки .env → `--force-recreate`.**

### NextAuth v5 (важливо)
- Env змінна: `AUTH_SECRET` (НЕ `NEXTAUTH_SECRET`)
- Env змінна: `AUTH_URL=https://ulit.render.ua` (НЕ `NEXTAUTH_URL`)
- Caddy: `/api/auth/*` → `knyha-web:3000` (Next.js), `/api/*` → `knyha-api:3001` (Fastify)

### Health check
- Web контейнер завжди `(unhealthy)` бо `curl` не встановлено в `node:20-alpine` — це нормально, Next.js працює
- Перевіряти через: `docker exec dddcore-caddy-1 wget -qO- http://knyha-web:3000`

### Діагностика контейнера що рестартує
**Перший крок завжди**: `docker logs knyha-api --tail=50` — якщо контейнер рестартує, причина в логах.
Не треба перевіряти мережу, Caddyfile, або роутинг — поки не переконались що контейнер запущений.

---

## 🧠 Правила для Claude Code

1. **TypeScript скрізь**, `strict: true`
2. **Zod** для всіх вхідних даних API
3. **Кастомні помилки** `AppError` з HTTP кодом
4. **BullMQ jobs** — окремі файли з retry логікою
5. **MinIO** — файли авторів приватні, доступ через signed URLs (48 год)
6. **Conventional Commits** (`feat:`, `fix:`, `chore:`)
7. **Спільні типи** — тільки в `packages/shared-types`
8. **i18n-ready** — всі UI тексти через `next-intl` (uk/en)
9. **Admin middleware** — окремий guard для `/admin/*` routes
10. **Distribution service** — завжди перевіряти `kdpSelectExpiry` перед публікацією на не-Amazon платформах
11. **Fastify plugins** — мажорна версія `@fastify/*` плагінів ПОВИННА відповідати мажорній версії `fastify`. Fastify 4 → плагіни v7/v8. Fastify 5 → плагіни v8/v9. Після додавання нового плагіна — перевіряти сумісність.
12. **Next.js роутинг** — НІКОЛИ не створювати `app/page.tsx` якщо існує `app/(store)/page.tsx`. Route groups `(name)` не впливають на URL — обидва файли конкурують за `/` і `app/page.tsx` перемагає.
13. **`docs/ulit-reference/`** — тільки для ознайомлення. НЕ копіювати звідти код, стилі чи розмітку в проект. Використовувати лише як візуальний референс UX/UI.
14. **Історія рішень і журнал проблем** — НЕ в цей файл. Новий запис — у `docs/dev/decisions/<поточний YYYY-MM>.md` (наступний номер; файл понад ~25 КБ ділити на половини місяця `YYYY-MM-01-15.md` / `YYYY-MM-16-<останній день>.md`), плюс рядок в індексі нижче і в [`docs/dev/decisions/README.md`](./docs/dev/decisions/README.md).
15. **Ручне тестування** — новий раунд = новий датований файл `docs/testing/TESTING-CHECKLIST-YYYY-MM-DD.md`. Старий чекліст не дописувати.
16. **Довідка** (стек, схема, API, деплой) змінюється в `docs/dev/*.md`, а не тут. У цьому файлі — лише правила.

---

## 🔥 Журнал вирішених проблем (Production Troubleshooting)

> Кожен запис = реальна проблема з VPS. Читати перед дебагом.

Тексти записів — у [`docs/dev/decisions/`](./docs/dev/decisions/README.md), по місяцях. Номери збережено: «CLAUDE.md журнал #N» у коді = запис N у таблиці нижче.

| # | Запис | Файл |
|---|---|---|
| 1 | Fastify plugin version mismatch | [2026-06](./docs/dev/decisions/2026-06.md) |
| 2 | Prisma binary target на Alpine Docker | [2026-06](./docs/dev/decisions/2026-06.md) |
| 3 | Prisma migrations не застосовуються (таблиці не створюються) | [2026-06](./docs/dev/decisions/2026-06.md) |
| 4 | NextAuth `/api/auth/*` → 404 (Fastify перехоплює) | [2026-06](./docs/dev/decisions/2026-06.md) |
| 5 | Google OAuth ламає NextAuth при відсутніх env змінних | [2026-06](./docs/dev/decisions/2026-06.md) |
| 6 | Docker `--build` використовує кеш (старий код у контейнері) | [2026-06](./docs/dev/decisions/2026-06.md) |
| 7 | git divergent branches після force-push | [2026-06](./docs/dev/decisions/2026-06.md) |
| 8 | `useApi()` без мемоізації → нескінченний polling → rate limit / 500 / 502 | [2026-08-01-15](./docs/dev/decisions/2026-08-01-15.md) |
| 9 | Signed MinIO URL → `Mixed Content` (внутрішній `minio:9000` віддається браузеру) | [2026-08-01-15](./docs/dev/decisions/2026-08-01-15.md) |
| 10 | Pandoc CLI-аргументи з кирилицею → U+FFFD (гарбл) у назві/авторі EPUB | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 11 | `position: sticky` предок ловить `fixed z-50`-модалку нижче сайтового хедера | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 12 | BullMQ: повторний `add()` з тим самим `jobId` мовчки не запускає нову джобу | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 13 | `react/no-unescaped-entities` ламає `next build` → `web` (і разом з ним `api`+`worker`) мовчки не деплояться | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 14 | `require("shared-types")` у `api`/`worker` — сирий TypeScript у Docker-рантаймі, і pnpm-симлінк не в одному місці | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 15 | `next build` НЕ ловить усі TypeScript-помилки, які ловить `tsc --noEmit` — CI `typecheck` впав, `next build` пройшов | [2026-08-16-31](./docs/dev/decisions/2026-08-16-31.md) |
| 16 | `timeout-minutes: 10` на кроці "Deploy via SSH" вбиває `docker compose up --build` посеред пересоздання контейнерів → 502 без жодної помилки в коді | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 17 | Новий бекенд-роут не проксіюється з `web` — Next.js сам віддає 404 ще до Fastify | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 18 | Bodyless `PATCH`/`POST`/`DELETE` через `apiFetch` → 415 `FST_ERR_CTP_INVALID_MEDIA_TYPE` — `curl` без тіла НЕ відтворює баг | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 19 | Довгий заголовок у Зміст переповнює сторінку; float-зображення (align left/right) обрізається на межі сторінки в PDF для друку | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 20 | Титульна сторінка: WeasyPrint-flexbox ненадійний, margin-collapse ламає `position:absolute`-сусідів — фінальна техніка позиціювання | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 21 | `counter-reset: page N` + `target-counter()` — давно відома непрацююча комбінація саме в WeasyPrint | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 22 | Передперегляд не показує зміни — PDF кешується за ДАНИМИ книги, не за кодом рендера | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 23 | Жива лінія "кінець сторінки" в редакторі: чому вона "пливе" — resize-драг без транзакції + завеликий debounce | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 24 | TipTap image-resize ставить width/height як inline-стиль — `height:auto` без `!important` програє, зображення сплющується | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 25 | "Передперегляд" показує старе зображення одразу після resize — навігація випереджає debounced autosave | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 26 | Флипбук показує порожні білі сторінки на великій книзі — не зламаний PDF, а відсутній індикатор завантаження | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 27 | Float-зображення (align left/right) в друку — журнал #19 вимкнув через баг WeasyPrint, апстрім його вже пофіксив у 70.0 | [2026-09-01-15](./docs/dev/decisions/2026-09-01-15.md) |
| 28 | CI роками не ловив те, що ламало прод — `pnpm --filter web build` тепер реальний крок CI, не лише typecheck | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 29 | Третій "браузер застарий для pdf.js" інцидент — `ArrayBuffer.prototype.transferToFixedLength` | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 30 | E2E-набір падав на КОЖНОМУ прогоні — застарілі припущення про застосунок, не про прод | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 31 | "Вкладки" на Вихідних даних — сторінка одна, IntersectionObserver замість навігації, і це раз по раз ламалось | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 32 | `needsAttention` (помаранчевий кружечок у сайдбарі) стояв `true` практично на КОЖНІЙ книзі — `printFormatKey` відсутній у select `GET /api/books` | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 33 | print.pdf експортується растровими сторінками — Ghostscript `-dCompatibilityLevel=1.3` сплющує прозорість | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 34 | Порожня сторінка (з номером) після Змісту — ведучий порожній абзац + ручний розрив зі спадщини Word | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 35 | Розтягнуте превʼю обкладинки і два скроли на дашборді книги | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 36 | Автозбереження рукопису гальмувало — серіалізація всього документа на кожну літеру | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 37 | Розриви сторінок у друці — рішення автора 2026-09-28 | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 38 | Задня обкладинка не в `print.pdf` — лише внутрішній блок; флипбук сам домальовує обкладинки | [2026-09-16-30](./docs/dev/decisions/2026-09-16-30.md) |
| 39 | Нестабільне значення React-контексту → нескінченний цикл рендерів → «вкладки не перемикаються взагалі» | [2026-10](./docs/dev/decisions/2026-10.md) |
| 40 | E2E на проді створював нову книгу в кожному тесті — чотири порожні «копії» в адміна за один деплой | [2026-10](./docs/dev/decisions/2026-10.md) |
| 41 | Скрипт правок через bash-heredoc з'їдає зворотні скісні риски: зламаний regex у тесті і справжній NUL-символ у вихідному файлі | [2026-10](./docs/dev/decisions/2026-10.md) |
| 42 | Автотести після деплою падали з 429 — ліміт 100 запитів на хвилину на одного користувача | [2026-10](./docs/dev/decisions/2026-10.md) |
