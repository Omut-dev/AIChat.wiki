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

#### 💬 Чат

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
| F10 | Автосохранение диалога при закрытии | 2-3 ч | 🟡 Medium |
| F11 | Advanced search: regex / case / whole word | 4-6 ч | 🟢 Low |
| F12 | Bookmarks / pinned messages | 3-4 ч | 🟢 Low |
| F13 | Branching диалога (откат + альтернативная ветка) | 8-12 ч | 🟡 Medium |
| F14 | Hotkeys customization | 3-4 ч | 🟢 Low |

#### 🧠 Управление LLM

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F15 | Model Manager: список доступных к загрузке LLM | 4-6 ч | 🔴 High |
| F16 | Model Manager: pull / delete / show info | 6-8 ч | 🔴 High |
| F17 | Управление работающими моделями (load / unload / keep_alive) | 4-6 ч | 🟡 Medium |
| F18 | Prompt library (шаринг промптов) | 4-6 ч | 🟢 Low |
| F18a | Modelfile editor: создание кастомных моделей (FROM + SYSTEM + PARAMETERS) | 6-8 ч | 🟡 Medium |
| F18b | Modelfile export: сохранить и поделиться кастомной моделью | 2-3 ч | 🟢 Low |
| F18c | Model aliases: короткие имена для длинных моделей | 2-3 ч | 🟢 Low |
| F18d | Model presets: сохранённые конфигурации (temperature, context, system) для каждой модели | 3-4 ч | 🟡 Medium |

#### 💾 Хранение данных (SQLite)

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F27 | SQLite: инфраструктура + миграции схемы | 4-6 ч | 🔴 High |
| F28 | SQLite: persist истории чатов | 8-12 ч | 🔴 High |
| F28a | SQLite: замена UserConfig | 6-8 ч | 🟡 Medium |
| F28b | SQLite FTS5: поиск по всем чатам | 6-8 ч | 🟡 Medium |
| F28c | UI: список прошлых чатов + загрузка | 6-8 ч | 🟡 Medium |

#### 🔀 Multi-chat и Dual-LLM

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F19 | Multi-chat: несколько чатов параллельно | 8-12 ч | 🟡 Medium |
| F20 | Dual-LLM: сравнение ответов двух моделей бок-о-бок | 10-14 ч | 🟡 Medium |

#### 📚 RAG

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F21 | RAG: индексация локальных документов | 10-14 ч | 🔴 High |
| F22 | RAG: эмбеддинги + векторный поиск (nomic-embed-text) | 8-12 ч | 🔴 High |
| F23 | RAG: UI для управления индексом (добавить / удалить / reindex) | 6-8 ч | 🟡 Medium |

#### 🎤 Аудио

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F24 | Audio: Speech-to-Text (Whisper) | 8-12 ч | 🟡 Medium |
| F25 | Audio: Text-to-Speech (озвучка ответов) | 6-8 ч | 🟢 Low |
| F26 | Audio: голосовой ввод (push-to-talk) | 4-6 ч | 🟢 Low |

#### 🛠 Расширенные возможности LLM

| # | Задача | Оценка | Приоритет |
|---|---|---|---|
| F29 | Function calling / tools | 8-12 ч | 🟡 Medium |
| F30 | MCP-серверы (Model Context Protocol) | 10-14 ч | 🟡 Medium |
| F31 | MCP: UI для управления серверами (add / remove / enable) | 4-6 ч | 🟡 Medium |
| F32 | MCP: resources — подключение локальных файлов и папок | 6-8 ч | 🟡 Medium |
| F33 | MCP: prompts — шаблоны от MCP-серверов | 3-4 ч | 🟢 Low |
| F34 | Vision: передача изображений в multimodal LLM (llava, gemma) | 6-8 ч | 🟡 Medium |
| F35 | Thinking mode: показ reasoning-трейса (deepseek-r1, qwen3) | 4-6 ч | 🟡 Medium |
| F36 | Structured output / JSON mode (schema-constrained generation) | 4-6 ч | 🟡 Medium |
| F37 | Multi-modal prompts: изображение + текст + аудио в одном запросе | 6-8 ч | 🟢 Low |
| F38 | Tool-use history: показ какой инструмент вызывался и результат | 3-4 ч | 🟢 Low |
| F39 | Agent mode: автономное выполнение задач в терминале | 12-16 ч | 🟢 Low |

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