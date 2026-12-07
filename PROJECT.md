# PROJECT.md — де ми зараз

> Короткий покажчик, а не чекліст. Чеклісти й позначки `[x]` — лише в [`docs/ALPHA-SPRINTS.md`](./docs/ALPHA-SPRINTS.md) і [`docs/ALPHA-READINESS.md`](./docs/ALPHA-READINESS.md).
> Після кожної завершеної задачі в тому ж коміті оновити рядки «Зараз» і «Наступне» (правило в `CLAUDE.md`).
> Оновлено: 2026-12-07.

## Фаза

**До виходу з альфи.** Продукт живий: https://ulit.render.ua. Критерій виходу: автор доводить книгу до магазину → покупець платить через LiqPay і отримує файли → автор бачить роялті ([ALPHA-SPRINTS.md](./docs/ALPHA-SPRINTS.md), розділ «Alpha exit»).

## Зараз

- Наведення ладу в документах — зроблено й змерджено в `main` 2026-12-07 (`PROJECT.md`, правила в `CLAUDE.md`, довідка й журнал у `docs/dev/`, архіви `TASKS`).
- Спринт 2 прийнято повністю (2026-10-05). Поточний спринт — 3, «тести, щоб альфа не розсипалась» ([ALPHA-SPRINTS.md](./docs/ALPHA-SPRINTS.md), «Спринт 3»). Останні зміни в `main` — юридичні тексти (18.11).

## Наступне

1. Ключі LiqPay (sandbox) на прод — дія власника ([ALPHA-READINESS.md](./docs/ALPHA-READINESS.md), розділ A).
2. Живий прохід покупця з тестовою оплатою і прохід автора новим акаунтом ([ALPHA-READINESS.md](./docs/ALPHA-READINESS.md), розділи A і 3).
3. Перевірити наживо зроблене 05.10 ([ALPHA-READINESS.md](./docs/ALPHA-READINESS.md), розділ B).
4. Прибрати тестові книги з магазину ([ALPHA-READINESS.md](./docs/ALPHA-READINESS.md), розділ D).
5. PR #12 (тести Sprint 3): змерджити чи закрити ([ALPHA-SPRINTS.md](./docs/ALPHA-SPRINTS.md), «Спринт 3»).

## Блокери альфи

Порожні ключі LiqPay на проді, тому живий прохід покупця й роялті після реальної покупки неможливо перевірити. Деталі — [ALPHA-READINESS.md](./docs/ALPHA-READINESS.md), розділ A.

## Порядок читання на старті задачі

`PROJECT.md` → [`CLAUDE.md`](./CLAUDE.md) (QUICK RESUME і правила) → `docs/ALPHA-READINESS.md` / `docs/ALPHA-SPRINTS.md` → спеки саме цієї задачі.

## Де що лежить

- [`BUSINESS.md`](./BUSINESS.md) — бізнес-модель, канон комісії, гіпотези.
- [`docs/TECHNICAL-DECISIONS.md`](./docs/TECHNICAL-DECISIONS.md) — чому так (юридика, дистрибуція, договір).
- [`docs/README.md`](./docs/README.md) — зміст усієї документації.
- [`docs/dev/`](./docs/dev/) — довідка для розробки (архітектура, схема, API, деплой) і [журнал рішень](./docs/dev/decisions/README.md).
- [`docs/TASKS.md`](./docs/TASKS.md) — беклог відкритих фаз; закрите — у `docs/dev/tasks-archive/` ([закриті фази](./docs/dev/tasks-archive/phases-closed.md), [закрите з фаз Ridero](./docs/dev/tasks-archive/ridero-closed.md)).
