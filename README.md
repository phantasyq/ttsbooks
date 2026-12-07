# BookForge — публикация напрямую из ветки GitHub Pages

Это готовая статическая сборка BookForge. Она специально упакована без `.github/workflows`: для первого запуска не нужны скрытые файлы, GitHub Actions, Node.js, Python, Rust или локальный сервер.

## Установка на GitHub Pages — один раз

1. Распакуйте архив на компьютере.
2. В корне репозитория GitHub нажмите **Add file → Upload files**.
3. Перетащите всё содержимое распакованной папки (файл `index.html`, папку `assets` и остальные файлы) в корень репозитория. Не загружайте ZIP как один файл.
4. Сделайте **Commit changes** в ветку `main`.
5. Откройте **Settings → Pages**.
6. В **Build and deployment → Source** выберите **Deploy from a branch**.
7. В **Branch** выберите `main`, в папке — `/(root)`, нажмите **Save**.
8. Откройте `https://USERNAME.github.io/REPOSITORY/`.

После первичной настройки каждый следующий Commit в выбранную ветку обновляет опубликованный сайт автоматически. См. официальную документацию GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Что внутри

- `index.html` — стартовая страница с import map.
- `assets/` — готовые JavaScript ES modules и CSS интерфейса.
- `LICENSE`, `THIRD_PARTY_NOTICES.md` — лицензии и уведомления.
- `UPSTREAM_EDGE_TTS.txt` — пояснение по upstream TTS.
- `BookForge-source-code.zip` — исходные TypeScript/React-файлы для будущей разработки (не нужен для запуска сайта).

## Внешние зависимости

Для компактной публикации без npm-сборки React, React DOM, Tiptap и lucide-react загружаются из esm.sh; браузерный адаптер Edge TTS загружается с jsDelivr только при открытии раздела озвучки. React DOM root и /client явно закреплены в import map. Поэтому для первого запуска нужен интернет и доступность этих CDN. Если CDN недоступен, стартовая страница покажет сообщение об ошибке.

## Важное ограничение по rany2/edge-tts

`rany2/edge-tts` — Python-библиотека. GitHub Pages публикует статические файлы и не исполняет Python. Поэтому этот пакет **не запускается внутри браузера и не может обновляться через pip на GitHub Pages**.

Для синтеза в браузере используется отдельный JavaScript-порт `@andresaya/edge-tts`, который загружается с npm CDN по адресу `@latest`. Он может получать новые версии без пересборки сайта. Согласно документации проекта, прямое соединение с Microsoft TTS работает в Microsoft Edge; Chrome, Firefox и Safari получают 403 и для синтеза требуют relay. См. https://github.com/andresayac/edge-tts

Это не означает, что JavaScript-порт автоматически синхронизируется с Python-проектом rany2. Новые релизы оригинального проекта можно отслеживать здесь: https://github.com/rany2/edge-tts/releases. Для автоматической проверки/адаптации именно Python-библиотеки нужен сервер или отдельный GitHub Actions workflow. Текущая конфигурация намеренно не использует Actions, чтобы развёртывание не зависело от скрытой папки `.github`.

## Данные и конфиденциальность

Книги хранятся в IndexedDB локально в профиле браузера; они не отправляются в репозиторий. При синтезе текст отправляется в сервис Microsoft Edge TTS. Экспортируйте изменённые книги в FB2 для резервной копии. Публичный GitHub Pages сайт доступен всем, кто знает адрес.

## Исправление белого экрана (v0.1.1)

В предыдущей сборке отсутствовала запись `react-dom` в import map, хотя `@tiptap/react` использует этот bare import. Из-за этого модульная загрузка могла завершаться до рендера. В этой версии добавлены `react-dom`, `react-dom/` и `react-dom/client`; импорт Edge TTS переведён на ленивую загрузку, чтобы сбой TTS CDN не блокировал редактор; стартовая страница показывает диагностику, а успешная загрузка отмечается после первого commit React.
