# Features

Обзор того, что уже реализовано в AIChat, и что запланировано на будущее.

**Последнее обновление:** 15 октября 2026 · после Sprint 5

---

## ✅ Реализовано

### 💬 Чат

- Отправка сообщений в локальную LLM через Ollama
- Streaming-ответы с подсветкой синтаксиса (highlight.js)
- История диалога в памяти с авто-обрезкой по лимиту сообщений
- Отмена текущего запроса (`Stop`)
- Регенерация последнего ответа (`Regenerate`)
- Редактирование последнего сообщения пользователя
- Удаление сообщения и всего, что идёт после него

### 🎯 Мультиязычные модели и промпты

- Named Ollama servers (F18) — переключение между серверами через тулбар
- Named prompts (F13) — переключение между промптами
- CRUD для серверов и промптов через Settings
- Миграция legacy-настроек при первом запуске
- Self-heal при потере сервера или промпта

### 📎 Работа с файлами

- Attach файлов (`.txt`, `.md`, `.json`, `.xml`, `.yaml`, `.java`, `.py`, `.js`, `.ts` и др.)
- Ограничение размера файла (`attachMaxChars`)
- Автоматическое добавление содержимого в контекст

### 💾 Экспорт диалога

- `.md` — Markdown с заголовками ролей
- `.json` — структурированный JSON с полями `id`, `role`, `text`, `timestamp`, `model`, `durationMillis`
- `.html` — самодостаточная страница с inline CSS
- `.pdf` — PDF через OpenPDF
- Выбор формата по расширению в FileChooser

### 🔍 Поиск

- Поиск по истории чата с подсветкой всех совпадений
- Навигация prev/next между совпадениями
- Счётчик «N из M» в тулбаре
- Case-insensitive поиск

### ⚙️ Настройки

- Temperature (0.0 — 2.0)
- Request timeout (1 — 120 минут)
- History limit (2 — 1000 сообщений)
- Attach size limit (символы)
- 4 темы: Nord Light, Nord Dark, Primer Light, Primer Dark

### 🖥 UI

- JavaFX WebView с рендерингом Markdown → HTML
- Санитизация HTML через Jsoup (защита от XSS)
- Копирование кода кнопкой в code-блоках
- Копирование последнего ответа
- Context menu на сообщениях (Delete / Edit / Copy as Markdown)
- Keyboard shortcuts: `Ctrl+L` (clear), `Ctrl+K` (model selector), `Esc` (focus input)

### 🔧 Инфраструктура

- GitHub Actions CI: `mvn clean verify` на push в master и feature-ветки
- JaCoCo coverage → SonarCloud
- Branch protection на master: PR + green CI обязательны
- Dependabot alerts
- Secret scanning + Push protection

---

## 🚧 В работе (Sprint 6)

### Рефакторинг

- 6.1 `ServersRegistry` — вынести CRUD серверов из `AppConfig`
- 6.2 `PromptsRegistry` — вынести CRUD промптов из `AppConfig`
- 6.3 `ChatSearchController` — вынести поиск из `ChatView`
- 6.4 `ChatExportController` — вынести экспорт из `ChatView`

### Оптимизация UI

- 6.5 HTML кэш в `TranscriptJson` по `messageId`
- 6.6 Dirty-flag snapshot в `HistoryEditor`
- 6.7 Кэш лямбд в `ChatDispatcher`
- 6.8 Batch save в `UserConfig` (debounce 500ms)

### Тесты

- 6.9 `OllamaPingTest` через HttpServer
- 6.10 `AppDefaultsTest` + `UserConfigTest.splitCsv`
- 6.11 `ChatScriptsTest` через mock WebEngine
- 6.12 `ChatExporter` edge cases
- 6.13 `AssetLoaderTest`

---

## 📦 Планируется

### ✨ Фичи

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F1 | Persist chat history между сессиями | 6-8 ч | 🔴 High |
| F2 | Presets для system prompt | 2-3 ч | 🟡 Medium |
| F3 | Streaming cancel через HTTP close langchain4j | 2-4 ч | 🟡 Medium |
| F4 | Multi-line input в TextArea | 3-4 ч | 🟢 Low |
| F5 | Token counting / cost | 4-6 ч | 🟢 Low |
| F6 | Экспорт в clipboard | 1-2 ч | 🟢 Low |
| F7 | Auto-scroll toggle | 2-3 ч | 🟢 Low |
| F8 | i18n UI (ResourceBundle ru/en) | 4-6 ч | 🟢 Low |
| F9 | История чатов (список прошлых сессий) | 6-8 ч | 🟡 Medium |

### 🏗 Долгосрочное

| Задача | Оценка |
|---|---|
| Release workflow на тэг (`v*`) | 3-4 ч |
| README / SECURITY.md | 2-3 ч |
| TestFX для UI-тестов | 8-12 ч |
| JavaFX `jdk.jsobject` deprecation fix | 1-2 ч |
| Sonar Quality Gate thresholds tuning | 1-2 ч |

---

## ❌ Не планируется

- Облачные LLM (OpenAI, Anthropic) — проект намеренно **offline**
- Мобильная версия (Android / iOS)
- Веб-версия
- Многопользовательский режим

---

## 📊 Метрики (после Sprint 5)

| Метрика | Значение |
|---|---|
| Тестов | 374 |
| Coverage | 76.5% |
| Duplications | 0.0% |
| Open issues (Sonar) | 0 |
| Quality Gate | Passed |
| Security rating | A |
| Lines of Code | 3.8k |

---

## 🔗 Ссылки

- [README](https://github.com/Omut-dev/AIChat) — install, requirements
- [Roadmap](Roadmap) — план спринтов
- [SonarCloud](https://sonarcloud.io/project/overview?id=Omut-dev_AIChat) — coverage, quality
- [Actions](https://github.com/Omut-dev/AIChat/actions) — CI