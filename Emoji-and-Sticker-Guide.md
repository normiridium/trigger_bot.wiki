# Emoji, GIF и стикеры

## Custom emoji
Команды:
- `/emojiid`
- `/emoji_id`

Как получить:
1. Отправьте custom emoji боту.
2. Отправьте `/emojiid`.
3. Бот вернёт HTML:

```html
<tg-emoji emoji-id="1234567890">🙂</tg-emoji>
```

Этот фрагмент можно вставлять в `send`, caption, progress bar и некоторые HTML-сообщения.

## Стикеры
Команды:
- `/stickerid`
- `/sticker_id`

Для `send_sticker` в `response_text` нужен:

```text
file_id
```

или рекомендуемый вариант:

```text
file_id:set_name
```

`<tg-emoji>` не является стикером и в `send_sticker` не сработает.

## GIF / animation
Команды:
- `/gifid`
- `/gif_id`

Используйте для получения ID animation/GIF и подписи.

## Quote stickers
- `/q` — сделать quote-стикер из reply.
- `/q 3` — взять несколько сообщений.
- `/qs` — alias.
- `/qd` — удалить стикер из стикерпака бота.

Ключи:
- `QS_HISTORY_MAX_MESSAGES`
- `QS_SESSION_TTL_SEC`
- `QUOTE_API_URI`

## `.tgs` preview в админке
Для превью анимированных стикеров нужен `lottie_to_webp` или `lottie_to_webp.sh` в `PATH`.
