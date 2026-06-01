# Установка и запуск

## Зависимости
Рекомендуемый путь:

```bash
cd /home/appuser/trigger_admin_bot
./scripts/install_deps.sh
```

Базово нужны:
- `ffmpeg`, `ffprobe` — аудио/видео конвертация, извлечение дорожек, проверки контейнеров.
- `webp` (`img2webp`) — стикеры и превью.
- `yt-dlp` — YouTube, Instagram, Pinterest, SoundCloud, VK video, X и похожие источники.
- `nodejs` + `npm` — часть YouTube/VOT/voice-translate сценариев.
- `MongoDB` — основное хранилище триггеров, шаблонов, настроек, кешей.
- `curl`, `ca-certificates` — сетевые проверки и загрузки.

`install_deps.sh` по умолчанию ставит системные пакеты из `apt` и обновляет `yt-dlp` из официального GitHub release. Опциональные режимы:

```bash
INSTALL_MONGODB=1 ./scripts/install_deps.sh
INSTALL_NODESOURCE=1 NODE_MAJOR=22 ./scripts/install_deps.sh
INSTALL_VOT_CLI=1 ./scripts/install_deps.sh
```

- `INSTALL_MONGODB=1` добавляет официальный MongoDB apt repository и запускает `mongod`.
- `INSTALL_NODESOURCE=1` нужен, если distro Node.js слишком старый для VOT CLI.
- `INSTALL_VOT_CLI=1` ставит `vot-cli` глобально через npm; нужен Node.js 18+.

Для `.tgs` preview в админке нужен `lottie_to_webp` или `lottie_to_webp.sh` в `PATH`.

## Настройка `.env`

```bash
cd /home/appuser/trigger_admin_bot
cp .env.example .env
sudoedit .env
chmod 600 .env
```

Минимально:
- `TELEGRAM_BOT_TOKEN`
- `MONGO_URI`
- `OPENAI_API_KEY`, если нужны GPT-функции

## Сборка

```bash
cd /home/appuser/trigger_admin_bot
/usr/local/go/bin/go build -o trigger_admin_bot .
```

Для слабой VPS:

```bash
make build-safe
```

`build-safe` снижает параллелизм Go-сборки, чтобы не убить сервер по RAM/CPU.

## Ручной запуск

```bash
cd /home/appuser/trigger_admin_bot
set -a && source .env && set +a
./trigger_admin_bot
```

## systemd

В репозитории есть пример `bot.service.example`. Его копируют в реальный unit и правят пути/пользователя:

```bash
sudo cp bot.service.example /etc/systemd/system/trigger-admin-bot.service
sudoedit /etc/systemd/system/trigger-admin-bot.service
sudo systemctl daemon-reload
sudo systemctl enable --now trigger-admin-bot.service
systemctl status trigger-admin-bot.service --no-pager -n 50
```

На рабочем сервере имя сервиса обычно `trigger-admin-bot.service`.

## Проверки

```bash
cd /home/appuser/trigger_admin_bot
make preflight
/usr/local/go/bin/go test ./...
```

Если машина слабая:

```bash
make test-safe
```
