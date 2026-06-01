# Теги и функции шаблонов

`response_text` и GPT prompt используют Go `html/template` с кэшем. Для новых шаблонов используйте синтаксис с точкой: `{{ .message }}`.

## Базовый синтаксис
```gotemplate
Привет, {{ .user_first_name | default "друг" }}!
{{ if .reply_text }}Ответ на: {{ .reply_text }}{{ end }}
{{ template "shared_footer" }}
```

Старый формат `{{message}}` поддерживается, но новые шаблоны лучше писать как `{{ .message }}`.

## Частые переменные
- `message`, `user_text`
- `capturing_text`, `capturing_choice`, `capturing_option`
- `user_id`, `user_first_name`, `user_username`, `user_display_name`, `user_label`, `user_link`
- `sender_tag`
- `chat_id`, `chat_title`
- `reply_text`, `reply_user_id`, `reply_first_name`, `reply_username`, `reply_display_name`, `reply_label`, `reply_user_link`, `reply_sender_tag`

## Функции строк
- `default`
- `trim`
- `lower`
- `upper`
- `title`
- `replace`
- `truncate`

Примеры:

```gotemplate
{{ .message | trim | lower }}
{{ .message | replace "ё" "е" }}
{{ .message | truncate 80 }}
{{ .user_first_name | default "друг" }}
```

## Списки
- `split`
- `join`
- `first`
- `last`
- `pick`

```gotemplate
{{ .capturing_choice | split "ᛁ" | first }}
{{ .capturing_choice | split "ᛁ" | pick 1 }}
{{ .message | split " " | join "-" }}
```

## Логика
- `contains`
- `istrue`
- `gender`

```gotemplate
{{ if (.message | contains "кот") }}мяу{{ end }}
{{ .sender_tag | istrue "тег есть" "тега нет" }}
{{ .sender_tag | gender "сказал" "сказала" "сказало" "сказали" "сказал(а)" }}
```

## Время
- `now`
- `date`

```gotemplate
{{ now | date "2006-01-02 15:04" }}
{{ "2026-04-19T23:00:00Z" | date "02.01.2006" }}
```

## HTML
Рендер идёт через `html/template`, поэтому небезопасные куски экранируются. Для Telegram HTML используйте поддерживаемые теги: `<b>`, `<i>`, `<u>`, `<s>`, `<a href="...">`, `<tg-emoji ...>`.

Если после рендера результат пустой, бот не отправит пустоту и залогирует/сообщит ошибку.
