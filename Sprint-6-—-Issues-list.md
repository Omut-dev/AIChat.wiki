# 🗂 Sprint 6 — Issues list

**Milestone:** `Sprint 6`  
**Status:** 🟡 Next  
**Duration:** ~36–51h  
**Goal:** Close P0 defects from code review, expand LLM error handling, decompose God-classes, close test gaps.

---

## 🔴 High priority

### 1. Expand `ErrorMessages.humanize` for common LLM failures
**Labels:** `bug`, `ux`, `error-handling`  
**Estimate:** 2–3h

**Description:**
`ErrorMessages.humanize` currently covers only three cases (connection refused, timeout, model not found). Users still see raw exception messages for common failures such as out-of-memory (RAM or VRAM), context length exceeded, model busy, model load failure, disk full during pull, SSL/DNS errors, and HTTP 5xx responses.

**Tasks:**
- Add cases for:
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
- Add `log.error("LLM error", ex)` in `ChatSession.submitStreamingRequest` (catch block) for raw stacktrace.
- Add parameterized tests in `ErrorMessagesTest` for every new case + fallback.

**Acceptance criteria:**
- All new cases covered by tests.
- User-facing message is short, actionable, and contains no stacktrace.
- Raw exception is logged via SLF4J.

---

### 2. Verify `Future.cancel(true)` closes the HTTP connection
**Labels:** `bug`, `p0`, `streaming`  
**Estimate:** 2–3h  
**Related:** F3 (streaming cancel)

**Description:**
`ChatSession.cancelCurrentRequest` calls `Future.cancel(true)`, but it is unknown whether this actually closes the HTTP connection held by LangChain4j. If it does not, each cancel leaks a connection until the timeout.

**Tasks:**
- Write a test that mocks `StreamingChatModel.chat(...)` with a blocking handler.
- Call `send()`, wait for the stream to start, then `cancelCurrentRequest()`.
- Assert that no further `onToken` calls are delivered and that the underlying transport is closed (verify via a spy/mock counter or reflection on LangChain4j internals).
- Document the result: "HTTP closed" or "HTTP not closed → F3 needed".

**Acceptance criteria:**
- Test passes.
- Result documented in the issue/PR. If the connection is not closed, F3 must be escalated.

---

### 3. F3: Close HTTP connection on streaming cancel
**Labels:** `bug`, `p0`, `streaming`  
**Estimate:** 4–6h  
**Depends on:** #2 (verify cancel behavior)

**Description:**
If `Future.cancel(true)` does not close the HTTP connection, implement a mechanism to close the connection when the user cancels a streaming request.

**Tasks:**
- Prefer LangChain4j's `Closeable` (if available on `StreamingChatModel`).
- Otherwise, replace LangChain4j streaming with a manual HTTP client for `/api/chat` with `stream: true` and close the `InputStream` on cancel.
- Ensure `onToken` is no longer delivered after cancel.
- Add regression test.

**Acceptance criteria:**
- HTTP connection closed on cancel (verified by test).
- `onToken` ignored after cancel.
- No leak across 10 consecutive cancels (verified via test or manual measurement).

---

### 4. `exportPdf`: wrap `OutputStream` in try-with-resources and validate PDF
**Labels:** `bug`, `p0`, `export`  
**Estimate:** 2–3h

**Description:**
`ChatExporter.exportPdf` opens `Files.newOutputStream(file)` outside try-with-resources. If an exception occurs before `doc.open()`, the stream leaks. Also, there is no test that the produced PDF is valid or contains text.

**Tasks:**
- Wrap `OutputStream` in try-with-resources.
- Keep `doc.close()` in `finally`.
- Add `T-PDF` test: open the PDF with OpenPDF reader, extract text, assert it contains user/assistant roles.
- (Optional) Assert PDF is parseable by an external tool (`pdfbox-app` or `mutool info`) if available in CI.

**Acceptance criteria:**
- No `OutputStream` leak on exception (verified by test).
- PDF opens and contains expected text.

---

### 5. Regression test for `submitStreamingRequest` race
**Labels:** `bug`, `p0`, `concurrency`  
**Estimate:** 1–2h

**Description:**
There is a race between `chatWorker.submit(...)` and `currentRequest.set(future)`. If `cancelCurrentRequest` runs in that window, the future is never cancelled. PR #55 may have fixed this; verify and add a regression test.

**Tasks:**
- If PR #55 added a regression test, link it. If not, add one:
  - Mock `askStreaming` to block.
  - Call `send()`, wait for `entered` latch.
  - Call `cancelCurrentRequest()`.
  - Assert `future.isCancelled() == true` or that `onToken` is not delivered.
- If race is still present, fix by setting `currentRequest` **before** `submit` (e.g. `FutureTask` + `executor.execute`).

**Acceptance criteria:**
- Regression test passes.
- No race window between `submit` and `currentRequest.set`.

---

## 🟡 Medium priority

### 6. Extract `ServersRegistry` from `AppConfig`
**Labels:** `refactor`, `srp`  
**Estimate:** 3–4h

