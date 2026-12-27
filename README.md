# Cargo Bot

Telegram-бот для карго-сервиса Китай → Таджикистан. Клиент регистрируется и получает свой Client ID, а администратор ведёт груз от склада в Китае до выдачи в Душанбе или Худжанде. Один код работает в двух режимах: long polling на Railway и webhook на Render.

**In English.** A Telegram bot for a China to Tajikistan cargo service: client registration with a permanent ID, warehouse intake with photos, consolidation, shipments, delivery to pickup points and payment records. Python, aiogram 3, PostgreSQL.

**Статус:** MVP, в разработке. Оплата фиксируется вручную, онлайн-платежей нет.

## Путь груза

```text
Клиент            /start → Client ID C000001 → адрес склада в Китае
Склад в Китае     трек-номер → приёмка /receive → Cargo CG000001 (вес, объём, фото)
Консолидация      несколько Cargo одного клиента → CS000001
Отправка          партия → Shipment SH000001 → выезд, транзит, прибытие, таможня
Таджикистан       пункт выдачи → Delivery → выдача и оплата в TJS (PY000001)
```

На каждом шаге клиент получает уведомление и видит в боте только свои грузы.

## Возможности

Клиент:

- регистрация и постоянный Client ID (`C000001`);
- адрес склада в Китае со своим Client ID для указания на посылке;
- трек-номера, грузы, консолидации, отправления и доставка: только свои;
- уведомления о приёмке и смене статуса;
- калькулятор доставки по весу `/calc`;
- учебный заказ `/demo`, который ничего не пишет в базу.

Администратор:

- привязка китайских трек-номеров к клиентам;
- приёмка на складе `/receive`: вес, объём, число мест, до 10 фотографий;
- консолидация от 2 до 50 грузов одного клиента;
- партии отправки и статусы: выезд, транзит, прибытие, таможня;
- пункты выдачи в Душанбе и Худжанде;
- фиксация выдачи и оплаты в TJS;
- поиск клиентов и грузов по Client ID.

Полный список команд бот показывает администратору в меню.

## Стек

- Python 3.11+
- aiogram 3 и aiohttp
- asyncpg и PostgreSQL/Supabase
- python-dotenv
- Docker

## Запуск

Нужны Python 3.11+, PostgreSQL и токен бота от [@BotFather](https://t.me/BotFather).

macOS и Linux:

```sh
git clone https://github.com/Komron-Nazarov/Tg-Cargo-Bot.git
cd Tg-Cargo-Bot
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

В `.env` заполните `BOT_TOKEN`, `ADMIN_ID` (Telegram ID администратора) и параметры `DB_*`. Для локального PostgreSQL без SSL укажите `DB_SSL=disable`. Затем запустите бота:

```sh
python main.py
```

Миграции применяются при старте. Режим webhook и развёртывание описаны в [docs/DEPLOY.md](docs/DEPLOY.md).

## Структура

```text
main.py                 выбор режима запуска
bot_app.py              общие Bot, Dispatcher, routers и команды
config.py               загрузка и проверка настроек
database.py             создание asyncpg-пула
runners/polling.py      Railway long polling
runners/webhook.py      Render webhook и /health
handlers/               Telegram-обработчики, включая completion.py для выдачи и оплаты
repositories/           SQL-запросы, включая completions.py
services/               валидация и форматирование, включая completion_service.py
migrations/             механизм и SQL-файлы миграций
tests/                  smoke-тесты без Telegram и PostgreSQL
docs/                   описание процесса, деплой, ручная проверка
```

## Тесты

```sh
python -m unittest discover -s tests -v
```

Smoke-тесты не запускают polling, HTTP-сервер, Telegram API или PostgreSQL.

## Документация

- [Как работает бот: от заказа до выдачи](docs/WORKFLOW.md)
- [Настройка, развёртывание и миграции](docs/DEPLOY.md)
- [Ручная проверка перед релизом](docs/MANUAL_CHECK.md)
