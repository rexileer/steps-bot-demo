# Steps Bot (demo)

Демо-бот для учета шагов/прогулок, баланса и заказов. Есть admin API и опциональная Django-админка. Все секреты вынесены в `.env`.

## Что внутри
- aiogram 3.x (бот)
- FastAPI admin API (PVZ/заказы)
- SQLAlchemy + Alembic
- PostgreSQL
- (Опционально) Django admin

## Быстрый запуск (demo)
1) Скопируйте и заполните `.env` (минимум `BOT_TOKEN`):
```bash
cp .env.example .env
```
2) Поднимите БД и сервисы:
```bash
docker-compose up -d --build
```
3) Примените миграции:
```bash
alembic upgrade head
```
4) Запустите бота (polling):
```bash
python -m app.steps_bot.main
```
5) Admin API (локально): `http://localhost:8000` (заголовок `API_Key` обязателен).

## Конфигурация
Секреты и ключи — только в `.env`. В репозитории — placeholder’ы.

## Структура
- `app/steps_bot/` — бот, сервисы, модели
- `app/admin/` — Django-админка (по желанию)

## Безопасность
- Нет реальных токенов в коде
- Для демо достаточно минимальных переменных окружения

## Лицензия
MIT