**Description:**
`AppConfig` (~450 LOC) mixes CRUD for named servers, CRUD for named prompts, settings resolution, and self-heal. Extract server CRUD into `ServersRegistry`.

**Tasks:**
- Create `ServersRegistry` with `serverIds`, `activeServerId`, `serverName`, `serverBaseUrl`, `addServer`, `updateServer`, `removeServer`, `setActiveServer`.
- `AppConfig` delegates to `ServersRegistry`.
- Add `ServersRegistryTest` with migration, self-heal, 100-server uniqueness.

**Acceptance criteria:**
- `AppConfig` reduced by ~150 LOC.
- All `AppConfigTest` cases still pass.
- `ServersRegistryTest` covers migration, self-heal, idempotency.

---

### 7. Extract `PromptsRegistry` from `AppConfig`
**Labels:** `refactor`, `srp`  
**Estimate:** 3–4h  
**Depends on:** #6

**Description:**
After #6, extract prompt CRUD into `PromptsRegistry`.

**Tasks:**
- Create `PromptsRegistry` with `promptIds`, `activePromptId`, `promptName`, `promptText`, `addPrompt`, `updatePrompt`, `removePrompt`, `setActivePrompt`.
- `AppConfig` delegates to `PromptsRegistry`.
- Add `PromptsRegistryTest`.

**Acceptance criteria:**
- `AppConfig` reduced to ~150 LOC.
- All `AppConfigTest` cases still pass.
- `PromptsRegistryTest` covers migration, self-heal, idempotency.

---

### 8. Extract `ChatSearchController` from `ChatView`
**Labels:** `refactor`, `srp`  
**Estimate:** 3–4h

**Description:**
`ChatView` (~500 LOC) mixes search state, export, hotkeys, theme, status, JS bridge. Extract search into `ChatSearchController`.

**Tasks:**
- Create `ChatSearchController` with `searchTotalMatches`, `searchCurrentIndex`, `onSearchQueryChanged`, `onSearchNext`, `onSearchPrev`, `updateSearchControls`, `reapplySearchIfActive`.
- `ChatView` delegates to it.
- Add `ChatSearchControllerTest` with mock `ChatScripts`.

**Acceptance criteria:**
- `ChatView` reduced by ~60 LOC.
- Search behavior unchanged.
- `ChatSearchControllerTest` passes.

---

### 9. Extract `ChatExportController` from `ChatView`
**Labels:** `refactor`, `srp`  
**Estimate:** 2–3h  
**Depends on:** #8

**Description:**
After #8, extract export into `ChatExportController`.

**Tasks:**
- Create `ChatExportController` with `onSave`, `export`, `defaultFileName`.
- `ChatView` delegates to it.
- Add `ChatExportControllerTest`.

**Acceptance criteria:**
- `ChatView` reduced to ~300 LOC.
- Export behavior unchanged.
- Tests pass.

---

### 10. HTML cache in `TranscriptJson` by `messageId`
**Labels:** `performance`  
**Estimate:** 3–4h

**Description:**
`TranscriptJson.toJson` re-renders Markdown → HTML on every transcript update. Cache the rendered HTML per `messageId`.

**Tasks:**
- Add `Map<String, String> htmlCache` to `TranscriptJson`.
- Invalidate when a message is edited/deleted.
- Add a test that verifies the cache is used (e.g. via a counting `MarkdownRenderer`).

**Acceptance criteria:**
- Repeated `renderTranscript` with unchanged history does not re-render HTML.
- Cache invalidates correctly on edit / delete.

---

### 11. `UserConfig.save`: atomic move + debounce
**Labels:** `performance`, `reliability`  
**Estimate:** 3–4h

**Description:**
`UserConfig.save()` is called on every field change — `addServer` triggers 5 writes. Add atomic move and debounce.

**Tasks:**
- Wrap `Files.move(tmp, file, REPLACE_EXISTING, ATOMIC_MOVE)` in try/catch with fallback to `REPLACE_EXISTING` only.
- Debounce `save()` 500ms via a `ScheduledExecutorService`.
- Flush on `shutdown` / `Application.stop`.
- Add a test that measures write count over a burst of changes.

**Acceptance criteria:**
- `addServer` produces at most 1 write after debounce.
- Atomic move used when supported.
- No data loss on shutdown.

---

## 🟢 Low priority

### 12. Dirty-flag snapshot in `HistoryEditor`
**Labels:** `performance`  
**Estimate:** 1–2h

**Description:**
`HistoryEditor.snapshot()` always copies the list. Add a dirty flag so repeated `snapshot()` calls without mutation return a cached copy.

**Tasks:**
- Add `volatile boolean dirty`.
- Set `dirty = true` on append / prepend / set / removeFirst / cutFrom / cutAfter / clear.
- Cache `List.copyOf(history)` and return it if `!dirty`.

**Acceptance criteria:**
- Repeated `snapshot()` calls without mutation return the same instance.
- Mutation invalidates cache.

---

### 13. Lambda cache in `ChatDispatcher`
**Labels:** `performance`  
**Estimate:** 1h

