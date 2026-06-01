# Настройка BotFather

## Создать бота
1. Откройте `@BotFather`.
2. Выполните `/newbot` или выберите существующего бота.
3. Сохраните токен в `.env`:

```env
TELEGRAM_BOT_TOKEN=...
```

Токен нельзя отправлять в чат, коммитить или вставлять в wiki.

## Privacy mode
Если бот должен реагировать на обычные сообщения в группах:
- `/setprivacy`
- выбрать бота
- `Disable`

Если privacy включён, бот увидит только команды, reply на себя и часть сервисных событий.

## Команды меню
Команды синхронизируются самим ботом, если включено:

```env
BOT_COMMANDS_SYNC_ON_START=true
BOT_COMMANDS_SYNC_INTERVAL_MIN=0
BOT_COMMANDS_LANGS=ru
```

Если нужно руками через BotFather, базовый набор:

```text
start - помощь и описание
help - помощь
clear_chat - очистка истории через tg_ops_service
set_mtproto - привязка MTProto для чата
anon - анонимное сообщение
translate_voice - перевод voice/audio/video из reply
emojiid - получить id кастомного emoji
stickerid - получить file id стикера
gifid - получить id GIF/animation
q - quote-стикер из reply
qd - удалить стикер из стикерпака
spsearch - поиск Spotify
summary - сводка чата
my_portrait - показать портрет GPT
delete_my_portrait - удалить портрет GPT
```

## Права в группе
Для полного набора функций боту нужны права:
- удалять сообщения;
- банить/мутить пользователей, если используются мод-команды;
- читать сообщения группы;
- отправлять медиа, документы, стикеры.

## Проверка
- `/start` в личке.
- `/help` в группе.
- Тестовый trigger в группе.
- Если включён `ALLOWED_CHAT_IDS`, проверьте, что chat id добавлен.
