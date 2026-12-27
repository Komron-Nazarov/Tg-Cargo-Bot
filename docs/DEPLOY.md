# Настройка, развёртывание и миграции

## Общие переменные окружения

```dotenv
BOT_TOKEN=
ADMIN_ID=
DB_HOST=
DB_PORT=5432
DB_NAME=
DB_USER=
DB_PASSWORD=
DB_SSL=require
DEPLOY_MODE=polling
CHINA_WAREHOUSE_ADDRESS=
CHINA_WAREHOUSE_RECIPIENT=
CHINA_WAREHOUSE_PHONE=
PRICE_PER_KG_USD=2.8
```

Секреты нельзя добавлять в Git. Для Supabase используется `DB_SSL=require`; для локального PostgreSQL без SSL — `DB_SSL=disable`. Переменные китайского склада необязательны: если `CHINA_WAREHOUSE_ADDRESS` пуст, бот продолжит работать и покажет клиенту, что адрес ещё не настроен.

## Railway: long polling

Для Railway достаточно добавить к общим переменным:

```dotenv
DEPLOY_MODE=polling
```

Команда запуска остаётся общей:

```text
python main.py
```

Перед запуском polling приложение удаляет ранее установленный webhook без удаления накопившихся обновлений.

## Render: webhook

Создайте Render Web Service из того же репозитория и используйте Dockerfile. Добавьте общие переменные и:

```dotenv
DEPLOY_MODE=webhook
WEBHOOK_BASE_URL=https://your-service.onrender.com
WEBHOOK_PATH=/telegram/webhook
WEBHOOK_SECRET=replace-with-random-secret
PORT=10000
```

`WEBHOOK_BASE_URL` должен быть внешним HTTPS-адресом Render. `WEBHOOK_SECRET` — отдельная случайная строка из букв, цифр, `_` и `-`; это не `BOT_TOKEN`.

Render передаёт `PORT` автоматически. Приложение слушает `0.0.0.0:$PORT`, устанавливает webhook при старте и намеренно не удаляет его при shutdown, чтобы следующий Telegram webhook мог разбудить уснувший сервис.

Проверка HTTP-сервиса:

```text
GET https://your-service.onrender.com/health
```

Ожидаемый ответ:

```json
{"status": "ok"}
```

`/health` не обращается к PostgreSQL.

Render Free засыпает после периода без входящих запросов. Первое сообщение после сна может обрабатываться с задержкой из-за холодного запуска; Telegram обычно повторяет недоставленный webhook.

## Важное ограничение Telegram

**Не запускайте Railway polling и Render webhook одновременно с одним `BOT_TOKEN`.** Telegram не поддерживает одновременную нормальную работу webhook и `getUpdates` для одного бота.

Для параллельного сравнения используйте два тестовых бота с разными токенами. Предпочтительно использовать и отдельный тестовый проект Supabase.

Если токен один:

- Railway → Render: остановите Railway, задайте Render-переменные и запустите Render;
- Render → Railway: остановите Render, установите `DEPLOY_MODE=polling` и запустите Railway — приложение само удалит webhook.

## Проверка установленного webhook

Telegram Bot API позволяет проверить состояние webhook методом `getWebhookInfo`. Подставляйте токен только локально и не сохраняйте команду с реальным токеном в Git или публичных логах:

```text
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getWebhookInfo
```

В polling-режиме поле `url` должно быть пустым. В Render webhook-режиме оно должно содержать адрес из `WEBHOOK_BASE_URL` и `WEBHOOK_PATH`.

## Миграции

Миграции из `migrations/sql` выполняются по имени файла. Версии и контрольные суммы записываются в `schema_migrations`.

Оплата на текущем этапе фиксируется владельцем вручную. Бот не принимает деньги онлайн, не рассчитывает тариф автоматически и не заменяет бухгалтерскую или фискальную систему.

Правила:

1. Не редактировать уже применённую миграцию.
2. Для изменения схемы создавать следующий SQL-файл.
3. Перед production-миграцией сделать резервную копию.
4. Сначала проверять миграции на копии базы.

Первая миграция создаёт исходную таблицу `orders`. Миграция `002_create_clients.sql` отдельно создаёт клиентов и не изменяет `orders`. Client ID формируется из PostgreSQL identity, поэтому параллельные регистрации не используют небезопасный `MAX + 1`.

Миграция `003_create_china_trackings.sql` создаёт отдельную таблицу предварительно заявленных китайских трек-номеров. Уникальное ограничение PostgreSQL защищает от одновременного добавления одного номера разными пользователями. Миграция не изменяет `orders` или `clients`.

Миграция `004_create_cargos.sql` расширяет статусы tracking значением `received`, создаёт таблицы `cargos` и `cargo_photos`, а также их индексы и ограничения. Cargo ID формируется из PostgreSQL identity. Один tracking может принадлежать только одному Cargo. Миграция не изменяет таблицы `orders` и `clients` и не редактирует миграции `001–003`.

Миграция `005_create_consolidations.sql` добавляет Cargo-статус `consolidated` и создаёт `consolidations`, `consolidation_items` и `consolidation_photos`. Consolidation ID формируется из PostgreSQL identity. Миграция не редактирует миграции `001–004` и не изменяет `orders`, `clients` или `china_trackings`.

Миграция `006_create_shipments.sql` добавляет статус выезда для Cargo и Consolidation, создаёт `shipments` и `shipment_items`, а также ограничения, не позволяющие повторно отправить один объект. Shipment ID формируется из PostgreSQL identity. Миграция не редактирует `001–005` и не изменяет `orders`, `clients` или `china_trackings`.

Миграция `007_create_shipment_events.sql` расширяет статусы Shipment, Cargo и Consolidation и создаёт неизменяемую историю `shipment_events`. Уникальность `(shipment_id, to_status)` защищает от повторного создания этапа. Миграция не редактирует `001–006` и не изменяет `orders`, `clients`, `china_trackings`, фотографии или состав Shipment.

Миграция `008_create_pickup_deliveries.sql` создаёт `pickup_points`, `shipment_deliveries` и `delivery_events`, а также добавляет статусы внутреннего движения Cargo и Consolidation. Она не добавляет готовые пункты или адреса. Уникальность Shipment + Client разрешает только одну Delivery клиента в одной партии.

Миграция `009_create_handovers_payments.sql` добавляет статусы фактической выдачи и завершения, создаёт `handover_records` и `payment_records`. Для одной Delivery разрешены ровно одна запись выдачи и одна запись оплаты. Сумма хранится как `NUMERIC(14,2)` в TJS, а Payment ID формируется из PostgreSQL identity. Паспортные данные, изображения документов и онлайн-оплата не сохраняются.