**Description:**
`ChatDispatcher.dispatch` creates a new `Consumer<ChatListener>` lambda on every call. Cache per event.

**Tasks:**
- Convert each `notifyXxx` to a reusable `Consumer` instance.
- Benchmark or at least document the gain.

**Acceptance criteria:**
- No lambda allocation in hot path.
- All dispatcher tests pass.

---

### 14. `OllamaPingTest` via `StubHttpServer`
**Labels:** `test`  
**Estimate:** 2–3h

**Description:**
`OllamaPing` has 0% coverage. Add tests using `OllamaLlmServiceTest.StubHttpServer` (not `jdk.httpserver`).

**Tasks:**
- Reuse `StubHttpServer` from `OllamaLlmServiceTest`.
- Test: 200 with models → "Connected (N models)".
- Test: 200 without models → "Connected".
- Test: 500 / 404 / connection refused → `null`.
- Test: invalid host → `null`.

**Acceptance criteria:**
- `OllamaPingTest` covers all branches.

---

### 15. `AppDefaultsTest`
**Labels:** `test`  
**Estimate:** 2–3h

**Description:**
`AppDefaults` has 0% coverage. Add tests for bundled properties, fallback to hardcoded constants, and invalid values.

**Tasks:**
- Test: `application.properties` present → reads correctly.
- Test: resource missing → falls back to hardcoded defaults.
- Test: invalid double / int → logs warning, returns default.

**Acceptance criteria:**
- `AppDefaultsTest` covers all branches.

---

### 16. `UserConfigTest` — `splitCsv`, corrupted file, concurrent save
**Labels:** `test`  
**Estimate:** 2–3h

**Description:**
`UserConfig` is only indirectly tested via `AppConfigTest`. Add direct tests.

**Tasks:**
- `splitCsv`: null, empty, trailing comma, leading comma, duplicate.
- Corrupted file: load with garbage → starts empty, logs warning.
- Concurrent save: two threads → no corruption.

**Acceptance criteria:**
- `UserConfigTest` covers all branches.

---

### 17. `ChatScriptsTest` via mock `WebEngine`
**Labels:** `test`  
**Estimate:** 2–3h

**Description:**
`ChatScripts` has 0% coverage. Add tests with mock `WebEngine`.

**Tasks:**
- Test: `beginStreaming`, `updateStreamingMessage`, `renderTranscript`, `setBusy`, `scrollIfAtBottom`, `scrollToBottom` call the correct JS names.
- Test: `highlightMatches` returns match count; returns 0 on error.
- Test: `scrollToMatch` returns `true` / `false`.
- Test: `executeScript` exception → swallowed, logged.

**Acceptance criteria:**
- All methods covered.
- JS names verified.

---

### 18. `AssetLoaderTest`
**Labels:** `test`  
**Estimate:** 1–2h

**Description:**
`AssetLoader` has 0% coverage. Add tests.

**Tasks:**
- Test: `wrapInHtml` concatenates CSS + JS + body + body class.
- Test: `template` cache returns the same instance on second call.
- Test: `asset` cache returns the same instance.

**Acceptance criteria:**
- All methods covered.

---

### 19. `ChatExporter` edge cases
**Labels:** `test`  
**Estimate:** 1h

**Description:**
`ChatExporter.escapeHtml` and `ChatExporter.roleHeader` are private and not directly covered.

**Tasks:**
- Test: `escapeHtml` handles `&`, `<`, `>`, `"`, `'`.
- Test: `roleHeader` for USER, ASSISTANT (with/without model), SYSTEM.

**Acceptance criteria:**
- All branches of `escapeHtml` and `roleHeader` covered.

---

### 20. `pom.xml`: explicit `jackson-databind` in `<dependencies>`
**Labels:** `build`, `hygiene`  
**Estimate:** 0.5h

**Description:**
`jackson-databind` is only in `<dependencyManagement>`. Add it explicitly to `<dependencies>` to avoid version drift.

**Tasks:**
- Add `<dependency>` for `jackson-databind` with version `${jackson.version}`.
- `mvn dependency:tree` should show no version drift.

**Acceptance criteria:**
- Version is pinned.

---

### 21. `chat.html`: set `lang="en"`
**Labels:** `hygiene`, `i18n`  
**Estimate:** 0.5h

**Description:**
`chat.html` declares `<html lang="ru">`, but UI strings are in English. Change to `lang="en"` (or add i18n later).

**Tasks:**
- Replace `lang="ru"` with `lang="en"`.

**Acceptance criteria:**
- `chat.html` has `lang="en"`.

---

### 22. `README.md`: fix markdown in "Downloading models"
**Labels:** `docs`, `hygiene`  
**Estimate:** 0.5h

**Description:**
The "Downloading models" section has broken markdown — heading and code fence are not aligned.

**Tasks:**
- Fix heading levels.
- Fix code fences.
- Run `markdownlint` (or `npx markdownlint-cli README.md`).

**Acceptance criteria:**
- `markdownlint` passes (or no warnings in that section).