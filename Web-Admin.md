# Web Admin

Web-админка доступна на `/trigger_bot` и слушает `ADMIN_BIND`.

## Включение
```env
ADMIN_ENABLED=true
ADMIN_BIND=127.0.0.1:8090
ADMIN_TOKEN=long-random-token
```

Если `ADMIN_BIND=:8090`, сервис слушает все интерфейсы. Для публичного доступа ставьте reverse-proxy, TLS, allowlist и токен.

## Возможности
- CRUD триггеров.
- CRUD шаблонов.
- Reorder/priority.
- Импорт/экспорт JSON.
- Настройки env-like параметров через UI.
- Restart сервиса.
- Helpers для custom emoji/sticker/GIF.
- Preview статики и `.tgs`, если настроен `lottie_to_webp`.

## Безопасность
- `ADMIN_TOKEN` — секрет, не коммитить.
- Не открывать админку на весь интернет без reverse-proxy ограничений.
- После инцидентов меняйте `ADMIN_TOKEN`, Telegram bot token и cookies.
- Сервисный restart из админки требует аккуратного sudoers/systemd setup.

## Пути шаблонов и статики
- `WEB_TEMPLATE_DIR`
- `WEB_STATIC_DIR`

Эти пути важны для админки и share-файлов voice translate.
