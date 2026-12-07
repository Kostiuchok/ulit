# Деплой — команди, Docker Compose, змінні середовища

> Перенесено з `CLAUDE.md` 2026-12-07 без змін тексту. Правила деплою (VPS, Caddy, `--force-recreate` ≠ rebuild, NextAuth v5, health check, діагностика) лишились у `CLAUDE.md`, розділ «🚀 Правила деплою на VPS». Звичайний деплой — автоматичний: push у `main` → CI → `infra/scripts/deploy.sh`; вручну на VPS не деплоїти без потреби (журнал #12, #16). Джерело правди — `infra/docker-compose*.yml`, `infra/scripts/deploy.sh`, `.env.example`; якщо розходиться, вірити коду.

## 🚀 Деплой на VPS

### Команди деплою (завжди з `/opt/knyha-platform`):

```bash
# Стандартний деплой з кодом (після git pull) — ЗАВЖДИ REBUILD
set -a; source .env.production; set +a
docker compose --project-name knyha -f infra/docker-compose.prod.yml up -d --build api web worker

# Тільки env змінні змінились (без зміни коду) — force-recreate БЕЗ --build
docker compose --project-name knyha -f infra/docker-compose.prod.yml up -d --force-recreate web

# Перевірити стан контейнерів
docker compose --project-name knyha -f infra/docker-compose.prod.yml ps

# Логи конкретного сервісу
docker logs knyha-web --tail=50
docker logs knyha-api --tail=50
```

---

## 🐳 Docker Compose (dev)

```yaml
services:
  postgres:  image: postgres:16-alpine,  port: 5432
  redis:     image: redis:7-alpine,      port: 6379
  minio:     image: minio/minio,         port: 9000/9001
  api:       build: ./apps/api,          port: 3001
  web:       build: ./apps/web,          port: 3000
  worker:    build: ./apps/worker        # Ubuntu 22.04 + LibreOffice + Pandoc + Ghostscript + Calibre
```

> Worker Dockerfile базується на `ubuntu:22.04` (НЕ alpine). Розмір ~1.5GB — нормально.

---

## ⚙️ Змінні середовища (.env)

```env
DATABASE_URL="postgresql://user:pass@localhost:5432/knyha"
REDIS_URL="redis://localhost:6379"

MINIO_ENDPOINT="localhost"
MINIO_PORT=9000
MINIO_ACCESS_KEY="minioadmin"
MINIO_SECRET_KEY="minioadmin"
MINIO_BUCKET_NAME="knyha-books"

NEXTAUTH_SECRET="your-secret"
NEXTAUTH_URL="http://localhost:3000"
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
