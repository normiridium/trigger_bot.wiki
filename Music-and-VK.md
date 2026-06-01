# Музыка и VK

## Универсальный сценарий `music_audio`
Показывает выбор сервиса: Spotify, Yandex Music, VK или SoundCloud. Работает с текстовым запросом и прямыми ссылками.

## Spotify
Ключи:
- `SPOTIPY_CLIENT_ID`
- `SPOTIPY_CLIENT_SECRET`
- `SPOTIFY_AUDIO_INTERACTIVE`
- `SPOTIFY_AUDIO_WORKERS`
- `SPOTIFY_AUDIO_QUEUE`
- `SPOTIFY_AUDIO_EMBED_TAGS`
- `SPOTIFY_AUDIO_FORCE_MP3`
- `SPOTIFY_AUDIO_FFMPEG_BIN`
- `SPOTIFY_AUDIO_EMBED_TEXT_LYRICS`
- `SPOTIFY_AUDIO_LYRICS_LANG`
- `SPOTIFY_AUDIO_LYRICS_API`

Поддерживает поиск и прямые `open.spotify.com/track/...` / `spotify:track:...`.

## Яндекс.Музыка
Ключи:
- `YA_MUSIC_TOKEN`
- `YANDEX_MUSIC_QUALITY`
- `YANDEX_MUSIC_TIMEOUT_SEC`
- `YANDEX_MUSIC_TRIES`
- `YANDEX_MUSIC_RETRY_DELAY_SEC`
- `YANDEX_MUSIC_FORCE_MP3`
- `YANDEX_MUSIC_EMBED_LYRICS`
- `YANDEX_MUSIC_LYRICS_LANG`
- `YANDEX_MUSIC_FFMPEG_BIN`
- `YANDEX_MUSIC_WORKERS`
- `YANDEX_MUSIC_QUEUE`

Принимает ссылки `music.yandex.ru/.../track/...`.

## VK Music
Поддерживаемая схема — web cookies, не API token.

Ключи:
- `VK_COOKIES_FILE`
- `VK_USER_AGENT`
- `VK_PROXY_URL`
- `VK_WEB_USER_ID`
- `VK_AUDIO_INTERACTIVE`
- `VK_AUDIO_MAX_MB`
- `VK_AUDIO_FFMPEG_BIN`
- `VK_AUDIO_FFMPEG_TIMEOUT_SEC`
- `VK_AUDIO_RETRY_COUNT`
- `VK_AUDIO_RETRY_DELAY_MS`
- `VK_AUDIO_WORKERS`
- `VK_AUDIO_QUEUE`

### Как настроить cookies
1. Экспортируйте cookies авторизованного VK-профиля в Netscape format.
2. Положите файл вне git, например `cookies.txt`.
3. В `.env`:

```env
VK_COOKIES_FILE=/home/appuser/trigger_admin_bot/cookies.txt
```

4. Права:

```bash
chmod 600 /home/appuser/trigger_admin_bot/cookies.txt
```

`VK_USER_AGENT` опционален: Netscape cookies не хранит UA, бот ставит браузерный UA по умолчанию. Заполняйте только если VK начинает капризничать.

### Проверка без вывода cookies
```bash
cd /home/appuser/trigger_admin_bot
test -s "$(awk -F= '/^VK_COOKIES_FILE=/{print $2}' .env)" && echo ok
```

## SoundCloud
SoundCloud ищется через `yt-dlp scsearch`, затем скачивается обычным аудио pipeline. Отдельных API-ключей обычно не требует.
