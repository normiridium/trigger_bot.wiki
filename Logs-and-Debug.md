# Логи и диагностика

## systemd
Поток логов:

```bash
sudo journalctl -u trigger-admin-bot.service -f -l
```

Последние строки:

```bash
sudo journalctl -u trigger-admin-bot.service --since '30 minutes ago' --no-pager | tail -n 220
```

Статус:

```bash
systemctl status trigger-admin-bot.service --no-pager -n 50
```

Рестарт:

```bash
sudo systemctl restart trigger-admin-bot.service
```

## Debug env
- `DEBUG_TRIGGER_LOG=true` — подробный trigger matching.
- `DEBUG_GPT_LOG=true` — GPT pipeline.
- `DEBUG_WEB_SEARCH_LOG=true` — web-search/template helpers.
- `GPT_HUMAN_PAUSE_LOG=true` — паузы GPT.
- `CHAT_ERROR_LOG=true` — короткие ошибки в чат и подробности в логах.
- `LOG_TEXT_CLIP_CHARS=200` — обрезка текста в логах.

## Частые симптомы
- `Conflict: terminated by other getUpdates request` — запущено два экземпляра бота.
- `invalid_image_url` от OpenAI — file URL Telegram недоступен извне, часто из-за локального `TELEGRAM_BOT_FILE_ENDPOINT`.
- `yt-dlp failed` — источник изменился, устарел `yt-dlp`, нужны cookies/proxy или лимиты.
- `Request Entity Too Large` — файл больше Telegram limit.
- `unauthorized` от tg-ops-service — неверный/пустой `CLEAR_CHAT_OPS_TOKEN`.

## Проверки
```bash
cd /home/appuser/trigger_admin_bot
git diff --check
/usr/local/go/bin/go test ./internal/app -run '^$'
make preflight
```

Полный тест:

```bash
/usr/local/go/bin/go test ./...
```
