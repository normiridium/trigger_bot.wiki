# Media Download

`media_link_audio` и специализированные media action-и используют `yt-dlp`, `ffmpeg` и внутренний pipeline отправки в Telegram.

## Поддерживаемые источники
- YouTube / youtu.be / media.youtube-like links.
- Instagram reels/posts.
- Pinterest photo/video.
- SoundCloud.
- VK video.
- TikTok.
- Coub.
- X/Twitter.
- Другие источники, которые умеет текущий `yt-dlp`.

## Action-и
- `media_link_audio` — общий downloader.
- `media_tiktok_download` — TikTok.
- `media_coub_download` — Coub.
- `media_x_download` — X/Twitter.

## Поведение
- YouTube и похожие источники могут показывать выбор `аудио`/`видео`, если `MEDIA_DOWNLOAD_INTERACTIVE=true`.
- Pinterest определяет фото/видео; фото отправляются как фото, а не как “video”.
- SoundCloud уходит в аудио-сценарий.
- Coub может собирать loop и работать с видео/аудио.
- X/Twitter имеет отдельную подпись/иконку.
- Instagram-карусель (пост из нескольких фото) уходит альбомом `sendMediaGroup`: клиент показывает его как галерею/слайдер с пролистыванием. Подпись первого фото — заголовок поста + счётчик «N фото»; больше 10 фото → несколько альбомов подряд (лимит Telegram 10 элементов). Карусели с видео внутри и одиночные фото идут прежним одиночным путём.

## Instagram карусели
- Определение сета: `yt-dlp --ignore-no-formats-error --dump-single-json`; если пост отдаёт плейлист из 2+ элементов без video-форматов — это фотосет.
- Скачивание: `yt-dlp --ignore-no-formats-error --skip-download --write-thumbnail -o "%(autonumber)03d.%(ext)s"` — по одному full-size изображению на элемент карусели, порядок сохраняется нумерацией.
- Отправка: `splitMediaGroupChunks` (по 10) + `sendPhotoAlbumFromFiles`; временный каталог удаляется после отправки. Лог: `media instagram album` / `send photo album chunk ok`.

## Ключи
- `MEDIA_DOWNLOAD_INTERACTIVE`
- `MEDIA_DOWNLOAD_WORKERS`
- `MEDIA_DOWNLOAD_QUEUE`
- `MEDIA_DOWNLOAD_TIMEOUT_SEC`
- `MEDIA_DOWNLOAD_MAX_MB`
- `MEDIA_DOWNLOAD_MAX_HEIGHT`
- `MEDIA_VIDEO_MAX_DURATION_SEC`
- `MEDIA_VIDEO_TRANSCODE_TIMEOUT_SEC`
- `COUB_MEDIA_DOWNLOAD_TIMEOUT_SEC`
- `COUB_LOOP_SECONDS`
- `YTDLP_BIN`
- `YTDLP_EXTRACTOR_ARGS`
- `YTDLP_COOKIES_FILE`
- `YTDLP_COOKIES_FROM_BROWSER`
- `FIXIE_SOCKS_HOST`

## Progress bar
- `MEDIA_PROGRESS_MIN_EDIT_INTERVAL_MS`
- `MEDIA_PROGRESS_BAR_LEFT`
- `MEDIA_PROGRESS_BAR_RUN`
- `MEDIA_PROGRESS_BAR_FILL`
- `MEDIA_PROGRESS_BAR_IDLE`
- `MEDIA_PROGRESS_BAR_END_IDLE`
- `MEDIA_PROGRESS_BAR_END_DONE`

Частые edit-сообщения могут выглядеть как спам, поэтому progress throttling важен.

## Pending updates после рестарта
`TELEGRAM_DROP_PENDING_UPDATES_ON_START=true` сбрасывает старую очередь update при старте, чтобы бот не начинал догонять старые сообщения после рестарта.
