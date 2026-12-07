# API — маршрути Fastify

> Перенесено з `CLAUDE.md` 2026-12-07 без змін тексту. Початковий перелік маршрутів; відтоді їх стало більше. Джерело правди — `apps/api/src/modules/` (реєстрація — `apps/api/src/index.ts`), а префікси для браузера — `apps/web/next.config.mjs` `rewrites()` (журнал #17); якщо розходиться, вірити коду.

## 🌐 API Routes (Fastify)

```
# Auth
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me

# Books (автор)
GET    /api/books
POST   /api/books
GET    /api/books/:id
PATCH  /api/books/:id
DELETE /api/books/:id
POST   /api/books/:id/upload-docx
POST   /api/books/:id/upload-cover
POST   /api/books/:id/publish

# Store (публічний)
GET    /api/store/books
GET    /api/store/books/:slug
GET    /api/store/authors/:slug

# Admin
GET    /api/admin/books              # Всі книги
PATCH  /api/admin/books/:id/approve  # Схвалити
PATCH  /api/admin/books/:id/reject   # Відхилити
GET    /api/admin/distribution/queue # Черга відправки
PATCH  /api/admin/books/:id/distribution  # Оновити статус D2D/KDP/Google
POST   /api/admin/books/:id/export-package # ZIP для завантаження
GET    /api/admin/royalties
POST   /api/admin/royalties/:id/pay
GET    /api/admin/applications
PATCH  /api/admin/applications/:id

# Orders & Payments
POST   /api/orders
GET    /api/orders/:id
POST   /api/payments/liqpay/callback
POST   /api/payments/stripe/webhook
```
