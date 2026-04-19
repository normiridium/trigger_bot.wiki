# Установка и запуск

## Зависимости
```bash
sudo apt-get update -y && sudo apt-get install -y ffmpeg yt-dlp
```

Дополнительно для анимированных превью emoji/sticker в админке:
- `lottie_to_webp` (или `lottie_to_webp.sh`) в `PATH`

## Сборка
```bash
cd /home/faline/trigger_admin_bot
/usr/local/go/bin/go build -o trigger_admin_bot .
```

## Запуск вручную
```bash
cd /home/faline/trigger_admin_bot
set -a && source .env && set +a
./trigger_admin_bot
```

## Запуск через systemd
```bash
sudo systemctl restart trigger-admin-bot.service
sudo systemctl status trigger-admin-bot.service --no-pager
```

## Тесты
```bash
cd /home/faline/trigger_admin_bot
/usr/local/go/bin/go test ./...
```
