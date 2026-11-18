# Технический аудит репозитория `svend4/info70`

**Ветка аудита:** `audit/code-review` (ответвлена от `claude/children-network-programs-germany-hr0jh9`, базовый коммит `8480dc2e70268ac367ba33d5377247bc58d04d81`)  
**Незатронутые ветки:** `main`, `claude/children-network-programs-germany-hr0jh9`, `docs/add-readme-ru`

---

## 1. Проверка синхронизации веток и лицензирования

- **`LICENSE` (AGPL-3.0):** в ветке `claude/children-network-programs-germany-hr0jh9` уже присутствует идентичный файл `LICENSE` (34 523 байта, Git blob SHA `0ad25db4bd1d86c452db3f9602ccdbe172438f52`), полностью совпадающий с `LICENSE` в ветке `main`. В `package.json` корня и всех трёх пакетов в `packages/*` также указано `"license": "AGPL-3.0-only"`.
- **`README.md`:** в ветке `claude/children-network-programs-germany-hr0jh9` уже содержится подробный русскоязычный технический `README.md` (45 444 байта, 350 строк, SHA `a69227e99acfa8041561be692ea2a806f78e88cf`) с описанием всех 232 приложений, общих пакетов, команд запуска и строкой `Полный прогон: **3393 тестов**`. При этом `tools/zahlen.mjs` и `packages/kinderschutz/test/testzahlen.test.mjs` напрямую парсят строку `Полный прогон: **N тестов**` из корневого `README.md`. Ветка `docs/add-readme-ru` содержит внешний обзорный `README.md` (96 строк) без этой строки, поэтому замена `README.md` сломала бы `npm test` / `npm run zahlen` и привела бы к потере технической документации. Файл `README.md` в `audit/code-review` сохранён без потери содержания.

---

## 2. Архитектура монорепозитория (`apps/`, `packages/`, `tools/`)

Корневой `package.json`:
- `"name": "info70"`, `"version": "0.1.0"`, `"private": true`, `"type": "module"`, `"engines": { "node": ">=20" }`.
- `"workspaces": ["apps/*", "packages/*"]`.
- **Zero-dependency архитектура:** в корневом `package.json` и в `packages/*/package.json` отсутствуют `dependencies` и `devDependencies`. Все модули работают на нативных ES-модулях браузера и стандартной библиотеке Node.js (`node:http`, `node:fs/promises`, `node:path`, `node:test`, `node:assert/strict`, `node:child_process`).

### Основные директории
1. **`apps/`** — **232 каталога приложений** (детские приложения по безопасности, правам ребёнка, медиаграмотности, раннему развитию, а также инструменты для родителей, педагогов/Kita и операторов сайтов).
2. **`packages/`** — 3 переиспользуемых внутренних пакета:
   - `packages/kinder-ui` (`@info70/kinder-ui`):
     - `package.json` экспортирует `./css/kinder.css` и `./js/komponenten.mjs`.
     - `js/`: `komponenten.mjs` (DOM-хелпер `el`, `vorlesen`, `lokaleStimme`, `mischen`), `daten-karte.mjs` (компонент локального удаления данных по собственным ключам), `hilfe-insel.mjs` (единый экран помощи с номерами `116 111` и `0800 111 0 550`), `anzeige.mjs`, `leichte-sprache.mjs`, `richtung.mjs`, `sprache.mjs`.
     - `test/`: 8 тестовых файлов, включая `a11y-audit.test.mjs`.
   - `packages/quiz-kern` (`@info70/quiz-kern`):
     - `package.json` экспортирует `.` (`./src/quiz.mjs`) и `./schema` (`./src/schema.mjs`).
     - `src/`: `quiz.mjs`, `schema.mjs` (`pruefeFragen` для типов `binaer` и `wahl`), `staffel.mjs`.
   - `packages/kinderschutz` (`@info70/kinderschutz`):
     - `package.json` экспортирует `.` (`./src/index.mjs`) и `./kriterien` (`./src/kriterien.mjs`).
     - `src/`: 13 модулей (включая `index.mjs`, `kriterien.mjs`, `seiten-pruefung.mjs`, `speicher-regel.mjs`, `externe-fakten.mjs`, `bewertung-stand.mjs`, `aenderungsumfang.mjs` и др.) и 26 тестовых файлов в `test/`.
