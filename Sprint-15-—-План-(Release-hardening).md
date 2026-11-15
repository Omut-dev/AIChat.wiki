# 🗓 Sprint 15 — План (Release hardening)

**Статус:** ⚪ Planned (финальный спринт Full-сценария, начинается после закрытия Sprint 14)  
**Baseline (после Sprint 14):** ~600 тестов · coverage 86%+ · 0 issues · 0 duplications · Sonar QG Passed · релиз **v1.0.0-beta** (jar + sources + checksums) готов  
**Длительность:** ~30–45ч (разбить на 15a + 15b)  
**Цель:** превратить **v1.0.0-beta** в **v1.0.0-stable** — installer под 3 ОС, auto-update, signing, финальная документация.

---

## 🎯 Приоритеты (High → Low)

### 🔴 High — сначала, критично для релиза stable

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **15.1** | `jpackage` installer для Windows (`.msi` / `.exe`) | 4–6ч | Основная платформа |
| **15.2** | `jpackage` installer для macOS (`.dmg` / `.pkg`) | 4–6ч | Вторая платформа |
| **15.3** | `jpackage` installer для Linux (`.deb` / `.rpm` / AppImage) | 3–5ч | Третья платформа |
| **15.4** | CI: расширить `release.yml` — сборка installers под 3 ОС | 4–6ч | Автоматизация релиза |
| **15.5** | Auto-update: проверка версии через GitHub Releases API | 3–4ч | Без неё пользователь не узнает о новой версии |

### 🟡 Medium — следом

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **15.6** | Auto-update: скачивание + установка (с подтверждением пользователя) | 3–6ч | UX для обновления |
| **15.7** | Проверка обновлений при старте (opt-in в Settings) | 2–3ч | UX |
| **15.8** | Code signing (Windows / macOS) | 4–8ч | Доверие пользователей, но требует сертификат |
| **15.9** | GitHub Release **v1.0.0-stable** (installers + jar + checksums) | 1–2ч | Финальный релиз |
| **15.10** | Обновить `README.md` ссылками на installers + инструкция установки | 1–2ч | UX |
| **15.11** | `CHANGELOG.md` — финализировать `1.0.0-stable` | 0.5–1ч | Для релиза |

### 🟢 Low — по возможности

| # | Задача | Оценка | Причина |
|---|---|---|---|
| **15.12** | TestFX: полное UI-покрытие (если 14.7 дал только базовый setup) | 8–12ч | Post-release polish |
| **15.13** | Хвосты Sprint 14 (если что-то не вошло) | 4–8ч | По ситуации |
| **15.14** | `SECURITY.md` — финальная политика безопасности | 1–2ч | Docs |
| **15.15** | Release notes для v1.0.0-stable (что нового с beta) | 1–2ч | Docs |

---

## 📅 Порядок работы (строгий)

### Подспринт 15a — Installers + CI (первая неделя)

```
15.1 (Windows installer) → 15.2 (macOS installer) → 15.3 (Linux installer)
   ↓
15.4 (CI: release.yml под 3 ОС)
   ↓
15.8 (Code signing, если есть сертификат)
```

**Итого 15a:** ~15–23ч.

### Подспринт 15b — Auto-update + Release stable (вторая неделя)

```
15.5 (check version) → 15.6 (download + install) → 15.7 (opt-in в Settings)
   ↓
15.9 (GitHub Release v1.0.0-stable)
   ↓
15.10 (README) → 15.11 (CHANGELOG) → 15.14 (SECURITY.md) → 15.15 (release notes)
   ↓
15.12 (TestFX полное, если время) → 15.13 (хвосты Sprint 14)
```

**Итого 15b:** ~18–31ч.

---

## 📊 Сводка по оценкам

| Фаза | Задачи | Оценка |
|---|---|---|
| 🔴 High — Installers + CI + auto-update check | 15.1–15.5 | 18–27ч |
| 🟡 Medium — Auto-update + signing + Release | 15.6–15.11 | 12–22ч |
| 🟢 Low — TestFX + docs + хвосты | 15.12–15.15 | 14–24ч |
| **Итого** | | **~44–73ч** |

> **С разбиением на 15a + 15b:** 15a (~15–23ч) + 15b (~18–31ч) = **~33–54ч** (без 15.12 TestFX).
> **С TestFX:** ~44–73ч.

---

## 🎯 Что важно не забыть

### Installers (`jpackage`)

- **JDK 25** уже поддерживает `jpackage` — использовать его, не `install4j` / `IzPack`.
- **Windows:** `.msi` через `jpackage --type msi` (требует WiX Toolset 3.x на CI).
- **macOS:** `.dmg` через `jpackage --type dmg` (требует `xcode-tools` на CI).
- **Linux:** `.deb` через `jpackage --type deb`, `.rpm` через `--type rpm`, AppImage — через `appimagetool` (опционально).
- **Java runtime:** `jpackage` включает JRE (JLink) — installer будет ~80–150 MB. Это нормально.

### CI (`release.yml`)

- Триггер: `push: tags: v*`.
- Матрица: `os: [ubuntu-latest, macos-latest, windows-latest]`.
- Шаги: checkout → setup-java 25 → `mvn clean verify` → `jpackage` → upload artifact → GitHub Release.
- Артефакты: `AIChat-1.0.0-stable-windows.msi`, `AIChat-1.0.0-stable-macos.dmg`, `AIChat-1.0.0-stable-linux.deb`, `AIChat-1.0.0-stable.jar`, `checksums.txt`.

