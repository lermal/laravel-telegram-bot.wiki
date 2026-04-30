# Console Polling

> [English version](./ConsolePolling) | [Русская версия](./ConsolePolling.ru)

## Основная идея

`telegram:poll` запускает long polling и отправляет Telegram update в зарегистрированные handler-классы.
Этот режим удобен для локальной разработки, fallback-сценариев и управляемых воркеров.

## Команда

```bash
php artisan telegram:poll
```

Доступные опции:

- `--once`: выполнить только одну итерацию polling
- `--max-iterations=N`: остановиться после `N` циклов polling
- `--stop-when-empty`: остановиться, когда Telegram вернет пустой batch update

## Практические примеры

Одна итерация:

```bash
php artisan telegram:poll --once
```

Остановиться после двух циклов:

```bash
php artisan telegram:poll --max-iterations=2
```

Остановиться при пустом batch:

```bash
php artisan telegram:poll --stop-when-empty
```

## Конфигурация polling

```dotenv
TELEGRAM_POLL_LIMIT=100
TELEGRAM_POLL_TIMEOUT=30
TELEGRAM_POLL_SLEEP_MS=1000
TELEGRAM_POLL_ERROR_BACKOFF_INITIAL_MS=500
TELEGRAM_POLL_ERROR_BACKOFF_MAX_MS=8000
TELEGRAM_POLL_LOCK_SECONDS=40
TELEGRAM_POLL_OFFSET_CACHE_KEY=telegram.polling.offset
TELEGRAM_HTTP_TIMEOUT=20
```

Что настраивают эти ключи:

- `TELEGRAM_POLL_LIMIT`: сколько update запрашивать за один вызов
- `TELEGRAM_POLL_TIMEOUT`: timeout long polling запроса
- `TELEGRAM_POLL_SLEEP_MS`: пауза между циклами
- `TELEGRAM_POLL_ERROR_BACKOFF_*`: backoff для повторов после ошибок
- `TELEGRAM_POLL_LOCK_SECONDS`: TTL блокировки от параллельных циклов
- `TELEGRAM_POLL_OFFSET_CACHE_KEY`: cache key для хранения следующего offset
- `TELEGRAM_HTTP_TIMEOUT`: HTTP timeout клиента; polling timeout автоматически поджимается ниже этого значения

## Поведение во время выполнения

- Команда сохраняет id активного polling-процесса в cache.
- Новый процесс может безопасно заменить старый.
- Offset сохраняется после обработки update (`max update_id + 1`).
- Ошибки соединения и неожиданные ошибки логируются, токен в сообщениях маскируется.
- В режиме без `--once` применяется экспоненциальный error backoff.

## Telemetry-события

Команда диспатчит события пакета:

- `PollingStarted`
- `PollingStopped`
- `PollingError`
- `UpdateProcessed`
- `UpdateProcessingFailed`

## Диагностика проблем

- Polling завершается сразу:
  - проверь, не передан ли `--once` или `--max-iterations`
  - проверь, не сработал ли `--stop-when-empty`
- Update не обрабатываются:
  - проверь, что бот реально получает сообщения в Telegram
  - проверь, что handlers зарегистрированы в `config/telegram.php`
- Частые timeout или connection errors:
  - увеличь `TELEGRAM_HTTP_TIMEOUT`
  - подбери `TELEGRAM_POLL_TIMEOUT` и backoff-значения

## Следующий шаг

- Перейди к [Webhook](./Webhook.ru)
- Или посмотри [Telegram Client](./TelegramClient.ru)