3. **`tools/`** — 17 служебных скриптов:
   - `serve.mjs` — локальный статический HTTP-сервер (порт по умолчанию `8070`).
   - `sitzung-pruefung.mjs` — запуск тестов `apps/` и `packages/` с `SITZUNG=1`.
   - `zahlen.mjs` — сверка количества `test(` в `apps/` и `packages/` с корневым `README.md`.
   - `pfad-pruefung.mjs` — проверка границ изменённых путей в git-коммитах (`apps/<slug>/` и `docs/registrierung/<Kennung>.json`).
   - Прочие инструменты проверки и отчётности: `aenderungsumfang.mjs`, `app-seiten-pruefen.mjs`, `bauauftrag-index.mjs`, `bauauftrag-pruefen.mjs`, `bewertung-stand.mjs`, `browser-basislinie.mjs`, `browser-pruefung.mjs`, `browser-tor.mjs`, `gruppe-2-stand.mjs`, `leistungs-woerter.mjs`, `quelle-holen.sh`, `quiz-durchlauf.mjs`, `wortgleich-pruefen.mjs`.

---

## 3. Политика изоляции: внешние URL и сторонние зависимости

Изоляция от трекеров и внешних запросов реализована многослойно:

1. **CI-проверка зависимостей и URL (`.github/workflows/test.yml`):**
   - Проверка `node_modules`: шаг `Keine externen Laufzeit-Abhängigkeiten` завершается с ошибкой, если в `node_modules` появляется любой пакет помимо `@info70`.
   - Проверка внешних URL: `grep -rnoE "https?://[a-zA-Z0-9._/-]+" apps packages --include='*.mjs' --include='*.html' --include='*.css'` (исключая `/test/`, `werkzeug/`, `w3.org`, `schema.org`, `localhost`, `example.org`, `.example`).
2. **CSP в локальном сервере (`tools/serve.mjs`):**
   - Заголовок `content-security-policy: default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:` (скрипты и сетевые подключения разрешены только со своего origin; `data:` ограничен изображениями).
3. **Runtime-контроль (`packages/kinderschutz/src/index.mjs`):**
   - `installiereNetzwerkWaechter()` перехватывает `fetch`, `XMLHttpRequest.prototype.open` и конструктор `WebSocket`, блокируя и логируя обращения к чужим origin.
   - `pruefeSpeicherNutzung()` проверяет ключи `localStorage` на признаки персональных данных (`/name|mail|geburt|adresse|telefon|foto|standort|gps/i`).
4. **Контроль SpeechSynthesis (`packages/kinder-ui/js/komponenten.mjs`):**
   - `lokaleStimme()` и `vorlesen()` выбирают голос с `s.localService === true`, чтобы браузер (например, на Android) не обращался к облачному синтезу речи в обход перехвата `fetch`/`XHR`.
5. **Отказ от Service Worker и глобальной очистки `localStorage`:**
   - `packages/kinderschutz/test/kein-service-worker.test.mjs` запрещает `sw.js` и вызовы `serviceWorker.register(`.
   - `packages/kinderschutz/test/datenschutz-zusage.test.mjs` и `packages/kinder-ui/js/daten-karte.mjs` запрещают `localStorage.clear()` в сохраняющих приложениях, требуя удаления только собственных ключей.

### Выявленные технические замечания по изоляции и безопасности

1. **Противоречия в `packages/kinderschutz/src/kriterien.mjs`:**
   - Критерий `offline-faehig` (строка 90) по-прежнему советует: `Prüfe: Service Worker (Cache-first für eigene Ressourcen)`, хотя `kein-service-worker.test.mjs` (решение Max 9б) строго запрещает Service Worker во всех приложениях.
   - Критерий `lokale-daten-loeschbar` (строка 55) содержит формулировку `der localStorage vollständig leert`, что противоречит `datenschutz-zusage.test.mjs` и `daten-karte.mjs` (разрешено удалять только собственные ключи, чтобы не сносить настройки контраста/шрифта BFSG и данные других приложений).
2. **Нюансы `packages/kinderschutz/src/index.mjs`:**
   - Прокси `WebSocket` блокирует любые вызовы `new WebSocket(...)` безусловно — без проверки `istEigenerOrigin(...)`, в отличие от `fetch` и `XMLHttpRequest`.
   - `istEigenerOrigin(url, eigenerOrigin)` при пустом `eigenerOrigin` (например, в среде без `location.origin` или при `file://`) бросает `TypeError` в `new URL(url, '')` и возвращает `false` даже для относительных путей.
   - `navigator.sendBeacon` и `EventSource` не перехватываются на уровне JS-обёртки (защита от них обеспечивается заголовком CSP `default-src 'self'`).
3. **Охват CI-проверки URL (`.github/workflows/test.yml`):**
   - `grep` проверяет только `*.mjs`, `*.html` и `*.css` в `apps` и `packages`, не охватывая `.js`, `.json`, `.svg`, `.webmanifest` и корневые `index.html` / `geschichte.html` (при этом `impressum.html` отдельно проверяется тестом `datenschutz-zusage.test.mjs`).
