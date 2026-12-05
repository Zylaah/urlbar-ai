# URL Bar LLM — project context

Zen Browser / Sine mod that puts an LLM chat in the urlbar. Type `/provider` (e.g. `/mistral`, `/openai`, `/openrouter`, `/gemini`, `/ollama`), press Tab, type a message, press Enter. The reply streams into the suggestions dropdown.

This is **Firefox chrome** (`chrome://browser/content/browser.xhtml`), not a web page. There is no ES `import`. Scripts are classic IIFEs, registered in `theme.json`, hanging factories on `window`.

Homepage: https://github.com/Zylaah/urlbar-ai

## Runtime

- **Sine** (Zen marketplace) loads every path in `theme.json` `scripts` with `include: chrome://browser/content/browser.xhtml` and explicit `loadOrder`.
- Settings UI is **Sine** `about:preferences`, not Zen marketplace menulists. Sine hbox IDs replace dots with hyphens (`#extension-urlbar-llm-mistral-model` contains a `menulist`).
- **fx-autoconfig** can import only `urlbar-llm.uc.js`. The orchestrator then `loadSubScript`s `modules/urlbar-llm/*.uc.js` if those globals are missing.
- Duplicate-load guard: `window.__urlbarLlmBundleExecuted`.
- Debug logs: `extension.urlbar-llm.debug = true` → `console.log("[URLBar LLM]", ...)`.

## Layout

```
urlbar-llm.uc.js              orchestrator (loadOrder 11)
urlbar-llm.css
theme.json
preferences.json
Readability.js                Mozilla Readability (page extract)
vendors/                      marked, DOMPurify, highlight.js
modules/urlbar-llm/
  urlbar-llm-prefs.uc.js      constants, CONFIG, getPref/loadConfig
  urlbar-llm-store.uc.js      createStore() — one mutable state bag
  urlbar-llm-http.uc.js       retry, non-streaming chat, SSE stream
  urlbar-llm-history-store.uc.js  IndexedDB sessions
  urlbar-llm-markdown.uc.js   vendors, markdown, conversation DOM
  urlbar-llm-session.uc.js    stash/restore/save, compression
  urlbar-llm-search.uc.js     classifier, DDG/Ollama search, citations
  urlbar-llm-models.uc.js     live model catalogs for Sine dropdowns
  urlbar-llm-history-ui.uc.js urlbar history picker
  urlbar-llm-app.uc.js        activate/keys/send
```

Vendor paths are resolved from the **mod root** (`…/content/`), not from `modules/urlbar-llm/` (`resolveModRoot()` walks up past `/modules/urlbar-llm/`).

## Orchestration

Leaf files attach `window.urlbarLlmX = { create(deps) }` (prefs/store are slightly different: prefs assigns immediately, store exposes `createStore`).

The orchestrator waits ~2s (40×50ms) for those globals, then:

```js
const state = window.urlbarLlmStore.createStore();
const api = {};
const deps = { prefs, state, api };
Object.assign(api, window.urlbarLlmHttp.create(deps));
// …historyStore, markdown, session, search, models, historyUi, app
api.init();
```

`deps.api` is filled incrementally. Cross-module calls use `api.fn()` at **call time**, not create time. Do not destructure `api.putSession` at the top of `create()` if that module is registered later.

### Shared state (do not alias)

Mutable fields live on the store object. Writes must be `state.conversationHistory = []`. A local `let conversationHistory` or `const { conversationHistory } = state` will **not** write back.

Important fields: `isLLMMode`, `currentProvider`, `conversationHistory`, `liveConversationsByProvider`, `conversationContainer`, `currentSessionId`, `deletedSessionIds`, `llmStream`, `currentSearchSources`.

## User flow

1. Input matches `/(\w+)` and `CONFIG.providers[key]` exists → Tab activates LLM mode (provider pill on `#urlbar-label-box`).
2. Enter → `sendToLLM`: optional web search, context compression, `streamResponse` into the conversation container under `.urlbarView-results`.
3. Follow-ups stay in-memory per provider (`liveConversationsByProvider`) across deactivate/reactivate.
4. Alt+ArrowUp opens the history picker. Empty history / deleted current session calls `exitToEmptyLlmConversation` (must also `discardLiveConversation` so stash does not resurrect the thread).
5. Outside click / urlbar close deactivates and `maybeSaveConversationToHistory`.

## Providers

Keys in `CONFIG.providers`: `mistral`, `openai`, `openrouter`, `ollama`, `gemini`. Slash command is the key (`/openrouter`).

