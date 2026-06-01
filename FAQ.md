# FAQ

## Бот молчит в группе
- Проверьте BotFather privacy mode: `/setprivacy` -> `Disable`.
- Проверьте `ALLOWED_CHAT_IDS`.
- Проверьте, что бот видит сообщения и не заблокирован правами группы.
- Включите `DEBUG_TRIGGER_LOG=true`.

## Voice trigger не сработал
- Включите `VOICE_TRANSCRIPTION_ENABLED=true`.
- Проверьте `OPENAI_API_KEY` и `AUDIO_TRANSCRIPTION_MODEL`.
- Посмотрите journal на ошибки скачивания Telegram file.

## `/translate_voice` пишет ошибку
- Проверьте `VOT_CLI_BIN`, `VOICE_TRANSLATE_NODE_BIN`.
- Проверьте `TELEGRAM_BOT_FILE_ENDPOINT`.
- Проверьте размер файла и `VOICE_TRANSLATE_MAX_MB`.
- Смотрите подробности в `journalctl`.

## VK Music не работает
- Для новых установок нужен `VK_COOKIES_FILE`; API-token путь для музыки не считаем рабочей схемой.
- Cookies должны быть актуальные и в Netscape format.
- Если VK режет доступ, проверьте `VK_PROXY_URL` или `FIXIE_SOCKS_HOST`.
- Проверьте `VK_USER_AGENT`, если cookies сняты из специфичного клиента.

## Не качает YouTube/Instagram/Pinterest/X
- Обновите `yt-dlp`.
- Проверьте `YTDLP_EXTRACTOR_ARGS`.
- Для закрытых/возрастных/региональных источников могут понадобиться cookies/proxy.
- Проверьте лимиты `MEDIA_DOWNLOAD_MAX_MB`, `MEDIA_VIDEO_MAX_DURATION_SEC`.

## Бот спамит progress bar
- Увеличьте `MEDIA_PROGRESS_MIN_EDIT_INTERVAL_MS`.
- Уменьшите очереди/воркеры media download.

## Ошибка Markdown/HTML отправки
- Смотрите подробности в логах.
- Проверьте незакрытые HTML-теги и спецсимволы.
- Для custom emoji используйте валидный `<tg-emoji emoji-id="...">x</tg-emoji>`.

## Как быстро проверить окружение
```bash
cd /home/appuser/trigger_admin_bot
make preflight
git diff --check
systemctl status trigger-admin-bot.service --no-pager -n 50
```
