# 🗂 Sprint 6 — Issues list

**Milestone:** `Sprint 6`  
**Status:** 🟡 Next  
**Duration:** ~36–51h (or ~28–40h for variant A: 6.0–6.10 only)  
**Goal:** Close P0 defects from code review, expand LLM error handling, decompose God-classes, close test gaps.

> **Numbering rule:** each issue title starts with `6.N:` — same `N` as in the Wiki plan (`Sprint 6 — План`).  
> **PR rule:** `Closes #<real GitHub issue number>`; PR title keeps `6.N: …` for traceability.

---

## 🔴 High priority — 6.0 … 6.4

### 6.0 — Expand `ErrorMessages.humanize` for common LLM failures
**Labels:** `bug`, `ux`, `error-handling` · **Estimate:** 2–3h · **Priority:** 🔴 High

**Description:**  
`ErrorMessages.humanize` currently covers only connection refused, timeout, and model-not-found. Everything else falls through to `cause.getMessage()`, so users see raw exceptions for OOM, context overflow, model busy, load failure, disk full, SSL/DNS, and HTTP 5xx.

**Tasks:**
- Add cases:
  - `out of memory` / `cannot allocate memory` / `mmap failed` → "Not enough RAM to load the model. Try a smaller model (e.g. gemma2:2b) or close other apps."
  - `CUDA out of memory` / `out of VRAM` → "Not enough GPU memory. Try a smaller model or switch to CPU (set OLLAMA_NUM_GPU=0)."
  - `no CUDA GPU` / `no compatible GPU` → "No compatible GPU found. Falling back to CPU (may be slow)."
  - `context length` / `too many tokens` / `exceeds context window` → "Conversation is too long. Clear some messages or reduce the history limit in Settings."
  - `model is busy` / `already processing` / `concurrent request` → "Model is busy with another request. Try again in a moment."
  - `failed to load model` / `error loading model` / `could not load model` → "Model failed to load. Check `ollama list` and the ollama serve logs."
  - `unsupported model` / `invalid model format` → "This model format is not supported by your Ollama version."
  - `no space left` / `disk full` / `ENOSPC` → "Not enough disk space to pull the model."
  - `UnknownHostException` → "Cannot resolve the server hostname. Check the URL in Settings."
  - `SSLException` / `PKIX` → "SSL error connecting to the server. Check the URL and certificates."
  - HTTP 500 / 502 / 503 → "Ollama returned a server error. Check the ollama serve logs."
- Keep fallback: `cause.getMessage()` or `cause.getClass().getSimpleName()`.
- Add `log.error("LLM error", ex)` in `ChatSession.submitStreamingRequest` (catch block).
- Add parameterized tests in `ErrorMessagesTest` for all new cases + fallback.

**Acceptance criteria:**
- All new cases covered by tests.
- User-facing message is short, actionable, no stacktrace.
- Raw exception is logged via SLF4J.

---

### 6.1 — Verify `Future.cancel(true)` closes the HTTP connection
**Labels:** `bug`, `p0`, `streaming` · **Estimate:** 2–3h · **Priority:** 🔴 High · **Related:** F3

**Description:**  
`ChatSession.cancelCurrentRequest` calls `Future.cancel(true)`, but it is unknown whether this closes the HTTP connection held by LangChain4j. If not, every cancel leaks a connection until timeout.

**Tasks:**
- Test: mock `StreamingChatModel.chat(...)` with a blocking handler.
- `send()` → wait for stream start → `cancelCurrentRequest()`.
- Assert no further `onToken` calls and that the transport is closed (spy/mock counter or reflection).
- Document result: "HTTP closed" or "HTTP not closed → F3 needed".

**Acceptance criteria:**
- Test passes.
- Result documented in the issue/PR.

---

### 6.2 — F3: close HTTP connection on streaming cancel
**Labels:** `bug`, `p0`, `streaming` · **Estimate:** 4–6h · **Priority:** 🔴 High · **Depends on:** 6.1

**Description:**  
If 6.1 shows that `Future.cancel(true)` does not close the HTTP connection, implement a mechanism to close it on cancel.

**Tasks:**
- Prefer LangChain4j `Closeable` if available on `StreamingChatModel`.
- Otherwise replace LangChain4j streaming with a manual HTTP client for `/api/chat` (`stream: true`), close `InputStream` on cancel.
- Ensure `onToken` no longer delivered after cancel.
- Add regression test.

**Acceptance criteria:**
- HTTP connection closed on cancel (verified by test).
- No leak across 10 consecutive cancels.

> **Skip this issue** if 6.1 shows HTTP is already closed. Record "not needed, verified by 6.1" in the PR.

---

