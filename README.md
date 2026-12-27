# Cargo Bot

Telegram-бот для карго-сервиса Китай → Таджикистан. Клиент регистрируется и получает свой Client ID, а администратор ведёт груз от склада в Китае до выдачи в Душанбе или Худжанде. Один код работает в двух режимах: long polling на Railway и webhook на Render.

**In English.** A Telegram bot for a China to Tajikistan cargo service: client registration with a permanent ID, warehouse intake with photos, consolidation, shipments, delivery to pickup points and payment records. Python, aiogram 3, PostgreSQL.

## Путь груза

```text
Клиент            /start → Client ID C000001 → адрес склада в Китае
Склад в Китае     трек-номер → приёмка /receive → Cargo CG000001 (вес, объём, фото)
Консолидация      несколько Cargo одного клиента → CS000001
Отправка          партия → Shipment SH000001 → выезд, транзит, прибытие, таможня
Таджикистан       пункт выдачи → Delivery → выдача и оплата в TJS (PY000001)
```

На каждом шаге клиент получает уведомление и видит в боте только свои грузы.

## Возможности текущего этапа

- регистрация клиента по Telegram user ID;
- постоянный уникальный Client ID в формате `C000001`;
- профиль клиента;
- персонализированное сообщение с адресом китайского склада;
- привязка Chinese Tracking Number администратором к Client ID;
- клиентский просмотр трек-номеров и их статусов;
- админский поиск по трек-номеру и Client ID;
- складская приёмка администратором по команде `/receive`;
- постоянный уникальный Cargo ID в формате `CG000001`;
- сохранение фактического веса, объёма, количества мест и описания;
- от 1 до 10 фотографий груза через Telegram file ID;
- уведомление клиента о приёмке и раздел «🚚 Мои грузы»;
- админский список и поиск принятых Cargo;
- консолидация 2–50 Cargo одного клиента на китайском складе;
- постоянный Consolidation ID вида `CS000001`;
- итоговые параметры и фотографии объединённой упаковки;
- клиентский раздел «🔗 Мои консолидации»;
- создание партии отправки из отдельных Cargo и готовых Consolidation;
- постоянный Shipment ID вида `SH000001`;
- фиксация фактического выезда из Китая и уведомление каждого клиента только о его грузах;
- клиентский раздел «🚛 Мои отправления»;
- последовательное движение Shipment: выезд, транзит, прибытие и таможня;
- история статусов Shipment без раскрытия внутренних примечаний клиенту;
- администраторские пункты выдачи Душанбе и Худжанда без встроенных выдуманных адресов;
- отдельный Delivery ID для каждого клиента внутри Shipment;
- внутренняя доставка до статуса «Готов к получению»;
- клиентский раздел «📍 Моя доставка»;
- ручная фиксация фактической выдачи клиенту или представителю;
- ручная фиксация оплаты в TJS с постоянным Payment ID вида `PY000001`;
- завершение Delivery и связанных грузов только после выдачи и оплаты;
- создание и просмотр существующих запросов;
- управление статусами запросов администратором.
- добровольная пошаговая инструкция `/guide` и отдельная `/admin_guide`;
- сортировка по Client ID: `/clients`, `/client C000001`, `/client_cargos C000001`.
- предварительный калькулятор доставки по весу для клиента и администратора.
- необязательный интерактивный учебный заказ от выбора товара до условной выдачи и оплаты.

## Стек

- Python 3.11+
- aiogram 3 и aiohttp
- asyncpg и PostgreSQL/Supabase
- python-dotenv
- Docker

## Установка

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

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
docs/                   спецификация Cargo MVP
```

## Тесты

```powershell
python -m unittest discover -s tests -v
```

Smoke-тесты не запускают polling, HTTP-сервер, Telegram API или PostgreSQL.

## Документация

- [Как работает бот: от заказа до выдачи](docs/WORKFLOW.md)
- [Настройка, развёртывание и миграции](docs/DEPLOY.md)
- [Ручная проверка перед релизом](docs/MANUAL_CHECK.md)
- [Спецификация MVP](docs/CARGO_MVP_SPEC.md)
