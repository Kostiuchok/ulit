# Архітектура — стек, структура, процес публікації, прототип

> Перенесено з `CLAUDE.md` 2026-12-07 без змін тексту. Довідка, не правила. Джерело правди — сам код у `apps/`, `packages/`, `infra/`; якщо розходиться, вірити коду.

## 🏗️ Технологічний стек

### Frontend
- **Framework**: Next.js 14 (App Router)
- **UI**: Tailwind CSS + shadcn/ui
- **Стан**: Zustand (клієнт) + React Query (сервер)
- **Редактор обкладинки**: Fabric.js (canvas-based)
- **Завантаження файлів**: react-dropzone
- **Форми**: React Hook Form + Zod

### Backend
- **Runtime**: Node.js 20 + TypeScript
- **Framework**: Fastify
- **ORM**: Prisma
- **Черга задач**: BullMQ + Redis
- **Файловий storage**: MinIO (self-hosted S3)
- **Auth**: NextAuth.js v5 (JWT + Google OAuth)

### База даних
- **Primary**: PostgreSQL 16
- **Cache / Queue**: Redis 7

### Обробка книг
- **DOCX → PDF (онлайн)**: LibreOffice headless
- **PDF → PDF/X-3 (друк)**: Ghostscript (CMYK, 300 DPI, bleed 3мм)
- **DOCX → EPUB 3**: Pandoc
- **EPUB → FB2**: Calibre headless
- **EPUB → MOBI/AZW3**: Calibre headless
- **Зображення**: Sharp

