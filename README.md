# qa-fullstack-portfolio
# QA Full-Stack Portfolio — E-Commerce Checkout

Репозиторий с практическими артефактами по ручному и автоматизированному тестированию на примере платёжного контура e-commerce (авторизация, корзина, промокоды, `POST /orders`, банковские вебхуки).

## Цель проекта
Систематизировать навыки QA Full-Stack в формате *proof of work*: от тест-стратегии и тест-дизайна до API/SQL-проверок, автотестов на Python и CI/CD[cite: 3, 4].

## Стек и инструменты
- **Тест-дизайн и документация:** Markdown, BVA, таблицы решений, чек-листы, баг-репорты
- **API:** REST API, Postman, Newman
- **БД:** PostgreSQL (SQL-запросы, целостность данных, транзакции)
- **Автоматизация:** Python, `pytest`, `httpx`/`requests`, Pydantic, Playwright
- **CI/CD:** Git, GitHub Actions

## Структура репозитория
- `docs/test-strategy.md` — стратегия тестирования и smoke-матрица для checkout
- `docs/bug-reports.md` — баг-репорты и тест-дизайн (BVA, таблицы решений) *(в процессе)*
- `postman/` — коллекции API-тестов и скрипты проверок *(в планах)*
- `sql/` — SQL-скрипты для проверки консистентности данных *(в планах)*
- `tests/` — автотесты API и UI на Python *(в планах)*
- `.github/workflows/` — пайплайн CI для прогона smoke/API-тестов *(в планах)*

## Текущий прогресс
- [x] `docs/test-strategy.md` — описан критический путь, smoke-набор и матрица по уровням (Unit / API / E2E) и рискам (функционал, надёжность, безопасность)
- [ ] `docs/bug-reports.md` — баг-репорт и таблица решений для промокодов / оплаты
- [ ] `postman/` — позитивные и негативные проверки REST API + Newman
- [ ] `sql/` — аудит данных и проверка транзакций
- [ ] `tests/` — `pytest` + Playwright + GitHub Actions