### 6.3 — `exportPdf`: wrap `OutputStream` in try-with-resources + validate PDF
**Labels:** `bug`, `p0`, `export` · **Estimate:** 2–3h · **Priority:** 🔴 High

**Description:**  
`ChatExporter.exportPdf` opens `Files.newOutputStream(file)` outside try-with-resources. If an exception occurs before `doc.open()`, the stream leaks. There is also no test that the produced PDF is valid or contains text.

**Tasks:**
- Wrap `OutputStream` in try-with-resources; keep `doc.close()` in `finally`.
- Add T-PDF test: open PDF with OpenPDF reader, extract text, assert user/assistant roles present.
- (Optional) assert PDF is parseable by `pdfbox-app` or `mutool info` in CI.

**Acceptance criteria:**
- No `OutputStream` leak on exception.
- PDF opens and contains expected text.

---

### 6.4 — Regression test for `submitStreamingRequest` race
**Labels:** `bug`, `p0`, `concurrency` · **Estimate:** 1–2h · **Priority:** 🔴 High

**Description:**  
Race between `chatWorker.submit(...)` and `currentRequest.set(future)`: if `cancelCurrentRequest` runs in that window, the future is never cancelled. PR #55 may have fixed it; verify and add a regression test.

**Tasks:**
- If PR #55 already added a regression test — link it. If not:
  - Mock `askStreaming` to block.
  - `send()` → wait for `entered` latch.
  - `cancelCurrentRequest()`.
  - Assert `future.isCancelled()` or no `onToken` after cancel.
- If race still present — set `currentRequest` **before** `submit` (e.g. `FutureTask` + `executor.execute`).

**Acceptance criteria:**
- Regression test passes.
- No race window between `submit` and `currentRequest.set`.

---

## 🟡 Medium priority — 6.5 … 6.10

### 6.5 — Extract `ServersRegistry` from `AppConfig`
**Labels:** `refactor`, `srp` · **Estimate:** 3–4h · **Priority:** 🟡 Medium

**Description:**  
`AppConfig` (~450 LOC) mixes server CRUD, prompt CRUD, settings resolution, self-heal. Extract server CRUD.

**Tasks:**
- Create `ServersRegistry` with `serverIds`, `activeServerId`, `serverName`, `serverBaseUrl`, `addServer`, `updateServer`, `removeServer`, `setActiveServer`.
- `AppConfig` delegates to `ServersRegistry`.
- Add `ServersRegistryTest` (migration, self-heal, 100-server uniqueness).

**Acceptance criteria:**
- `AppConfig` reduced by ~150 LOC.
- `AppConfigTest` still passes.
- `ServersRegistryTest` covers migration, self-heal, idempotency.

---

### 6.6 — Extract `PromptsRegistry` from `AppConfig`
**Labels:** `refactor`, `srp` · **Estimate:** 3–4h · **Priority:** 🟡 Medium · **Depends on:** 6.5

**Description:**  
After 6.5, extract prompt CRUD into `PromptsRegistry`.

**Tasks:**
- Create `PromptsRegistry` with `promptIds`, `activePromptId`, `promptName`, `promptText`, `addPrompt`, `updatePrompt`, `removePrompt`, `setActivePrompt`.
- `AppConfig` delegates to `PromptsRegistry`.
- Add `PromptsRegistryTest`.

**Acceptance criteria:**
- `AppConfig` ~150 LOC.
- `AppConfigTest` still passes.
- `PromptsRegistryTest` covers migration, self-heal, idempotency.

---

### 6.7 — Extract `ChatSearchController` from `ChatView`
**Labels:** `refactor`, `srp` · **Estimate:** 3–4h · **Priority:** 🟡 Medium

**Description:**  
`ChatView` (~500 LOC) mixes search state, export, hotkeys, theme, status, JS bridge. Extract search.

**Tasks:**
- Create `ChatSearchController` with `searchTotalMatches`, `searchCurrentIndex`, `onSearchQueryChanged`, `onSearchNext`, `onSearchPrev`, `updateSearchControls`, `reapplySearchIfActive`.
- `ChatView` delegates to it.
- Add `ChatSearchControllerTest` (mock `ChatScripts`).

**Acceptance criteria:**
- `ChatView` reduced by ~60 LOC.
- Search behavior unchanged.
- Tests pass.

---

### 6.8 — Extract `ChatExportController` from `ChatView`
**Labels:** `refactor`, `srp` · **Estimate:** 2–3h · **Priority:** 🟡 Medium · **Depends on:** 6.7

**Description:**  
After 6.7, extract export into `ChatExportController`.

**Tasks:**
- Create `ChatExportController` with `onSave`, `export`, `defaultFileName`.
- `ChatView` delegates to it.
- Add `ChatExportControllerTest`.

