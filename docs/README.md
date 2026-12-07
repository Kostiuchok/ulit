# Документація ULIT — зміст

**Порядок читання на старті задачі:** [`PROJECT.md`](../PROJECT.md) (де ми зараз, що наступне) → [`CLAUDE.md`](../CLAUDE.md) (QUICK RESUME і правила) → [ALPHA-READINESS.md](./ALPHA-READINESS.md) / [ALPHA-SPRINTS.md](./ALPHA-SPRINTS.md) → спеки саме цієї задачі. `TASKS.md`, архіви й журнал рішень цілком наперед не читати.

## Робочі файли (у корені)

| Файл | Що в ньому |
|---|---|
| [ALPHA-SPRINTS.md](./ALPHA-SPRINTS.md) | Що робимо зараз — спринти до виходу з альфи |
| [ALPHA-READINESS.md](./ALPHA-READINESS.md) | Звіт і чекліст готовності до альфи |
| [TASKS.md](./TASKS.md) | Беклог: лише фази з відкритими пунктами (закрите — у [dev/tasks-archive/](./dev/tasks-archive/): `phases-closed.md` — закриті фази, `ridero-closed.md` — закрите з фаз Ridero) |
| [TECHNICAL-DECISIONS.md](./TECHNICAL-DECISIONS.md) | Чому прийняті технічні й бізнес-рішення |

## Папки

| Папка | Що в ній |
|---|---|
| [brand/](./brand/) | Опис продукту ([PRODUCT-BRIEF.md](./brand/PRODUCT-BRIEF.md)) і позиціювання бренду |
| [legal/](./legal/) | Договір з автором (оферта), умови використання, юридичний довідник для автора |
| [publishing/](./publishing/) | Видавнича довідка: ISBN/УДК, Книжкова палата, Amazon KDP, вимоги друкарні, глосарій конструкції книги |
| [specs/](./specs/) | Технічні завдання на великі фічі (T-2057 — рендер книги, T-2060 — «Вихідні дані») |
| [testing/](./testing/) | Чеклісти ручного тестування, роадмап тестів, аудити |
| [design/](./design/) | Прототип `knyha-complete.html` (24 екрани), вайрфрейми й стилі обкладинок `dashboard-ui/`, окремі скріншоти `screenshots/` |
| [research/](./research/) | Дослідження Ridero (як зроблено в них) і відкриті питання за ним |
| [dev/](./dev/) | Довідка для розробки: [ARCHITECTURE.md](./dev/ARCHITECTURE.md) (стек, структура, процес публікації, карта прототипу), [SCHEMA.md](./dev/SCHEMA.md), [API.md](./dev/API.md), [DEPLOY.md](./dev/DEPLOY.md), [GITSETUP.md](./dev/GITSETUP.md) (git і VPS); журнал рішень і прод-проблем по місяцях — [decisions/](./dev/decisions/README.md) |
| [ulit-reference/](./ulit-reference/) | Збережені сторінки Ridero — лише візуальний референс, код звідти не копіюється |

## Правила

- Новий документ — у відповідну папку, не в корінь `docs/`. У корені лише робочі файли зверху.
- Переміщуючи файл, шукати посилання на старий шлях: на документи посилаються коментарі в коді (`apps/`, `packages/`), а `docs/design/dashboard-ui/cover-styles/tokens.json` читає тест `apps/api/src/__tests__/cover-theme.test.ts`.
- Ручне тестування: новий раунд = новий датований файл `testing/TESTING-CHECKLIST-YYYY-MM-DD.md`. Старий чекліст (напр. `TESTING-CHECKLIST-2026-10-05.md`) не дописувати і не ділити.
- Історія рішень і прод-проблем — у `dev/decisions/<YYYY-MM>.md`, не в `CLAUDE.md`.
- Тексти в `legal/` — робочі копії. Сайт їх не читає: після правок текст треба перенести в код (де саме — сказано в кожному файлі).
