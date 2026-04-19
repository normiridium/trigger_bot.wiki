# Переменные окружения (.env)

## Обязательные
```env
TELEGRAM_BOT_TOKEN=
MONGO_URI=
SPOTIPY_CLIENT_ID=
SPOTIPY_CLIENT_SECRET=
```

## Где брать ключи
- `OPENAI_API_KEY`
  - где получить: OpenAI Platform -> API Keys
  - ссылка: `https://platform.openai.com/api-keys`
- `SERPAPI_KEY`
  - где получить: SerpApi Dashboard -> API Key
  - ссылка: `https://serpapi.com/dashboard`
- `SPOTIPY_CLIENT_SECRET`
  - где получить: Spotify for Developers -> твой app -> Settings -> `Client secret`
  - ссылка: `https://developer.spotify.com/dashboard`
- `OWNER_ID`
  - это Telegram user id владельца бота (твой числовой ID)
  - как получить: напиши боту `@userinfobot` или `@getmyid_bot`, скопируй `id` в `.env`

## Доступы/чаты
```env
OWNER_ID=
AUTH_CHATS=
ALLOWED_CHAT_IDS=
```

## Spotify аудио
```env
SPOTIFY_AUDIO_INTERACTIVE=true
SPOTIFY_AUDIO_WORKERS=1
SPOTIFY_AUDIO_QUEUE=8
AUDIO_FORMAT=mp3
AUDIO_QUALITY=320K
```

## Media download
```env
MEDIA_DOWNLOAD_INTERACTIVE=true
MEDIA_DOWNLOAD_WORKERS=1
MEDIA_DOWNLOAD_QUEUE=8
MEDIA_DOWNLOAD_MAX_MB=100
MEDIA_DOWNLOAD_MAX_HEIGHT=720
MEDIA_VIDEO_TRANSCODE_TIMEOUT_SEC=300
TELEGRAM_UPLOAD_MAX_MB=50
YTDLP_BIN=
YTDLP_EXTRACTOR_ARGS=youtube:player_client=android,web
FIXIE_SOCKS_HOST=
```

## Логи/диагностика
```env
CHAT_ERROR_LOG=true
DEBUG_TRIGGER_LOG=false
DEBUG_GPT_LOG=false
```

## Админка
```env
ADMIN_ENABLED=true
ADMIN_BIND=127.0.0.1:18080
ADMIN_TOKEN=
```
