# Типы действий

## Текст/системные
- `send` — отправка текста
- `send_sticker` — отправка стикера (`file_id:set_id` или только `file_id`)
- `delete` — удалить исходное сообщение

## GPT
- `gpt_prompt` — ответ от модели (поддерживается вход с картинкой)
- `gpt_image` — генерация картинки
- `search_image` — поиск картинки

## Музыка/медиа
- `spotify_music_audio`
- `media_link_audio` (YouTube/Instagram/SoundCloud)
- `media_tiktok_download`
- `media_x_download`

## Пример для send_sticker
В `response_text`:
```text
CAACAgIAAxkBAAM...:Nokotanfx
```
