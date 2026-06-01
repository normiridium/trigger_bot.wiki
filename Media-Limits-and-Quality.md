# Ограничения и качество

## Главные лимиты
- `MEDIA_DOWNLOAD_MAX_MB` — верхний лимит скачивания.
- `TELEGRAM_UPLOAD_MAX_MB` — лимит отправки в Telegram.
- `MEDIA_DOWNLOAD_MAX_HEIGHT` — ограничение высоты исходного видео.
- `MEDIA_VIDEO_MAX_DURATION_SEC` — максимум длительности; `0` отключает лимит.
- `VOICE_TRANSLATE_MAX_MB` — лимит результата voice translate.

## Видео
Если файл слишком большой, бот пробует транскодировать/ужать видео под Telegram:
- ограничивает высоту;
- проверяет длительность;
- использует `ffmpeg`;
- учитывает `MEDIA_VIDEO_TRANSCODE_TIMEOUT_SEC`.

Если видео всё равно не влезает, отправка отменяется с короткой ошибкой.

## Аудио
- `AUDIO_FORMAT=mp3`
- `AUDIO_QUALITY=320K`

Spotify/Yandex/VK имеют отдельные ffmpeg/качество ключи, но общий media pipeline ориентируется на `AUDIO_FORMAT` и `AUDIO_QUALITY`.

## Telegram send retry
- `TELEGRAM_SEND_RETRY_ATTEMPTS`
- `TELEGRAM_SEND_RETRY_MAX_SEC`

Нужны для временных ошибок Telegram API и больших загрузок.

## Практика для слабой VPS
- `MEDIA_DOWNLOAD_WORKERS=1`
- `MEDIA_DOWNLOAD_QUEUE=8` или меньше.
- `MEDIA_DOWNLOAD_MAX_HEIGHT=720` или `480`.
- `MEDIA_VIDEO_MAX_DURATION_SEC=1800` или меньше.
- Не ставьте слишком частый progress edit.
