# AirGram

AirGram — статический веб-мессенджер на Supabase. Клиент состоит из HTML, CSS и JavaScript и не требует npm или сборки.

## О мессенджере

AirGram поддерживает личные и групповые чаты, текстовые сообщения, фотографии, стикеры, ответы, редактирование и удаление сообщений, поиск, упоминания через `@тег`, индикатор набора текста, онлайн-статус и уведомления. Сообщения можно сохранять в «Избранное».

Аутентификация, база данных, хранилище фотографий и realtime-обновления работают через Supabase.

## GitHub Pages

Репозиторий можно разместить как обычный статический сайт.

1. Открой `Settings → Pages` в настройках репозитория.
2. В `Build and deployment → Source` выбери `GitHub Actions`.
3. Workflow `Deploy AirGram to GitHub Pages` запускается при push в `main` и вручную через `Actions → Deploy AirGram to GitHub Pages → Run workflow`.
4. После deployment сайт будет доступен по адресу `https://<owner>.github.io/<repository>/` или на свой домен.

Все локальные пути относительно, поэтому поддерживается project site в подкаталоге `/<repository>/`.

## Локальный запуск

```bash
python3 -m http.server 8000
```

Открой `http://localhost:8000`. Для service worker нужен `localhost` или HTTPS, для Supabase — интернет.

## Supabase

Перед входом укажи `SUPABASE_URL` и `SUPABASE_KEY` в `config.js`. Используй только publishable или anon key; secret и service_role ключи в клиентский код добавлять нельзя.

Backend-схема в репозитории отсутствует: нужно выполнить SQL-миграции в Supabase и создать приватный Storage bucket `chat-media`. Клиент упоминает `schema.sql`, `schema2.sql` … `schema6.sql` и `storage.sql`, но эти файлы не поставляются с репозиторием.

В настройках Supabase Auth добавь адрес GitHub Pages в `Site URL` и `Redirect URLs`, иначе подтверждение почты может вернуться на локальный адрес.
