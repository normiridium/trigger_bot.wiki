# Типы действий

`action_type` определяет, что бот делает после срабатывания триггера.

## Текст и файлы
- `send` — отправить текст из `response_text`.
- `send_file` — отправить файл/документ.
- `send_gif` — отправить GIF/animation.
- `send_sticker` — отправить стикер.
- `delete` — удалить сообщение.
- `delete_user_portrait` — удалить сохранённый GPT-портрет пользователя.

## GPT и поиск
- `gpt_prompt` — собрать prompt из шаблона и отправить в OpenAI.
- `gpt_image` — сгенерировать изображение.
- `search_image` — найти картинку через SerpAPI и отправить результат.

## Музыка
- `spotify_music_audio` — Spotify search/track flow.
- `yandex_music_audio` — Яндекс.Музыка по ссылке.
- `vk_music_audio` — VK Music через cookies/web.
- `music_audio` — универсальный выбор Spotify / Yandex Music / VK / SoundCloud.

## Медиа
- `media_link_audio` — общий media downloader через `yt-dlp`.
- `media_tiktok_download` — TikTok.
- `media_coub_download` — Coub.
- `media_x_download` — X/Twitter.

## Системные предупреждения
- `user_limit_low_warning` — сообщение при исчерпании лимита пользователя.
- `openai_insufficient_quota_warning` — сообщение при проблемах OpenAI quota.

## Что писать в `response_text`
- Для `send` — обычный текст/HTML/template.
- Для `gpt_prompt` — prompt template.
- Для `gpt_image` — image prompt.
- Для `search_image` — поисковый запрос.
- Для `spotify_music_audio`, `music_audio`, `vk_music_audio`, `media_link_audio` — запрос или ссылка, часто через `{{ .message }}`.
- Для `send_sticker` — `file_id` или `file_id:set_name`.

## `delete_source_message`
Если включён, исходное сообщение удаляется только после успешного результата. При ошибке скачивания/отправки исходник остаётся в чате.
