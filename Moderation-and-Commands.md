# Команды и модерация

## Пользовательские команды
- `/start` — краткое описание.
- `/help` — справка.
- `/anon <текст>` — анонимное сообщение со стабильным псевдонимом.
- `/translate_voice` — voice/audio/video перевод из reply.
- `/emojiid` или `/emoji_id` — ID custom emoji.
- `/stickerid` или `/sticker_id` — file id стикера.
- `/gifid` или `/gif_id` — ID GIF/animation.
- `/q [N]` или `/qs` — quote-стикер из reply.
- `/qd` — удалить стикер из стикерпака бота.
- `/spsearch <запрос>` или `/spfind` — Spotify search.
- `/summary` или `/sum` — сводка чата.
- `/my_portrait` или `/portrait` — показать GPT-портрет.
- `/delete_my_portrait` или `/clear_my_portrait` — удалить GPT-портрет.

## tg-ops команды
- `/clear_chat` — очистка истории через `tg_ops_service`, только для админов группы.
- `/set_mtproto` — привязка MTProto для чата через личку с ботом.

## Модерация
- `/ban <@user|id|reply> [30m|2h|1d|1w] [причина]`
- `/unban <@user|id|reply> [причина]`
- `/mute <@user|id|reply> [30m|2h|1d|1w] [причина]`
- `/unmute <@user|id|reply> [причина]`
- `/kick <@user|id|reply> [причина]`
- `/readonly [30m|2h|1d|1w]`
- `/reload_admins`

Алиасы с `!` тоже поддерживаются: `!ban`, `!mute`, `!readonly` и т.д.

Тихие варианты:
- `/sban`, `!sban`
- `/sunban`, `!sunban`
- `/smute`, `!smute`
- `/skick`, `!skick`

## Разница
- `kick` — удалить пользователя, он может вернуться.
- `ban` — запретить вход/участие.
- `mute` — оставить в чате, но запретить писать.
- `readonly` — закрыть чат для обычных участников.

## Кеш админов
- `ADMIN_CACHE_TTL_SEC` — TTL кеша администраторов.
- `/reload_admins` — ручной сброс/обновление после изменения админов.