**Acceptance criteria:**
- `ChatView` ~300 LOC.
- Export behavior unchanged.
- Tests pass.

---

### 6.9 — HTML cache in `TranscriptJson` by `messageId`
**Labels:** `performance` · **Estimate:** 3–4h · **Priority:** 🟡 Medium

**Description:**  
`TranscriptJson.toJson` re-renders Markdown → HTML on every transcript update. Cache per `messageId`.

**Tasks:**
- Add `Map<String, String> htmlCache` to `TranscriptJson`.
- Invalidate on edit/delete.
- Test with a counting `MarkdownRenderer` that verifies cache hits.

**Acceptance criteria:**
- Repeated `renderTranscript` with unchanged history does not re-render HTML.
- Cache invalidates correctly on edit/delete.

---

### 6.10 — `UserConfig.save`: atomic move + debounce
**Labels:** `performance`, `reliability` · **Estimate:** 3–4h · **Priority:** 🟡 Medium

**Description:**  
`UserConfig.save()` runs on every field change — `addServer` triggers 5 writes. Add atomic move and debounce.

**Tasks:**
- Wrap `Files.move(tmp, file, REPLACE_EXISTING, ATOMIC_MOVE)` in try/catch, fallback to `REPLACE_EXISTING`.
- Debounce `save()` 500ms via `ScheduledExecutorService`.
- Flush on shutdown / `Application.stop`.
- Test: burst of changes → at most 1 write after debounce.

**Acceptance criteria:**
- `addServer` → at most 1 write after debounce.
- Atomic move used when supported.
- No data loss on shutdown.

---

## 🟢 Low priority — 6.11 … 6.21

### 6.11 — Dirty-flag snapshot in `HistoryEditor`
**Labels:** `performance` · **Estimate:** 1–2h · **Priority:** 🟢 Low

**Description:** `HistoryEditor.snapshot()` always copies the list. Add a dirty flag and return a cached copy when nothing changed.

**Tasks:** add `volatile boolean dirty`; set on append/prepend/set/removeFirst/cutFrom/cutAfter/clear; cache `List.copyOf(history)`.

**Acceptance criteria:** repeated `snapshot()` without mutation returns the same instance; mutation invalidates cache.

---

### 6.12 — Lambda cache in `ChatDispatcher`
**Labels:** `performance` · **Estimate:** 1h · **Priority:** 🟢 Low

**Description:** `ChatDispatcher.dispatch` allocates a new `Consumer<ChatListener>` lambda on every call. Cache per event.

**Tasks:** convert each `notifyXxx` to a reusable `Consumer` instance.

**Acceptance criteria:** no lambda allocation in hot path; dispatcher tests still pass.

---

### 6.13 — `OllamaPingTest` via `StubHttpServer`
**Labels:** `test` · **Estimate:** 2–3h · **Priority:** 🟢 Low

