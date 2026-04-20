# Теги и функции шаблонов

В `response_text` используется Go `html/template` с кэшем компилированных шаблонов.

## Базовый синтаксис
- Рекомендуемо: `{{ .message }}`
- Совместимо со старым форматом: `{{message}}`
- Вложенный шаблон по ключу из БД: `{{template "my_key"}}`
- Условие:
```gotemplate
{{ if .reply_text }}Ответ на: {{ .reply_text }}{{ end }}
```

## Доступные теги (переменные)
- `message`, `user_text`
- `capturing_text`, `capturing_choice`, `capturing_option`
- `user_id`, `user_first_name`, `user_username`, `user_display_name`, `user_label`, `user_link`
- `sender_tag`
- `chat_id`, `chat_title`
- `reply_text`, `reply_user_id`, `reply_first_name`, `reply_username`, `reply_display_name`, `reply_label`, `reply_user_link`, `reply_sender_tag`

Пример:
```gotemplate
Привет, {{ .user_first_name }}!
```

## Функции

### Строки
- `default`
```gotemplate
{{ .user_first_name | default "друг" }}
```
- `trim`, `lower`, `upper`, `title`
```gotemplate
{{ .message | trim | lower }}
{{ .message | trim | title }}
```
- `replace`
```gotemplate
{{ .message | replace "ё" "е" }}
```
- `truncate`
```gotemplate
{{ .message | truncate 80 }}
```

### Списки и пайпы
- `split`, `join`, `first`, `last`, `pick`
```gotemplate
{{ .capturing_choice | split "ᛁ" | first }}
{{ .capturing_choice | split "ᛁ" | pick 1 }}
{{ .message | split " " | join "-" }}
```

### Логика
- `contains`
```gotemplate
{{ if (.message | contains "кот") }}мяу{{ end }}
```
- `istrue`
```gotemplate
{{ .sender_tag | istrue "✅ тег есть" "❌ тега нет" }}
```
- `gender`
```gotemplate
{{ .sender_tag | gender "забанил" "забанила" "забанило" "забанили" "забанил(а)" }}
```

### Дата и время
- `now`, `date`
```gotemplate
{{ now | date "2006-01-02 15:04" }}
{{ "2026-04-19T23:00:00Z" | date "02.01.2006" }}
```

## Важно про HTML
- Рендер идёт через `html/template`, поэтому HTML экранируется по умолчанию.
- Для Telegram HTML-поддержки пиши валидные теги (`<b>`, `<i>`, `<a href="...">` и т.п.).
- Если триггер возвращает пустой результат после рендера, бот отправит предупреждение о пустом сообщении.

## Рекомендации
- Для новых триггеров используй форму с точкой: `{{ .message }}`.
- Старайся держать шаблоны короткими и читаемыми.
- Для переиспользования выноси куски в шаблоны БД и подключай через `{{template "key"}}`.
