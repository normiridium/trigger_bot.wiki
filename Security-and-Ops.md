# Безопасность и ops

## Секреты
Никогда не коммитить:
- `.env`
- `cookies.txt`
- Telegram bot token
- OpenAI key
- VK cookies
- Mongo URI с паролем
- `ADMIN_TOKEN`
- `CLEAR_CHAT_OPS_TOKEN`

В git должны быть только `.env.example` и документация без реальных значений.

## VK cookies
`VK_COOKIES_FILE` — полноценный доступ к аккаунту VK. Хранить с `chmod 600`, не отправлять в чат и не вставлять в issue/wiki.

## Web admin
- Не открывать `ADMIN_BIND=:8090` наружу без reverse-proxy.
- Использовать `ADMIN_TOKEN`.
- Лучше bind на `127.0.0.1` и доступ через nginx/tunnel/allowlist.

## tg_ops_service
`tg_ops_service` умеет чувствительные операции через MTProto. Минимум:
- слушать `127.0.0.1`;
- требовать `X-TG-Ops-Token`;
- закрывать порт firewall/reverse-proxy;
- ротировать `CLEAR_CHAT_OPS_TOKEN` после инцидентов.

## SSH и сервер
- Смотрите `Accepted publickey`, `Accepted password`, `Failed password` в auth logs.
- Fail2ban должен быть включён для sshd.
- Если парольный SSH нужен для VS Code, пароли должны быть свежими и сильными.

## После инцидента
1. Остановить/ограничить публичные панели.
2. Ротировать Telegram bot token.
3. Ротировать `ADMIN_TOKEN`, `CLEAR_CHAT_OPS_TOKEN`, cookies, OpenAI/VK/Yandex/Spotify ключи при необходимости.
4. Проверить `authorized_keys` пользователей.
5. Проверить systemd units, crontab, открытые порты.
6. Собрать образ/логи до агрессивной чистки.
7. Коммитить только обезличенные изменения.