### Інфраструктура (VPS)
- Docker + Docker Compose
- Caddy reverse proxy + автоматичний SSL (Let's Encrypt) — зовнішній (`dddcore` проект, НЕ модифікувати)
- GitHub Actions CI/CD → SSH deploy
- Grafana + Prometheus моніторинг

### Платежі
- **Primary**: LiqPay (Україна — Приват24, Монобанк, Visa/MC)
- **Фаза 2**: Stripe (міжнародні картки)

---

## 📁 Структура проекту

```
knyha-platform/
├── apps/
│   ├── web/                          # Next.js frontend
│   │   └── app/
│   │       ├── (auth)/               # /login, /register
│   │       ├── (dashboard)/          # Кабінет автора
│   │       │   ├── books/            # Список книг автора
│   │       │   ├── books/new/        # лише відкриває модалку «Нова книга» (візард видалено 2026-10-06)
│   │       │   └── settings/         # Профіль автора
│   │       ├── (store)/              # Публічний магазин
│   │       │   ├── page.tsx          # Головна магазину
│   │       │   ├── books/[slug]/     # Сторінка книги
│   │       │   └── authors/[slug]/   # Сторінка автора
│   │       └── admin/                # Адмін-панель
│   │           ├── dashboard/
│   │           ├── books/            # Список + модерація
│   │           │   └── [id]/distribute/  # Відправка на сервіси
│   │           ├── distribution/
│   │           │   ├── queue/        # Черга відправки
│   │           │   ├── bulk/         # Масова відправка
│   │           │   └── logs/
│   │           ├── applications/     # Заявки KDP API, Google Books, D2D
│   │           │   ├── kdp-api/
│   │           │   ├── google-books/
│   │           │   └── d2d-partner/
│   │           ├── authors/
│   │           ├── royalties/
│   │           ├── store/
│   │           └── settings/
│   │
│   ├── api/                          # Fastify Backend
│   │   └── src/
│   │       ├── modules/
│   │       │   ├── auth/
│   │       │   ├── users/
│   │       │   ├── books/
│   │       │   ├── publishing/
│   │       │   ├── distribution/     # D2D, KDP, Google Play логіка
│   │       │   ├── store/
│   │       │   ├── orders/
│   │       │   └── payments/
│   │       ├── jobs/
│   │       │   ├── convert-docx-to-pdf.job.ts
│   │       │   ├── generate-pdf-print.job.ts
│   │       │   ├── generate-epub.job.ts
│   │       │   ├── generate-fb2.job.ts
│   │       │   ├── generate-mobi.job.ts
│   │       │   └── send-email.job.ts
│   │       └── services/
│   │           ├── storage.service.ts
│   │           ├── isbn.service.ts
│   │           ├── distribution.service.ts  # ZIP генерація, метадані
│   │           └── email.service.ts
│   │
│   └── worker/                       # Ubuntu 22.04 + LibreOffice + Pandoc + Ghostscript + Calibre (~1.5GB)
│
├── packages/
│   └── shared-types/
│
├── infra/
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   ├── nginx/nginx.conf
│   └── scripts/
│       ├── deploy.sh
│       └── backup-db.sh
│
├── .github/workflows/
│   ├── ci.yml
│   └── deploy.yml
│
├── docs/                            # зміст — docs/README.md
│   ├── TASKS.md / ALPHA-SPRINTS.md / ALPHA-READINESS.md
│   ├── TECHNICAL-DECISIONS.md       # Wiki рішень (юридика, дистрибуція, договір)
│   ├── brand/  legal/  publishing/  research/  specs/  testing/  dev/
│   ├── design/                      # knyha-complete.html (прототип), dashboard-ui/ (вайрфрейми)
│   └── ulit-reference/              # лише візуальний референс (правило 13)
├── CLAUDE.md                        # ← правила для Claude Code (довідка — docs/dev/)
├── turbo.json
└── package.json
```

---

## 🔄 Процес публікації (flow)

```
0. «Створити нову книжку» → модалка з одним полем «Назва» → чернетка → дашборд книги
   (далі автора веде «Наступний крок»; візарда створення немає з 2026-10-06)
1. Автор завантажує .docx
2. Job: LibreOffice → PDF (онлайн перегляд)
3. Автор редагує обкладинку (Fabric.js)
4. Автор заповнює метадані (назва, опис, жанр, ціна)
5. Автор обирає стратегію: ШИРОКЕ | KDP SELECT
6. Автор обирає формати: EBOOK | PRINT
7. Система присвоює ISBN
8. Паралельні jobs:
   ├── generate-epub   → Pandoc → EPUB 3
   ├── generate-fb2    → Calibre → FB2
   ├── generate-mobi   → Calibre → MOBI
   └── generate-print  → Ghostscript → PDF/X-3
9. Book.status = PUBLISHED → магазин

Якщо WIDE: → черга адміна → D2D + KDP вручну
Якщо KDP_SELECT: → тільки KDP, решта призупиняється 90 днів
```

---

## 📋 Прототип — карта екранів

```
knyha-complete.html (24 екрани)
│
├── АВТОР / ПОКУПЕЦЬ
│   ├── 🏪 Магазин (головна)
│   ├── 📖 Сторінка книги
│   ├── 👤 Сторінка автора
│   ├── 📊 Кабінет автора
│   ├── 📤 Wizard публікації (5 кроків) — у продукті замінено: модалка «Нова книга» (лише назва) → дашборд книги
│   ├── 🎨 Редактор обкладинки
│   ├── 📡 KU vs Широке розповсюдження (крок 4)
│   ├── 👁 Preview/уривок (автор + покупець)
│   ├── 💳 Checkout
│   └── 🔐 Авторизація
│
└── АДМІН
    ├── 🏠 Dashboard (KPI + черга + події)
    ├── 📚 Книги + модерація (схвалити/відхилити)
    ├── 🚀 Відправка книги (D2D + KDP + Google — форми)
    ├── 📦 Масова відправка (ZIP-пакет)
    ├── 📋 Заявки API (KDP API / Google Books / D2D)
    ├── 💰 Виплати роялті
    ├── ⚙️ Сервіси (toggle on/off)
    └── 📜 Договір з автором (повний текст + accept bar)
```