### Auto-update

- **Проверка версии:** HTTP GET к `https://api.github.com/repos/Omut-dev/AIChat/releases/latest`, сравнить `tag_name` с текущей версией.
- **Opt-in:** по умолчанию выключено (offline-by-design). Пользователь включает в Settings.
- **Скачивание:** `HttpClient` (JDK 11+) — без сторонних зависимостей.
- **Установка:** Windows — запустить `.msi`; macOS — открыть `.dmg`; Linux — `dpkg -i` / `rpm -U`.
- **Безопасность:** проверять `checksums.txt` перед установкой. HTTPS only.

### Code signing

- **Windows:** требует `.pfx` сертификат (~200–500$ / год). Если нет — installer будет с warning «Unknown publisher».
- **macOS:** требует Apple Developer ID (~99$ / год). Без signing — Gatekeeper заблокирует `.dmg`.
- **Если сертификатов нет** — задокументировать в `SECURITY.md` как known limitation, installer всё равно работает (с warning).

### Версии

- `1.0.0-beta` (Sprint 14) → `1.0.0-stable` (Sprint 15).
- Semver: `MAJOR.MINOR.PATCH`. `1.0.0-stable` — первый стабильный.
- После релиза: `1.0.1` (багфикс), `1.1.0` (фича), `2.0.0` (breaking).

---

## ✅ Definition of Done (для каждой задачи)

1. Issue создан и привязан к milestone `Sprint 15`.
2. Ветка от свежего master (после Sprint 14).
3. Код написан и покрыт тестами (coverage не падает).
4. `mvn clean verify` локально зелёный.
5. PR создан с `Closes #NN`.
6. CI на PR зелёный, Sonar QG Passed.
7. Squash and merge.
8. Ветка удалена, CI на master зелёный.

### Дополнительно для 15.4 (release.yml)

- Матрица 3 ОС, `jpackage` под каждую.
- Артефакты: `.msi`, `.dmg`, `.deb`, `.jar`, `checksums.txt`.
- GitHub Release создан автоматически с этими артефактами.

### Дополнительно для 15.9 (GitHub Release stable)

- Тег `v1.0.0-stable` создан.
- GitHub Release создан с артефактами.
- `README.md` обновлён ссылками на installers + инструкция установки.

---

## 📌 Целевые метрики после Sprint 15 (v1.0.0-stable)

| Метрика | После Sprint 14 (beta) | После Sprint 15 (stable) |
|---|---|---|
| Тестов | ~600 | ~610 |
| Coverage | 86%+ | 86%+ (TestFX полное — по желанию) |
| Duplications | 0.0% | 0.0% |
| QG | Passed | Passed |
| Security | A | A |
| LOC | ~6.6k | ~6.8k (+ installers, auto-update) |
| `ChatView` | ~280 | ~280 |
| `AppConfig` | ~140 | ~140 |
| **Installers** | ❌ | ✅ Windows `.msi` · macOS `.dmg` · Linux `.deb` |
| **Auto-update** | ❌ | ✅ check + download + install (opt-in) |
| **Signing** | ❌ | ✅ (если есть сертификат) / ⚠️ known limitation |
| **Release v1.0.0-stable** | ❌ | ✅ |

---

## 📌 Итог

**Sprint 15 — это «Release hardening»: installer × 3 ОС, auto-update, signing, релиз v1.0.0-stable.**

Если выбрать **вариант A** (15a + 15b, без TestFX) — это **~33–54ч**, безопасно и предсказуемо.  
Если **вариант B** (с полным TestFX) — это **~44–73ч**, но TestFX — post-release polish, не блокер.

Рекомендую **вариант A**: сначала installers + CI + auto-update + stable release. TestFX — отдельно, post-release.

**После Sprint 15 закрыто (Full-сценарий):**
- Sprint 1–5 — базовый чат, LLM, настройки, темы, экспорт, поиск, tech debt.
- Sprint 6–7 — P0-фиксы, рефакторинг God-классов, хрупкие места.
- Sprint 8 — Model Manager + SQLite infrastructure.
- Sprint 9 — persist history + SQLite config + UI past chats.
- Sprint 10 — FTS5, Multi-chat, Dual-LLM, Medium/Low polish.
- Sprint 11 — Audio (STT, TTS, push-to-talk).
- Sprint 12 — Function calling + MCP + Vision + Thinking + JSON mode.
- Sprint 13 — Agent mode + Tool-use history.
- Sprint 14 — Multi-modal + Agent Sandbox + Release v1.0.0-beta + Docs.
- **Sprint 15 — Installers × 3 ОС + auto-update + signing + Release v1.0.0-stable.**

**Full-сценарий AIChat = 15 спринтов · ~280–370ч · релиз v1.0.0-stable.** 🎉

**Что осталось за пределами Full-сценария (post-release):**
- Полное TestFX-покрытие UI (15.12).
- Code signing, если сертификат появится.
- Release workflow для разных платформ installers (если 15.1–15.3 вручную).
- Telemetry opt-in (off by default).
- Плагины.