| Key | Chat API | Models list | Notes |
|---|---|---|---|
| mistral / openai | OpenAI-style `/v1/chat/completions` | `GET …/models` | Bearer key |
| openrouter | same, `https://openrouter.ai/api/v1/chat/completions` | `GET …/v1/models` | extraHeaders `HTTP-Referer` + `X-Title`; `max_completion_tokens` + optional `reasoning.exclude` on short calls |
| gemini | OpenAI-compat `generativelanguage.googleapis.com/v1beta/openai/` | OpenAI-compat then native `v1beta/models` | API key as query `key=` |
| ollama | native `/api/chat` (not OpenAI) | `/api/tags` | no API key; `ollama-base-url` pref |

`loadConfig()` copies `extension.urlbar-llm.{key}-api-key` and `{key}-model` onto `CONFIG.providers[key]`. Ollama skips the key pref.

Adding a provider: `CONFIG.providers`, `preferences.json` (key + model dropdown), `PROVIDER_MODEL_PREFS` in models, CSS `[llm-provider="…"]` pill/glow, and `extraHeaders` / URL quirks in http if needed. Activation is `CONFIG.providers[slashKey]` — no extra key-handler list.

## Web search

Not a native provider tool. The mod searches, fetches pages, injects XML-ish sources into the prompt, then streams the answer with citation markers.

Pipeline in `sendToLLM` / `urlbar-llm-search.uc.js`:

1. `queryNeedsWebSearchLLM` — short classifier (`SEARCH` / `ANSWER`). Lookup heuristics (`who is`, `qui est`, …) force search. **Empty or unparseable classifier → search** (OpenRouter reasoning models often leave `message.content` empty if `max_tokens` is tiny).
2. `generateWebSearchQueryLLM` then `searchWeb`.
3. Search backend is `extension.urlbar-llm.web-search-provider`: `tavily` (default) calls `POST https://api.tavily.com/search` with `extension.urlbar-llm.tavily-web-search-api-key` (`search_depth: basic`, 1 credit). `ollama` calls `https://ollama.com/api/web_search` with `extension.urlbar-llm.ollama-web-search-api-key`. HTTP 402 on Ollama means that key has no credits. Tavily excerpts are used as page text. Ollama results still fetch the page (Ollama web fetch, then Readability). The chat provider does not choose the search backend.
4. `formatSearchResultsForLLM` + favicon citation pills.

`completeChatNonStreaming` must read `content`, array parts, and `reasoning` / `reasoning_content`. Classifier/query-gen pass `disableReasoning: true` on OpenRouter.

Prefs: `extension.urlbar-llm.web-search-enabled`, `extension.urlbar-llm.web-search-provider` (`tavily` or `ollama`), plus the matching API key.

## History

IndexedDB `urlbar-llm-history` / store `sessions`. Legacy JSON file `urlbar-llm-history.json` in the profile is migrated once.

- Title: first user message, trimmed, stored cap **120** chars (`HISTORY_MAX_TITLE_LENGTH`). Urlbar row shows the full stored title (overflow via CSS `min-width: 0` on `[data-llm-history-row]`).
- Delete must: IndexedDB `deleteSessionById`, `deletedSessionIds.add`, `discardLiveConversation` if the deleted id is current or stashed. Otherwise reopening LLM mode restores the deleted chat.
- `maybeSave` / restore must not write ids in `deletedSessionIds`.

## Settings / model dropdowns

Live lists via **XMLHttpRequest** (not `fetch`) so they work in the preferences document. Watch `#sineModsList`, `#sineInstalledGroup`, `about:preferences`. Find the menulist by:

- `#extension-urlbar-llm-{provider}-model` (dots → hyphens)
- `[tooltiptext="extension.urlbar-llm.{provider}-model"]`
- Zen id `{pref}-popup-menulist`

Static `preferences.json` options are fallback until the API list arrives. Match `providerKeyFromPrefName` with **longest key first** (`openrouter` vs `openai`).

## Conventions

- No ES modules. New files: IIFE, `location.href` guard, UserScript header `@include main`, `@ignorecache`, `@loadOrder`, plus `theme.json` `scripts` entry.
- Cross-module functions go on the `api` bag; prefs (`getPref`, `log`, `LIMITS`, `CONFIG`) are destructured from `deps.prefs`.
- Chrome-only APIs: `Components.classes`, `document.createXULElement`, `gURLBar`, `gBrowser.addTab` with `scriptSecurityManager.getSystemPrincipal()`.
- Do not close the urlbar while selecting text or clicking citation links (`suppressNativeBlur` / `isClickingLink` / `isSelectingInContainer`).
- Keep module count small (current split is intentional; do not explode into Tidy-Downloads-scale files).
