# Информационные и детские цифровые проекты (`info70`)

## Назначение проекта

Репозиторий `info70` объединяет справочные материалы по детской интернет-безопасности и монорепозиторий детских веб-приложений для немецкого рынка:

- В основной ветке `main` находятся исходные учебно-методические и справочные файлы (описание немецкой инициативы «Ein Netz für Kinder» в `info.txt`, PDF и документы Word).
- В неслитой ветке `claude/children-network-programs-germany-hr0jh9` разработан масштабный монорепозиторий **info70 — Kindermedien-Monorepo** (версия `0.1.0`), включающий детские цифровые приложения и инструменты для родителей, педагогов и операторов без рекламы, трекеров, аккаунтов и внешних сетевых запросов (в соответствии с требованиями BzKJ «Kindgerechte digitale Angebote», fragFINN, DSGVO Art. 8, JuSchG/JMStV и BFSG).
- В неслитых ветках PR [#4](https://github.com/svend4/info70/pull/4) (`codex/-ein-netz-fur-kinder-nv0cw8`) и черновике PR [#1](https://github.com/svend4/info70/pull/1) (`codex/-ein-netz-fur-kinder`) представлены отдельные прототипы набора из 4 приложений цифровой безопасности детей.

---

## Архитектура и основные компоненты

### 1. Ветка `main`
Содержит статическую подборку материалов (`1.doc`, `PRALESKA.pdf`, `материалы умк  1 курс.docx`, `info.txt`), краткий `README.md` и файл лицензии `LICENSE`. Исполняемого кода в `main` нет.

### 2. Ветка `claude/children-network-programs-germany-hr0jh9` (Kindermedien-Monorepo)
Монорепозиторий без сторонних runtime-зависимостей (Node.js `>=20`, ESM `"type": "module"`, локальное хранение состояния в `localStorage` только по собственным ключам каждого приложения):

- **Приложения (`apps/` — 232 каталога по состоянию на 29.10.2026 согласно `README.md` ветки):**
  - *Sicher im Netz* (дети 6–15 лет): медиаграмотность (`nachrichten-detektive`, `-junior`, `-profi`), защита от фишинга и фейк-магазинов (`koeder-quiz`, `fake-shop-fahnder`, `seiten-scanner`), приватность (`daten-schatz`, `daten-schatz-mini`, `spuren-lupe`, `daten-radiergummi`), алгоритмы и тёмные паттерны (`feed-forscher`, `blasen-duell`, `dark-pattern-labyrinth`), кибербуллинг (`stark-im-chat`, `kettenbrief-stopper`), экранное время (`takt-pause`), ИИ и дипфейки (`deepfake-studio`, `bot-oder-buddy`).
  - *Stark werden / Familie*: права ребёнка (`kinderrechte-entdecker`, `rechte-kompass`, `rechte-lexikon`, `plattform-rechte-13`), участие и голосования (`mitmach-arena`, `kinderrat`, `wahlkabine`), раннее развитие и безопасность (`gefuehle-entdecker`, `sicher-unterwegs`, `notruf-held`, `mathe-entdecker`, прототип `geschichten-werkstatt`), семейные инструменты (`familien-medienvertrag`, `familienrat`, `familien-bildschirmzeit`).
  - *Kita, Fachkräfte и Betreiber*: методические материалы и печатные конструкторы (`kita-wochenplaner`, `elternbrief-generator`, `stundenentwurf-*`, `oer-vorlage`), а также self-audit и генераторы соответствия для владельцев сервисов (`kriterien-check`, `fragfinn-selbsttest`, `impressum-generator`, `datenschutz-baukasten`, `ki-transparenz-check`, `dsa-selbstaudit`, `bfsg-check`, `jmstv-einstufungs-helfer`, `compliance-koffer`, `foerder-navigator`).
  - В детских приложениях предусмотрена родительская страница `eltern.html`, настройки доступности (контраст и шрифт по BFSG), кнопка сброса собственных данных («Daten-Karte») и «Hilfe-Insel (116 111)» в 65 приложениях.
- **Общие пакеты (`packages/`):**
  - `packages/kinder-ui` — UI-компоненты, стили (в т.ч. RTL через `richtung.mjs`), настройки доступности и мини-i18n (`de`, `en`, `uk`, `ru`, `Leichte Sprache` для поддерживаемых приложений).
  - `packages/quiz-kern` — общий движок викторин и валидатор банков вопросов (режимы `Klassen-Modus`, `Duett-Modus`, `Geschwister-Staffel`; используется в 26 приложениях).
  - `packages/kinderschutz` — проверки соответствия, блокировка внешних запросов и тесты охвата `Hilfe-Insel`.
- **Сервер, инструменты и CI (`tools/`, `.github/workflows/test.yml`):**
  - `tools/serve.mjs` — локальный статический HTTP-сервер на Node.js (порт по умолчанию `8070`) со строгой CSP (`default-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:`) и защитой от обхода путей.
  - Проверочные скрипты: `tools/sitzung-pruefung.mjs`, `tools/zahlen.mjs`, `tools/browser-pruefung.mjs`, `tools/quiz-durchlauf.mjs` и др.
  - CI (`.github/workflows/test.yml` на Node.js 22): запускает `npm test` (3393 теста по данным `README.md`), проверяет отсутствие сторонних пакетов в `node_modules` и внешних HTTP/HTTPS URL в runtime-коде.
- **Документация (`docs/`):** анализ, требования соответствия (`02-anforderungen.md`), архитектура (`03-architektur.md`), дорожная карта (`04-roadmap.md`), грантовый плейбук, каталоги конструктора (`09-baukasten-katalog.md`, `10-praleska-baukasten.md`), хартия прав ребёнка (`11-kinderrechte-charta.md`).

### 3. Прототипы в ветках `codex/*` (открытые PR)
- **`codex/-ein-netz-fur-kinder-nv0cw8` (PR [#4](https://github.com/svend4/info70/pull/4), open):** монорепозиторий `info70-kinder-netz-monorepo` (Node `>=18`) с 4 статическими прототипами в `apps/` (`safe-search`, `media-time`, `help-bridge`, `ai-literacy`), общими пакетами `packages/shared-data`, `packages/app-shell`, `packages/static-server`, скриптом `scripts/validate-monorepo.mjs` и тестами в `tests/`.
- **`codex/-ein-netz-fur-kinder` (PR [#1](https://github.com/svend4/info70/pull/1), draft):** интерактивное развитие этих 4 инструментов (`info70-kinder-netz-toolkit`, Node `>=22`), корневой портал (`index.html`, `portal.css`, `portal.js`), проверки `validate` и `browser-smoke`.

---

## Стек технологий и структура каталогов

- **Стек (основная ветка разработки `claude/children-network-programs-germany-hr0jh9`):** HTML5, CSS3, Vanilla JavaScript / ES-модули (`.mjs`), Node.js `>=20`, встроенный `node:test`, `localStorage`, Zero-Dependency (без сторонних npm-пакетов).

**Ветка `main`:** `1.doc`, `LICENSE`, `PRALESKA.pdf`, `README.md`, `info.txt`, `материалы умк  1 курс.docx`

**Ветка `claude/children-network-programs-germany-hr0jh9`:**
```text
.
├── .github/workflows/test.yml
├── LICENSE
├── README.md
├── index.html / geschichte.html / impressum.html
├── package.json
├── apps/        (232 каталога приложений)
├── docs/        (аналитика, стандарты, каталоги-конструкторы)
├── packages/    (kinder-ui, quiz-kern, kinderschutz)
└── tools/       (serve.mjs, проверки браузера, квизов и метрик)
```

---

## Ветки и статус разработки

- `main` *(защищённая ветка по умолчанию)* — справочные и учебные материалы.
- `claude/children-network-programs-germany-hr0jh9` *(защищённая ветка, не влита в `main`)* — основной монорепозиторий `Kindermedien-Monorepo` (232 приложения, 3 пакета, 3393 теста).
- `codex/-ein-netz-fur-kinder-nv0cw8` *(защищённая ветка, PR [#4](https://github.com/svend4/info70/pull/4) open)* — 4 прототипа с `static-server`, `app-shell`, `shared-data`.
- `codex/-ein-netz-fur-kinder` *(защищённая ветка, PR [#1](https://github.com/svend4/info70/pull/1) draft)* — toolkit из 4 интерактивных приложений и портала.
- `svend4-patch-1`, `svend4-patch-2` *(защищённые ветки)*.

---

## Установка и запуск

В ветке `main` приложения отсутствуют. Для запуска `Kindermedien-Monorepo` переключитесь на ветку `claude/children-network-programs-germany-hr0jh9` (требуется Node.js `>=20`, установка npm-зависимостей не нужна):

```bash
git clone https://github.com/svend4/info70.git
cd info70
git checkout claude/children-network-programs-germany-hr0jh9

npm run dev           # локальный HTTP-сервер на http://localhost:8070
npm test              # запуск тестов (node --test)
npm run test:sitzung  # проверка сессии (node tools/sitzung-pruefung.mjs)
npm run zahlen        # подсчёт статистики (node tools/zahlen.mjs)
```

Для запуска отдельных прототипов из PR #4 (`codex/-ein-netz-fur-kinder-nv0cw8`, Node.js `>=18`) доступны скрипты `npm run check`, `npm run validate`, `npm run start:safe-search`, `npm run start:media-time`, `npm run start:help-bridge`, `npm run start:ai-literacy`. В PR #1 (`codex/-ein-netz-fur-kinder`, Node.js `>=22`) используются `npm test`, `npm run validate`, `npm run smoke`.

---

## Лицензия

Проект распространяется под лицензией **GNU Affero General Public License v3.0 (AGPL-3.0)** — см. файл [LICENSE](LICENSE) (в `package.json` ветки `claude/children-network-programs-germany-hr0jh9` также указано `"license": "AGPL-3.0-only"`).