4. **Область видимости `tools/serve.mjs`:**
   - Сервер раздаёт файлы от корня репозитория (`ROOT`), включая `docs/`, `tools/`, `package.json` и служебные файлы. Это допустимо для локальной разработки, но перед публикацией на статический хостинг следует выгружать только клиентские артефакты (`index.html`, `geschichte.html`, `impressum.html`, `apps/`, `packages/kinder-ui/`).

---

## 4. Тестирование, CI и служебные скрипты (`npm test`, `test:sitzung`, `zahlen`)

1. **`npm test` (`node --test`) и `.github/workflows/test.yml`:**
   - CI запускает `npm test` на `ubuntu-latest` под `node-version: '22'`, тогда как `package.json` декларирует `"engines": { "node": ">=20" }`. Проверка на Node 20 в CI сейчас не выполняется.
   - `packages/kinderschutz/test/aenderungsumfang.test.mjs` (строка 91) использует `new URL('../../../', import.meta.url).pathname` вместо `fileURLToPath(...)` для `cwd` в `execFileSync('git', ...)`, что приводит к ошибке на Windows (путь начинается с `/C:/...`), тогда как остальные тесты и `tools/serve.mjs` корректно применяют `fileURLToPath`.
   - `packages/kinder-ui/test/a11y-audit.test.mjs` автоматически проверяет все `apps/*/index.html` на `<html lang>`, `<title>`, `viewport`, `Content-Security-Policy`, `<main>`, `<noscript>`, `aria-live` на `#app`, а также `eltern.html`.
   - `packages/kinderschutz/test/testzahlen.test.mjs` контролирует согласованность счётчиков тестов в `README.md`, `apps/*/README.md`, `apps/*/GDD.md` и `docs/*.md`.
2. **`npm run test:sitzung` (`tools/sitzung-pruefung.mjs`):**
   - Собирает `*.test.mjs` в `apps/` и `packages/` и запускает `node --test` с переменной `SITZUNG=1`, отключающей проверки общих счётчиков (в `testzahlen.test.mjs` и `datenschutz-zusage.test.mjs`). Остальные тесты (удаление данных, запрет `localStorage.clear()`, валидность ссылок `eltern.html`, a11y-аудит) продолжают выполняться.
3. **`npm run zahlen` (`tools/zahlen.mjs`):**
   - Подсчитывает вызовы `/^test\(/gm` в `apps/` и `packages/`.
   - **Найденная несогласованность:** при чтении используется шаблон `/Полный прогон: \*\*(\d+) тест/`, а при `--schreiben` замена ищет более узкий шаблон `/Полный прогон: \*\*\d+ тестов\*\*/`; кроме того, отсутствует явная проверка на `Number.isNaN(genannt)`, если строка в `README.md` не найдена.
4. **`packages/kinder-ui/js/daten-karte.mjs`:**
   - Используется модульный флаг `let geradeGeloescht = false;` для сохранения сообщения о подтверждении удаления после синхронной перерисовки через `nachLoeschen()`. При наличии двух независимых экземпляров `datenKarte` на одной странице состояние флага не изолировано.

---

## 5. Внесённые безопасные исправления в ветке `audit/code-review`

1. **`tools/serve.mjs`:**
   - Добавлена обработка некорректного percent-encoding в URL (`URIError` при `decodeURIComponent`) с возвратом `400 Bad Request` вместо `404`.
   - Поиск MIME-типа переведён на `extname(file).toLowerCase()`.
   - Добавлен заголовок `'x-content-type-options': 'nosniff'`.
   - Для `HEAD`-запросов в `res.end(...)` передаётся `undefined` вместо тела файла.
2. **`.gitignore`:**
   - Расширен базовый список игнорирования: добавлены `Thumbs.db`, `.env`, `.env.*`, `!.env.example`, `coverage/`, `*.tmp`.

---

## 6. Рекомендации по дальнейшим улучшениям

1. Актуализировать тексты подсказок в `packages/kinderschutz/src/kriterien.mjs` (`offline-faehig` и `lokale-daten-loeschbar`), чтобы они не противоречили `kein-service-worker.test.mjs` и `datenschutz-zusage.test.mjs`.
2. Заменить `.pathname` на `fileURLToPath(new URL('../../../', import.meta.url))` в `packages/kinderschutz/test/aenderungsumfang.test.mjs` для кроссплатформенного прохождения тестов на Windows.
3. Добавить матрицу Node `['20', '22']` в `.github/workflows/test.yml` (в соответствии с `"engines": { "node": ">=20" }`) и при необходимости расширить `grep`-проверку внешних URL на `.js`, `.svg` и `.webmanifest` (с проверкой на отсутствие ложных срабатываний).
4. Привести регулярные выражения чтения и записи в `tools/zahlen.mjs` к единому шаблону и добавить проверку `Number.isNaN(genannt)`.
