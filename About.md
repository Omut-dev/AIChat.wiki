# AIChat

**Локальный десктопный чат с LLM. Полностью offline. Никакой телеметрии. Никаких утечек.**

Java 25 · JavaFX 25 · Ollama · LangChain4j

---

## Что это

AIChat — настольное приложение для общения с локальными языковыми моделями. Всё работает **на вашей машине**: модель, история, вложения, экспорт. Ничего не уходит в облако.

Проект вырос из простой идеи: **если у вас есть GPU и Ollama, вам не нужен ChatGPT для работы с чувствительными данными.**

---

## Для кого

- **Разработчики**, которые хотят LLM-ассистента без отправки кода наружу.
- **Исследователи**, работающие с приватными данными.
- **Энтузиасты**, которые хотят понять, как работают LLM изнутри.
- **Все**, у кого нет стабильного интернета или кто не доверяет облакам.

---

## Ключевые возможности

### 🔒 Полная приватность

Никаких API-ключей, никаких запросов на внешние серверы. Модель, история, вложения — всё локально. Можно работать без интернета.

### 💬 Полноценный чат

- Streaming-ответы с подсветкой синтаксиса
- Отмена, регенерация, редактирование, удаление сообщений
- Контекст диалога с настраиваемым лимитом
- Прикрепление файлов (код, тексты, конфиги)

### 🎯 Гибкость

- **Named servers** — несколько Ollama-инстансов, переключение через тулбар
- **Named prompts** — библиотека промптов, переключение без перезапуска
- **4 темы** — Nord Light/Dark, Primer Light/Dark
- **Настройки** — temperature, timeout, лимиты

### 💾 Экспорт в 4 формата

- `.md` — для Git, Notion, Obsidian
- `.json` — для программной обработки
- `.html` — самодостаточная страница для чтения
- `.pdf` — для печати и архива

### 🔍 Поиск по истории

Подсветка всех совпадений, навигация prev/next, счётчик «N из M». Работает на больших чатах без лагов.

### 🛠 Качество

- **374 автотеста** (JUnit 5 + AssertJ + Mockito)
- **76.5% coverage** (JaCoCo → SonarCloud)
- **0 issues**, **0 duplications**, **Quality Gate Passed**
- **CI на GitHub Actions** — на каждый push и PR
- **Branch protection** на master

---

## Технологии

| Слой | Стек |
|---|---|
| Язык | Java 25 |
| UI | JavaFX 25 + WebView |
| LLM | Ollama через LangChain4j |
| Markdown | CommonMark + Jsoup |
| JSON | Jackson |
| PDF | OpenPDF |
| Тесты | JUnit 5, AssertJ, Mockito |
| CI/CD | GitHub Actions, SonarCloud |

---

## Скриншоты

### Основное окно

![Main window](https://raw.githubusercontent.com/Omut-dev/AIChat/master/docs/screenshot-main.png)

*Здесь будет скриншот главного окна после первого стабильного релиза.*

### Поиск по истории

![Search in transcript](https://raw.githubusercontent.com/Omut-dev/AIChat/master/docs/screenshot-search.png)

*Подсветка совпадений, навигация, счётчик «N из M».*

### Настройки

![Settings](https://raw.githubusercontent.com/Omut-dev/AIChat/master/docs/screenshot-settings.png)

*Серверы, промпты, temperature, timeout, лимиты.*

**Примечание:** скриншоты добавятся после создания папки `docs/` в репозитории.

---

## Быстрый старт

**1. Установите Ollama**

- [ollama.com/download](https://ollama.com/download)
- Windows, macOS, Linux

**2. Скачайте модель**
