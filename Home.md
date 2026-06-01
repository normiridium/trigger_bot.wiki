# Trigger Admin Bot Wiki

`trigger_bot` — Telegram-бот на Go с web-админкой триггеров, GPT-сценариями, модерацией, музыкальными загрузчиками, скачиванием медиа, quote-стикерами и голосовым переводом.

## Быстрый старт
- [Установка и запуск](Installation-and-Run)
- [Настройка BotFather](BotFather-Setup)
- [Переменные окружения](Environment-Variables)
- [Web Admin](Web-Admin)

## Триггеры и шаблоны
- [Триггеры и режимы](Triggers-and-Modes)
- [Типы действий](Action-Types)
- [Теги и функции шаблонов](Template-Tags-and-Functions)
- [Сквозная реакция](Pass-Through-Mode)
- [Импорт и экспорт](Import-and-Export)

## Медиа и музыка
- [Музыка и VK](Music-and-VK)
- [Media Download](Media-Download)
- [Ограничения и качество](Media-Limits-and-Quality)
- [Голосовой перевод](Voice-Translate)

## Операционка
- [Команды и модерация](Moderation-and-Commands)
- [Emoji и стикеры](Emoji-and-Sticker-Guide)
- [Безопасность и ops](Security-and-Ops)
- [Логи и диагностика](Logs-and-Debug)
- [FAQ](FAQ)

## Что важно помнить
- Секреты живут только в `.env`, cookies-файлах и systemd environment; не кладём их в git, README, wiki и чаты.
- Для VK Music поддерживаемый путь — `VK_COOKIES_FILE`; старый API-token путь не документируем для новых установок.
- Для OpenAI image/audio лучше использовать публичные Telegram file URL, а не локальный `127.0.0.1` file endpoint.
- `tg_ops_service` должен быть закрыт локально или reverse-proxy allowlist/token-авторизацией.
