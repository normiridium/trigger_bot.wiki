# Переменные окружения

Источник правды — `.env.example` в основном репозитории. Wiki описывает назначение ключей, но перед релизом всё равно сверяйте с `.env.example`.

## База
- `TELEGRAM_BOT_TOKEN` — токен Telegram-бота.
- `PATH` — путь для systemd/ручного запуска; важен для `go`, `ffmpeg`, `yt-dlp`, `node`.
- `MONGO_URI` — MongoDB URI.
- `OPENAI_API_KEY` — OpenAI API key.
- `OPENAI_MODEL` — основная текстовая модель.
- `OPENAI_WEB_SEARCH_MODEL` — модель для web-search сценариев.
- `OPENAI_ORIENTATION_MODEL` — модель для orientation/классификации.
- `AUDIO_TRANSCRIPTION_MODEL` — модель расшифровки аудио.
- `SERPAPI_KEY`, `SERPAPI_ENGINE` — поиск картинок.

## Telegram endpoints
- `TELEGRAM_BOT_API_ENDPOINT` — кастомный Bot API endpoint, например локальный telegram-bot-api.
- `TELEGRAM_BOT_FILE_ENDPOINT` — кастомный file endpoint.

Для OpenAI image/audio URL не должен быть `127.0.0.1`: внешняя OpenAI-инфраструктура не сможет скачать локальную ссылку.

## Доступы и админка
- `ALLOWED_CHAT_IDS` — список разрешённых group/supergroup chat id.
- `ADMIN_ENABLED` — включает web-админку.
- `ADMIN_BIND` — bind адрес web-админки, например `127.0.0.1:8090` или `:8090`.
- `ADMIN_TOKEN` — токен входа в админку.
- `BOT_COMMANDS_SYNC_ON_START` — синхронизировать меню команд Telegram при старте.
- `BOT_COMMANDS_SYNC_INTERVAL_MIN` — периодическая синхронизация меню команд; `0` отключает периодический цикл.
- `BOT_COMMANDS_LANGS` — языки командного меню, например `ru`.

## GPT и контекст
- `USER_DAILY_BOT_MESSAGES_LIMIT` — лимит GPT-ответов на пользователя.
- `GPT_REPLY_REACTION_CHANCE_PERCENT` — шанс реакции на GPT reply.
- `GPT_EDIT_WAIT_SEC`, `GPT_EDIT_WAIT_MAX_SEC` — ожидание стабилизации edited messages.
- `GPT_HUMAN_PAUSE`, `GPT_HUMAN_PAUSE_MIN_MS`, `GPT_HUMAN_PAUSE_MAX_MS`, `GPT_HUMAN_PAUSE_LOG` — человекоподобная пауза.
- `GPT_LINK_CONTEXT_ENABLED`, `GPT_LINK_CONTEXT_MAX_URLS`, `GPT_LINK_CONTEXT_MAX_CHARS` — добавление содержимого ссылок в GPT-контекст.
- `GPT_MARKDOWN_DIVIDER_EMOJI` — HTML/custom emoji-разделитель для Markdown/GPT-ответов.
- `OLENYAM_CONTEXT_MESSAGES` — глубина локального контекста чата.
- `CHAT_SUMMARY_EVERY_MESSAGES`, `CHAT_SUMMARY_POOL_MESSAGES` — авто-сводка чата.

## Музыка
- `SPOTIPY_CLIENT_ID`, `SPOTIPY_CLIENT_SECRET` — Spotify API.
- `YA_MUSIC_TOKEN` — Яндекс.Музыка.
- `VK_COOKIES_FILE` — основной способ работы VK Music.
- `VK_USER_AGENT` — опциональный UA для VK web/ffmpeg; cookies-файл UA не содержит.
- `VK_PROXY_URL` — прокси для VK web.
- `FIXIE_SOCKS_HOST` — общий SOCKS-прокси fallback.

Подробнее: [Музыка и VK](Music-and-VK).

