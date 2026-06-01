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
