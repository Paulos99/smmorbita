# План: как устроен сайт сейчас

**Branch**: `000-current-state` | **Date**: 2026-11-29

Это карта текущего кода, не план переделки.

## Слои

1. **Страницы.** `index.html` (архив), `login.html` и копия `404.html`, `admin.html`. Стили: `styles.css`, `login.css`, `admin.css`, `news.css`, `assets/fonts.css`.
2. **Сессия.** `auth.js` подменяет `window.fetch` для двух адресов API, хранит токен, умеет его забыть.
3. **Архив.** `app.js` рисует урок, PDF и картинки. Тяжёлые библиотеки лежат в `assets/pdf.mjs` и `assets/pdf.worker.mjs` и в граф кода не входят.
4. **Кабинет.** `admin.js` плюс `docx.js`, `previews.js`, `htmlpack.js`.
5. **Оболочка телефона.** `sw.js`, `manifest.webmanifest`, `install.js`.
6. **Чужие системы, без кода в этом репозитории.** API платформы и игра на `smm-stand`.

## Поток «Играть»

`admin.js` → `POST /api/game-handoff` → проверка, что `url` равен `https://paulos99.github.io/smm-stand/game/` и токен похож на `часть.часть` → `location.assign` с `#pass=`.

Дальше работает репозиторий стенда. Этот репозиторий ответ игры не проверяет.

## Выкладка

Pages: `main` `/`. Менять источник Pages в этой задаче нельзя. Новые папки остаются в репозитории для агентов и после слияния будут доступны по своим путям. Корень `index.html` остаётся страницей школы.

`build.py` к выкладке не подключён.

## Проверка, которая здесь возможна

`node --check` для модулей `.js`. Тестового раннера нет. `build.py` не запускать.

## Граф

`graphify extract . --code-only`, затем `cluster-only --no-label`, если нет ключа модели. Исключения: `.graphifyignore`.