## Медиа
- `TRIGGER_BOT_TMP_DIR` — общий runtime tmp/cache корень бота. Рекомендуется задавать явно, например `/home/appuser/trigger_admin_bot/var/tmp`, чтобы временные файлы не разлетались по системному `/tmp`.
- `TRIGGER_BOT_TMP_CLEAN_ON_START`, `TRIGGER_BOT_TMP_MAX_AGE_SEC` — безопасная очистка старых bot-tmp файлов при старте. Чистятся только известные префиксы бота; минимум TTL — 1 час.
- `AUDIO_FORMAT`, `AUDIO_QUALITY` — общий аудиоформат и качество.
- `MEDIA_DOWNLOAD_INTERACTIVE` — кнопки выбора формата.
- `MEDIA_DOWNLOAD_WORKERS`, `MEDIA_DOWNLOAD_QUEUE` — очередь скачивания.
- `MEDIA_DOWNLOAD_MAX_MB`, `TELEGRAM_UPLOAD_MAX_MB` — лимиты размера.
- `MEDIA_DOWNLOAD_MAX_HEIGHT`, `MEDIA_VIDEO_MAX_DURATION_SEC` — ограничения видео.
- `MEDIA_VIDEO_TRANSCODE_TIMEOUT_SEC`, `MEDIA_DOWNLOAD_TIMEOUT_SEC` — таймауты.
- `COUB_MEDIA_DOWNLOAD_TIMEOUT_SEC`, `COUB_LOOP_SECONDS` — Coub.
- `TELEGRAM_SEND_RETRY_ATTEMPTS`, `TELEGRAM_SEND_RETRY_MAX_SEC` — повторы Telegram send.
- `MEDIA_PROGRESS_MIN_EDIT_INTERVAL_MS` и `MEDIA_PROGRESS_BAR_*` — progress bar.
- `YTDLP_BIN`, `YTDLP_EXTRACTOR_ARGS`, `YTDLP_COOKIES_FILE`, `YTDLP_COOKIES_FROM_BROWSER` — yt-dlp.

Подробнее: [Media Download](Media-Download) и [Ограничения и качество](Media-Limits-and-Quality).

## Голосовой перевод
- `VOICE_TRANSCRIPTION_ENABLED` — авто-транскрибация voice для trigger matching.
- `VOICE_TRANSLATE_PROVIDER` — провайдер перевода.
- `VOICE_TRANSLATE_SRCLANG`, `VOICE_TRANSLATE_RESLANG` — исходный и целевой языки VOT.
- `VOICE_TRANSLATE_TMP_DIR` — tmp/cache директория voice translate; если пусто, используется `TRIGGER_BOT_TMP_DIR/voice`.
- `VOICE_TRANSLATE_CACHE_TTL_SEC`, `VOICE_TRANSLATE_TMP_MAX_AGE_SEC` — TTL.
- `VOICE_TRANSLATE_TIMEOUT_SEC` — общий таймаут.
- `VOICE_TRANSLATE_WORKERS`, `VOICE_TRANSLATE_QUEUE` — очередь.
- `VOICE_TRANSLATE_MAX_MB` — лимит результата.
- `VOICE_TRANSLATE_PUBLIC_BASE_URL`, `VOICE_TRANSLATE_SHARE_TTL_SEC` — share-ссылки.
- `VOT_CLI_BIN`, `VOICE_TRANSLATE_NODE_BIN` — VOT/voice-translate CLI.

Подробнее: [Голосовой перевод](Voice-Translate).

## tg-ops-service
- `CLEAR_CHAT_OPS_URL`
- `CLEAR_CHAT_OPS_TOKEN`
- `CLEAR_CHAT_OPS_TIMEOUT_SEC`
- `CLEAR_CHAT_CONFIRM_TTL_SEC`
- `CLEAR_CHAT_TIMEOUT_SEC`
- `MTPROTO_SETUP_TTL_SEC`

`tg_ops_service` не должен быть открыт наружу без токена и сетевого ограничения.

## Кеши, очереди, debug
- `ADMIN_CACHE_TTL_SEC`, `USER_INDEX_MAX`, `CHAT_RECENT_MAX_MESSAGES`, `CHAT_RECENT_MAX_AGE_SEC`
- `REPLY_AUDIO_FETCH_TAGS`
- `QS_HISTORY_MAX_MESSAGES`, `QS_SESSION_TTL_SEC`
- `QUOTE_API_URI`
- `TRIGGER_ACTION_WORKERS`, `TRIGGER_ACTION_QUEUE`
- `TELEGRAM_DROP_PENDING_UPDATES_ON_START`, `TELEGRAM_STARTUP_OLD_UPDATE_GRACE_SEC`
- `MOD_CONFIRM_TTL_SEC`, `DISALLOWED_CHAT_NOTICE_TTL_SEC`
- `DEBUG_TRIGGER_LOG`, `DEBUG_GPT_LOG`, `DEBUG_WEB_SEARCH_LOG`, `CHAT_ERROR_LOG`, `LOG_TEXT_CLIP_CHARS`
- `WEB_TEMPLATE_DIR`, `WEB_STATIC_DIR`

## Что не добавлять в новые `.env`
- Старые alias-ключи, оставшиеся только для совместимости старых инсталляций.
- VK API-token путь для музыки: для новых установок используется только `VK_COOKIES_FILE`.
- Ручной JSON-index для voice translate: кеш живёт в MongoDB и `VOICE_TRANSLATE_TMP_DIR`.
