# Testing

> [Русская версия](./Testing.ru) | [English version](./Testing)

## Main idea

The package is tested with Pest on top of PHPUnit/Testbench.
Use this page to quickly run tests and validate key bot flows.

## Run tests

Run full test suite:

```bash
vendor/bin/pest
```

Compact output:

```bash
vendor/bin/pest --compact
```

Run one test by filter:

```bash
vendor/bin/pest --compact --filter="polls updates once and stores next offset"
```

## Test structure

- `tests/Feature`: command and integration behavior
- `tests/Unit`: low-level client behavior and internals
- `tests/TestCase.php`: package bootstrapping via Testbench

## What to verify after changes

- `telegram:install`:
  - asks required questions
  - writes values to `.env`
- Webhook flow:
  - secret validation (`403` on mismatch)
  - payload validation (`422` on invalid body)
- Polling flow:
  - offset progression
  - retry/backoff behavior
  - stop options (`--once`, `--max-iterations`, `--stop-when-empty`)

## Useful testing patterns

- Mock Telegram client via `TelegramClientInterface`.
- Fake events with `Event::fake()` for telemetry assertions.
- Use focused runs with `--filter` while iterating.

## Troubleshooting

- `Could not open input file: artisan`:
  - run tests via `vendor/bin/pest` in package root
- Random failures in polling tests:
  - check cache key isolation in test setup
- Network-dependent failures:
  - tests should mock API interactions; avoid real Telegram calls

## Next step

- Continue with [FAQ](./FAQ)
- Or review [Console Polling](./ConsolePolling)
