# Логи и диагностика

## Включить подробные логи
```env
DEBUG_TRIGGER_LOG=true
DEBUG_GPT_LOG=true
CHAT_ERROR_LOG=true
```

## Смотреть systemd логи
```bash
sudo journalctl -u trigger-admin-bot.service -f -l
```

## Частые признаки
- `Conflict: terminated by other getUpdates request` — запущено несколько экземпляров бота
- `yt-dlp failed` — проблема с `yt-dlp`/Python/ограничениями источника
- `Request Entity Too Large` — Telegram лимит на отправку
