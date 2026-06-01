# Голосовой перевод

Команда `/translate_voice` работает в reply на `voice`, `audio`, `video` и часть media-сообщений.

## Что умеет
- Распознать/перевести речь.
- Вернуть текст.
- Вернуть аудио.
- Вернуть субтитры.
- Сделать аудиомикс.
- Сделать видеомикс, если исходник видео.
- Сгенерировать share-ссылку, если настроен публичный base URL.

## Использование
1. Ответьте на voice/audio/video сообщением:

```text
/translate_voice
```

2. Выберите действие кнопкой, если бот показывает меню.

## Ключи
- `VOICE_TRANSCRIPTION_ENABLED` — авто-транскрибация voice для trigger matching.
- `VOICE_TRANSLATE_PROVIDER` — провайдер.
- `VOICE_TRANSLATE_SRCLANG` — язык исходной речи, например `en`.
- `VOICE_TRANSLATE_RESLANG` — язык результата, например `ru`.
- `VOICE_TRANSLATE_TMP_DIR` — tmp/cache директория; если пусто, используется `TRIGGER_BOT_TMP_DIR/voice`.
- `VOICE_TRANSLATE_CACHE_TTL_SEC` — TTL кеша.
- `VOICE_TRANSLATE_TMP_MAX_AGE_SEC` — очистка tmp.
- `VOICE_TRANSLATE_TIMEOUT_SEC` — общий таймаут.
- `VOICE_TRANSLATE_WORKERS` / `VOICE_TRANSLATE_QUEUE` — очередь.
- `VOICE_TRANSLATE_MAX_MB` — лимит результата.
- `VOICE_TRANSLATE_PUBLIC_BASE_URL` — публичная база для share.
- `VOICE_TRANSLATE_SHARE_TTL_SEC` — TTL share-файлов.
- `VOT_CLI_BIN` — путь к VOT/voice-translate CLI.
- `VOICE_TRANSLATE_NODE_BIN` — путь к `node`, если CLI требует явного node.

## Telegram file endpoint
`TELEGRAM_BOT_FILE_ENDPOINT` влияет на скачивание файлов Telegram. Если ссылка должна быть доступна OpenAI/внешним сервисам, не используйте `127.0.0.1`.

## Кеш
Кеш результатов хранится в MongoDB и файлах в `VOICE_TRANSLATE_TMP_DIR`. Если `VOICE_TRANSLATE_TMP_DIR` пустой, файлы кладутся в `TRIGGER_BOT_TMP_DIR/voice`. Старый JSON-index ключ не нужен в новых установках.

## Частые проблемы
- “Не удалось выполнить голосовой перевод” — смотрите journal, обычно проблема в CLI, endpoint Telegram file, размере файла или таймауте.
- Нет реакции на voice как trigger — проверьте `VOICE_TRANSCRIPTION_ENABLED=true` и модель `AUDIO_TRANSCRIPTION_MODEL`.
- Share-ссылка не открывается — проверьте `VOICE_TRANSLATE_PUBLIC_BASE_URL`, reverse-proxy и tmp-директорию (`VOICE_TRANSLATE_TMP_DIR` или `TRIGGER_BOT_TMP_DIR/voice`).
