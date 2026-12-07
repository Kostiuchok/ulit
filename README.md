# 📚 Knyha Platform

> Платформа самовидавництва для українських авторів.  
> Автор завантажує рукопис → отримує ISBN → публікує електронну та друковану книгу → продає через власний магазин і зовнішні сервіси (Amazon, Apple Books, Kobo та ін.)

---

## 🚀 Технологічний стек

| Шар | Технологія |
|-----|-----------|
| Frontend | Next.js 14 (App Router) + Tailwind CSS + shadcn/ui |
| Backend | Node.js 20 + TypeScript + Fastify |
| База даних | PostgreSQL 16 + Redis 7 (Prisma ORM) |
| Редактор рукопису | TipTap v3 / ProseMirror |
| Редактор обкладинки | Fabric.js |
| Конвертація | LibreOffice · Pandoc · Ghostscript · Calibre |
| Черга | BullMQ + Redis |
| Storage | MinIO (self-hosted S3) |
| Auth | NextAuth.js v5 (Google OAuth + Email) |
| Платежі | LiqPay (UA) · Stripe (міжнародні) |
| Інфра | Docker + Caddy (reverse proxy) · GitHub Actions CI/CD |

---

## 📁 Структура монорепо

```
knyha-platform/
├── apps/
│   ├── web/        # Next.js 14 frontend
│   ├── api/        # Fastify backend
│   └── worker/     # Ubuntu 22.04 + LibreOffice + Pandoc + Ghostscript + Calibre
├── packages/
│   └── shared-types/
├── infra/
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   └── nginx/
├── docs/
│   ├── design/knyha-complete.html   # Повний прототип (24 екрани)
│   ├── TECHNICAL-DECISIONS.md
│   └── TASKS.md
├── CLAUDE.md
├── PROJECT.md
├── turbo.json
└── package.json
```

---

## ⚙️ Setup (локальна машина)

> **Docker локально не потрібен.** Postgres/Redis/MinIO існують лише на VPS
> (`infra/docker-compose.prod.yml`). Локально код лише редагується,
> лінтиться, типчекається і покривається unit-тестами — жива інфраструктура
> (БД, файлове сховище, конвертація документів) є тільки в проді.

### Вимоги
- Node.js 20+
- pnpm 9+

### 1. Клонувати та встановити залежності

```bash
git clone https://github.com/YOUR_ORG/knyha-platform.git
cd knyha-platform
pnpm install
```

### 2. Локальні перевірки

```bash
pnpm lint
pnpm typecheck
pnpm --filter api test      # unit-тести API (без реальної БД)
```

### 3. UI без бекенду (опційно)

```bash
pnpm --filter web dev
# web → http://localhost:3000
```
Працює для верстки/UI-компонентів. Функції, що потребують API/БД/файлів
(публікація книги, оплата, дистрибуція), локально не спрацюють — для цього
є VPS.

### 4. `.env` файли (опційно, не обов'язково для CI/деплою)

`.env` в git не комітяться (`.gitignore`). Якщо потрібні локально (напр. щоб
typecheck/IDE не лаявся на відсутні змінні):

```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
```
Значення там — dev-заглушки на `localhost` (Docker не піднятий, тому реально
не працюють). Реальні прод-значення — лише в `.env.production` на VPS.

---

## 🔑 Доступ до VPS (SSH)

VPS (`178.105.208.56`, `/opt/knyha-platform`) — спільний сервер, на якому
живуть **кілька різних проєктів** під `root`. **Не використовуй SSH-ключ
іншого проєкту** (наприклад `doskonalo_deploy`, `uecommerce_deploy`,
`finlover_deploy`) для роботи з `knyha-platform` — заведи окремий ключ саме
під цей проєкт, щоб доступи не змішувались.

### Якщо переносиш проєкт на нову машину / в нову локальну папку

1. Згенерувати новий ключ (без passphrase, для автоматизації):
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/knyha_deploy -N "" -C "claude-code-knyha-deploy"
   ```
2. Додати публічний ключ (`~/.ssh/knyha_deploy.pub`) у
   `/root/.ssh/authorized_keys` на VPS. Якщо вже є доступ з іншої машини —
   підключитись існуючим ключем і дописати рядок вручну (`>> authorized_keys`,
   не перезаписувати файл). Якщо доступу ще немає — попросити того, хто вже
   має SSH до сервера, додати публічний ключ.
3. Додати host-alias у `~/.ssh/config` (локальний файл, не в репо):
   ```
   Host knyha
       HostName 178.105.208.56
       User root
       IdentityFile ~/.ssh/knyha_deploy
       IdentitiesOnly yes
   ```
4. Перевірити:
   ```bash
   ssh knyha "whoami && ls /opt/knyha-platform"
   ```

Далі всі ручні SSH-команди до цього проєкту (діагностика контейнерів,
перевірка логів — див. `CLAUDE.md`, розділ «Правила деплою на VPS») виконувати через `ssh knyha ...`.

> Автодеплой з GitHub Actions (`deploy.yml`) використовує **окремий** ключ
> зі `secrets.SSH_PRIVATE_KEY` в GitHub — до нього це не стосується, він
> вже налаштований на рівні репозиторію.

---

## 🔄 Git workflow / метод роботи

Розробка йде **не** через локальний docker-compose стек, а через пряму
CI/CD-петлю на VPS:

```
main           — стабільна гілка, захищена, автодеплой на VPS
dev            — інтеграційна гілка (тільки CI, без деплою)
feat/<id>-name — фіча (від dev)
fix/<id>-name  — баг-фікс (від dev)
```

**Коміти:** Conventional Commits — `feat:` · `fix:` · `chore:` · `docs:` · `refactor:`

```
1. git checkout -b feat/<id>-name   (від dev)
2. Редагуєш код, локально: pnpm lint / pnpm typecheck / pnpm --filter api test
3. git push → PR у GitHub
4. CI (.github/workflows/ci.yml) на push/PR у main/dev:
   lint → typecheck → unit-тести API