**Description:** `OllamaPing` has 0% coverage. Add tests reusing `OllamaLlmServiceTest.StubHttpServer` (not `jdk.httpserver` — removed in #34).

**Tasks:** test 200 with models → "Connected (N models)"; 200 without models → "Connected"; 500 / 404 / refused → `null`; invalid host → `null`.

**Acceptance criteria:** all branches covered.

---

### 6.14 — `AppDefaultsTest`
**Labels:** `test` · **Estimate:** 2–3h · **Priority:** 🟢 Low

**Description:** `AppDefaults` has 0% coverage.

**Tasks:** test bundled `application.properties` present → reads correctly; resource missing → hardcoded fallback; invalid double/int → warning + default.

**Acceptance criteria:** all branches covered.

---

### 6.15 — `UserConfigTest` — `splitCsv`, corrupted file, concurrent save
**Labels:** `test` · **Estimate:** 2–3h · **Priority:** 🟢 Low

**Description:** `UserConfig` is only indirectly tested via `AppConfigTest`.

**Tasks:** `splitCsv` (null, empty, trailing/leading comma, duplicate); corrupted file → empty + warning; concurrent save → no corruption.

**Acceptance criteria:** all branches covered.

---

### 6.16 — `ChatScriptsTest` via mock `WebEngine`
**Labels:** `test` · **Estimate:** 2–3h · **Priority:** 🟢 Low

**Description:** `ChatScripts` has 0% coverage.

**Tasks:** verify `beginStreaming`, `updateStreamingMessage`, `renderTranscript`, `setBusy`, `scrollIfAtBottom`, `scrollToBottom` use the correct JS names; `highlightMatches` return value; `scrollToMatch` return value; `executeScript` exception swallowed.

**Acceptance criteria:** all methods covered; JS names verified.

---

### 6.17 — `AssetLoaderTest`
**Labels:** `test` · **Estimate:** 1–2h · **Priority:** 🟢 Low

**Description:** `AssetLoader` has 0% coverage.

**Tasks:** `wrapInHtml` concatenates CSS + JS + body + body class; `template` cache returns the same instance; `asset` cache returns the same instance.

**Acceptance criteria:** all methods covered.

---

### 6.18 — `ChatExporter` edge cases
**Labels:** `test` · **Estimate:** 1h · **Priority:** 🟢 Low

**Description:** `escapeHtml` and `roleHeader` are private and not directly covered.

**Tasks:** `escapeHtml` handles `&`, `<`, `>`, `"`, `'`; `roleHeader` for USER, ASSISTANT (with/without model), SYSTEM.

**Acceptance criteria:** all branches covered.

---

### 6.19 — `pom.xml`: explicit `jackson-databind` in `<dependencies>`
**Labels:** `build`, `hygiene` · **Estimate:** 0.5h · **Priority:** 🟢 Low

**Description:** `jackson-databind` is only in `<dependencyManagement>`.

**Tasks:** add explicit `<dependency>` with `${jackson.version}`; verify no version drift with `mvn dependency:tree`.

**Acceptance criteria:** version pinned; no drift.

---

### 6.20 — `chat.html`: set `lang="en"`
**Labels:** `hygiene`, `i18n` · **Estimate:** 0.5h · **Priority:** 🟢 Low

**Description:** `chat.html` declares `lang="ru"`, but UI strings are English.

**Tasks:** replace `lang="ru"` with `lang="en"`.

**Acceptance criteria:** `chat.html` has `lang="en"`.

---

### 6.21 — `README.md`: fix markdown in "Downloading models"
**Labels:** `docs`, `hygiene` · **Estimate:** 0.5h · **Priority:** 🟢 Low

**Description:** Heading levels and code fences are misaligned.

**Tasks:** fix heading levels; fix code fences; run `markdownlint` (or `npx markdownlint-cli README.md`).

**Acceptance criteria:** markdownlint passes; section renders correctly.

---

## 📊 Quick reference

| Plan # | GitHub issue title prefix | Priority | Estimate |
|---|---|---|---|
| 6.0 | `6.0: Expand ErrorMessages.humanize` | 🔴 High | 2–3h |
| 6.1 | `6.1: Verify Future.cancel(true) closes HTTP` | 🔴 High | 2–3h |
| 6.2 | `6.2: F3 — close HTTP on streaming cancel` | 🔴 High | 4–6h |
| 6.3 | `6.3: exportPdf try-with-resources + T-PDF` | 🔴 High | 2–3h |
| 6.4 | `6.4: Regression test submitStreamingRequest race` | 🔴 High | 1–2h |
| 6.5 | `6.5: Extract ServersRegistry` | 🟡 Medium | 3–4h |
| 6.6 | `6.6: Extract PromptsRegistry` | 🟡 Medium | 3–4h |
| 6.7 | `6.7: Extract ChatSearchController` | 🟡 Medium | 3–4h |
| 6.8 | `6.8: Extract ChatExportController` | 🟡 Medium | 2–3h |
| 6.9 | `6.9: HTML cache in TranscriptJson` | 🟡 Medium | 3–4h |
| 6.10 | `6.10: UserConfig.save atomic move + debounce` | 🟡 Medium | 3–4h |
| 6.11 | `6.11: Dirty-flag snapshot in HistoryEditor` | 🟢 Low | 1–2h |
| 6.12 | `6.12: Lambda cache in ChatDispatcher` | 🟢 Low | 1h |
| 6.13 | `6.13: OllamaPingTest via StubHttpServer` | 🟢 Low | 2–3h |
| 6.14 | `6.14: AppDefaultsTest` | 🟢 Low | 2–3h |
| 6.15 | `6.15: UserConfigTest splitCsv + corrupted + concurrent` | 🟢 Low | 2–3h |
| 6.16 | `6.16: ChatScriptsTest via mock WebEngine` | 🟢 Low | 2–3h |
| 6.17 | `6.17: AssetLoaderTest` | 🟢 Low | 1–2h |
| 6.18 | `6.18: ChatExporter edge cases` | 🟢 Low | 1h |
| 6.19 | `6.19: pom.xml explicit jackson-databind` | 🟢 Low | 0.5h |
| 6.20 | `6.20: chat.html lang="en"` | 🟢 Low | 0.5h |
| 6.21 | `6.21: README.md fix markdown` | 🟢 Low | 0.5h |

**Totals:**
- 🔴 High (6.0–6.4): 11–17h
- 🟡 Medium (6.5–6.10): 17–23h
- 🟢 Low (6.11–6.21): 15–20h
- **Full:** ~43–60h · **Variant A (6.0–6.10):** ~28–40h