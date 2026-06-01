# Триггеры и режимы

Триггер состоит из условия (`match_type`, `match_text`, режимы) и действия (`action_type`, `response_text`).

## `match_type`
- `full` — точное совпадение текста.
- `partial` — фрагмент встречается внутри сообщения.
- `regex` — регулярное выражение.
- `starts` — сообщение начинается с текста.
- `ends` — сообщение заканчивается текстом.
- `idle` — срабатывает после тишины в чате; `match_text` обычно задаёт секунды.
- `new_member` — срабатывает на вход нового участника.

## `trigger_mode`
- `all` — обычная работа в любых сообщениях.
- `only_replies` — только в reply на любое сообщение.
- `only_replies_to_any_bot` — только в reply на сообщение любого бота.
- `only_replies_to_combot` — только в reply на сообщение этого бота.
- `only_replies_to_combot_no_media` — как выше, но отсекает медиа.
- `never_on_replies` — игнорировать reply-сообщения.
- `command_reply` — командный режим, завязан на slash-команды.

## `admin_mode`
- `anybody` — любой участник.
- `admins` — только админы.
- `not_admins` — только не-админы.

## Вероятность и приоритеты
- `chance` — шанс срабатывания в процентах.
- `priority` — порядок проверки в админке/reorder.
- Если несколько триггеров подходят, основной проход выбирает лучший по порядку/приоритету.
- `pass_through=true` добавляет второй проход, где могут выполниться дополнительные реакции.

## Практические рецепты
- Обычная реакция на слово: `partial` + `all`.
- Ответ на обращение к боту в reply: `partial` + `only_replies_to_combot`.
- Текстовый GPT-диалог без медиа: `only_replies_to_combot_no_media`.
- Команда: `starts`/`full` + `command_reply`.
- Реакция-стикер поверх ответа: отдельный trigger с `send_sticker` и `pass_through=true`.

## Voice matching
Если включён `VOICE_TRANSCRIPTION_ENABLED`, voice-сообщение может быть расшифровано и участвовать в trigger matching как текст. Это отдельная фича от `/translate_voice`.