5. Merge у main
6. CI знову проганяється на main → якщо success:
   .github/workflows/deploy.yml автоматично по SSH деплоїть
   на VPS (178.105.208.56, /opt/knyha-platform), rebuild контейнерів
7. E2E-тести (той самий CI, job `e2e`) ганяються вже
   проти прод-URL https://ulit.render.ua, а не проти localhost
8. Перевіряєш результат живого деплою на VPS
   (docker logs knyha-api / knyha-web, див. docs/dev/decisions/ → журнал проблем)
```

**Важливо:**
- Auto-deploy спрацьовує тільки на `main` (branches: `[main]` у
  `deploy.yml`), і тільки якщо CI пройшло успішно.
- `dev` та `feat/*` гілки проходять лише CI (lint/typecheck/unit), без деплою.
- Правила деплою і діагностика контейнерів — у `CLAUDE.md` (розділ
  "Правила деплою на VPS"); команди деплою — у `docs/dev/DEPLOY.md`;
  журнал вирішених production-проблем — у `docs/dev/decisions/`
  (індекс номерів — і там, і в кінці `CLAUDE.md`).

---

## ⚙️ Змінні середовища

> Значення нижче — з `infra/docker-compose.yml` / dev-профілю, актуальні
> лише якщо колись знадобиться підняти Postgres/Redis/MinIO локально.
> Реальні прод-значення живуть у `.env.production` на VPS (не в репо).

### `apps/api/.env`

```env
DATABASE_URL="postgresql://knyha:knyha@localhost:5432/knyha"
REDIS_URL="redis://localhost:6379"

MINIO_ENDPOINT="localhost"
MINIO_PORT=9000
MINIO_ACCESS_KEY="minioadmin"
MINIO_SECRET_KEY="minioadmin"
MINIO_BUCKET_NAME="knyha-books"

NEXTAUTH_SECRET="change-me-in-production"
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""

LIQPAY_PUBLIC_KEY=""
LIQPAY_PRIVATE_KEY=""
STRIPE_SECRET_KEY=""
STRIPE_WEBHOOK_SECRET=""

SMTP_HOST=""
SMTP_PORT=587
SMTP_USER=""
SMTP_PASS=""

ADMIN_EMAIL="admin@knyha.ua"
```

### `apps/web/.env`

```env
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="change-me-in-production"
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

---

## 🗂️ Документація

| Файл | Опис |
|------|------|
| [`PROJECT.md`](./PROJECT.md) | Де ми зараз і що наступне — короткий покажчик, читати першим |
| [`CLAUDE.md`](./CLAUDE.md) | Правила для Claude Code + індекс журналу проблем |
| [`docs/dev/`](./docs/dev/) | Довідка для розробки: архітектура й стек, схема БД, API, деплой, журнал рішень (`decisions/`) |
| [`docs/ALPHA-SPRINTS.md`](./docs/ALPHA-SPRINTS.md) | Порядок спринтів до виходу з альфи (наступний — спринт 2) |
| [`docs/TASKS.md`](./docs/TASKS.md) | Повний бэклог задач по фазах розробки (постійно росте, зараз — за 20 фаз) |
| [`docs/TECHNICAL-DECISIONS.md`](./docs/TECHNICAL-DECISIONS.md) | Wiki рішень: юридика, договір з автором, дистрибуція |
| [`docs/design/knyha-complete.html`](./docs/design/knyha-complete.html) | Повний UI прототип (24 екрани, відкрити у браузері) |

---

## 📋 Roadmap (фази)

MVP-фази (0–14: monorepo, auth, dashboard, конвертація, редактор обкладинки,
ISBN, публікація, магазин, оплата, preview, адмінка, юридика, деплой, тести)
— завершені. Порядок подальшої роботи до виходу з альфи — [`docs/ALPHA-SPRINTS.md`](./docs/ALPHA-SPRINTS.md).
Повний бэклог (у т.ч. Ridero UX) — [`docs/TASKS.md`](./docs/TASKS.md).

---

## 📜 Ліцензія

Приватний репозиторій. Всі права захищені.
