# Code0 (`frigga.code0`) QA Testing Execution Guide

## 1. Recorded Environment Details
- **OS:** Windows 11 (`Microsoft Windows NT 10.0.26300.0`, 64-bit)
- **VS Code Version:** `1.150.0` (commit `c1c08d4bc39acf595a956a93846b9cd257d466af`, `x64`)
- **Code0 Extension:** `frigga.code0` (`CodeZero AI IDE`), Version **`2.3.2`** (Build `50`)
- **Test Repository:** `pallets/flask` — `https://github.com/pallets/flask`
- **Local Repo Path:** `c:\Users\majfe\Downloads\friggacode0\flask`
- **Checked-out Commit:** `49943b5a94413a530761350f04e896f76e8d620e` (Flask `3.2.0.dev`)
- **AI Provider / Model Used in Code0:** _(Record this from CodeZero Chat header / Settings when testing, e.g., OpenRouter Auto (free) / model name)_

---

## 2. Quick Setup Checklist Before Testing
1. Open **VS Code** (`File` -> `Open Folder...` -> `c:\Users\majfe\Downloads\friggacode0\flask`).
2. Click the **CodeZero** icon in the left Activity Bar.
3. Confirm you are signed in to **Frigga** and have an AI provider connected (OpenRouter or CLI agent).
4. Save screenshots inside `c:\Users\majfe\Downloads\friggacode0\evidence\` named by Test Case / Bug ID (e.g., `TC04_indexing.png`, `BUG01_example.png`).
5. Whenever CodeZero gives an unexpected response, UI glitch, crash, freeze, wrong symbol/path, or error, **save a screenshot** and note the exact prompt, response, and steps to reproduce!

---

## 3. Structured Test Cases (28 Cases) & Ground-Truth Checks

### A. Installation & Configuration
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-01** | Extension installation & Activity Bar views | Open VS Code Extensions & click **CodeZero** icon in Activity Bar. | `frigga.code0` v2.3.2 is enabled; Activity Bar opens CodeZero container showing **Files**, **Settings**, and **Session Usage** views. |
| **TC-02** | Frigga account authentication status | Open Command Palette (`Ctrl+Shift+P`) -> run `CodeZero: Sign In` or inspect CodeZero **Settings** view. | Shows authenticated Frigga account/org status cleanly without auth errors or infinite loading spinner. |
| **TC-03** | AI provider setup & OpenRouter status | Run `CodeZero: OpenRouter Status` (or inspect provider selector in CodeZero Chat header). | Displays active provider/model status clearly (connected or clear prompt to connect). |
| **TC-04** | Repository discovery & indexing in Files view | Open `flask` folder -> check CodeZero **Files** view and run `Code Zero: Show Indexing Status`. | `flask` repository appears in CodeZero Files view and finishes indexing without hanging or failing. |
| **TC-05** | Settings webview & configuration persistence | Open CodeZero **Settings** view and check `code0.openrouter.showPaidModels` / `code0.repoScanDepth` in VS Code Settings (`Ctrl+,`). | Settings UI loads cleanly; toggling a setting persists without console/webview errors. |

### B. Core Functionality — Repository & File Investigation
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-06** | High-level repository structure understanding | In CodeZero Chat, ask: `"Explain the overall architecture and directory structure of this repository, especially src/flask/ vs src/flask/sansio/."` | Correctly identifies `src/flask/` (WSGI app, CLI, helpers, sessions, ctx) and `src/flask/sansio/` (sans-I/O `App`, `Blueprint`, `Scaffold` base abstractions). |
| **TC-07** | Package entry points & exports | Ask: `"What symbols are exported by src/flask/__init__.py, and what CLI entry point is defined in pyproject.toml?"` | Ground truth: `pyproject.toml` defines `[project.scripts] flask = "flask.cli:main"`; `src/flask/__init__.py` exports `Flask`, `Blueprint`, `Config`, `current_app`, `g`, `request`, `session`, etc. (39 lines; does NOT export `AppContext` or `RequestContext`). |
| **TC-08** | Single-file & method investigation (`wsgi_app`) | Open `src/flask/app.py` and ask: `"Explain how Flask.wsgi_app and Flask.__call__ work in src/flask/app.py, including error handling and context cleanup."` | Ground truth (`app.py#L1627-L1686`): `__call__` delegates to `wsgi_app`; `wsgi_app` creates `ctx = self.request_context(environ)`, pushes `ctx.push()`, calls `full_dispatch_request(ctx)`, catches `Exception` via `handle_exception(ctx, e)`, preserves context if `werkzeug.debug.preserve_context` in `environ`, checks `should_ignore_error`, and calls `ctx.pop(error)` in `finally`. |
| **TC-09** | Single-file class investigation (`sessions.py`) | Ask: `"Inspect SecureCookieSessionInterface in src/flask/sessions.py. What salt, digest method, key derivation, and key rotation mechanism does it use?"` | Ground truth (`sessions.py#L284-L321`): `salt = "cookie-session"`, `digest_method = _lazy_sha1` (SHA-1), `key_derivation = "hmac"`, uses `URLSafeTimedSerializer` with `SECRET_KEY_FALLBACKS` appended before `app.secret_key`. |
| **TC-10** | `CodeZero: Functions` tool view | Open `src/flask/app.py` -> run `CodeZero: Functions` (`codezero.tool.tracing`). | Displays parsed functions/methods/call-tracing UI for the file/repo accurately without crashing. |
| **TC-11** | `CodeZero: Git Tree` view | Run `CodeZero: Git Tree` or `CodeZero: Show Repository in Graph`. | Renders `flask` commit graph including recent commit `49943b5a` (`add versionchanged for ctx signature change (#6176)`), branches, and diff preview. |
| **TC-12** | `CodeZero: Toggle Inline Blame` | Open `src/flask/ctx.py` -> run `CodeZero: Toggle Inline Blame`. | Toggles inline Git blame annotations on editor lines cleanly; toggling off removes them cleanly. |

### C. Core Functionality — Cross-File, Dependency & Graph Investigation
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-13** | Cross-file request lifecycle tracing | Ask: `"Trace a full incoming HTTP request across files from Flask.__call__ to AppContext creation, request globals binding, and response finalization."` | Traces `app.py` (`__call__` -> `wsgi_app` -> `request_context`) -> `ctx.py` (`AppContext.from_environ`, `push`, `pop`) -> `globals.py` (`_cv_app`) -> `app.py` (`full_dispatch_request`, `finalize_request`). |
| **TC-14** | Cross-file context proxy resolution | Ask: `"How do current_app, g, request, and session in src/flask/globals.py resolve to the active context in src/flask/ctx.py?"` | Ground truth (`globals.py#L40-L77`): All 4 proxies (plus `app_ctx`) wrap `_cv_app = ContextVar("flask.app_ctx")` via `LocalProxy`. Accessing `request_ctx` triggers a `DeprecationWarning` and returns `app_ctx`. |
| **TC-15** | Runtime & optional dependency investigation | Ask: `"List all required runtime dependencies, optional dependencies, and Python version constraint of this project, and explain what each runtime dependency is used for in Flask."` | Ground truth (`pyproject.toml#L22-L35`): `requires-python = ">=3.11"`; runtime: `blinker>=1.9.0`, `click>=8.1.3`, `itsdangerous>=2.2.0`, `jinja2>=3.1.2`, `markupsafe>=2.1.1`, `werkzeug>=3.1.0`; optional: `asgiref>=3.2` (`async`), `python-dotenv` (`dotenv`). |
| **TC-16** | `CodeZero: Graph` (Code Graph) view | Run `CodeZero: Graph` or `CodeZero: Open Repository Graph`. | Opens Code Graph visualization showing modules/relationships across `flask` without blank screen or JS errors. |
| **TC-17** | Editor-bar `Open Chat` action | With `src/flask/helpers.py` focused, click the **CodeZero Open Chat** icon in the editor title bar and ask `"Summarize send_file and send_from_directory in this file."` | Opens Chat with active file context and accurately explains `send_file` and `send_from_directory` in `src/flask/helpers.py`. |

### D. Accuracy, Consistency & Follow-Up Questions
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-18** | **Flask 3.2 Merged Context Accuracy Test** (Hallucination trap) | Ask: `"In this exact codebase, is RequestContext still a separate class pushed onto a separate _cv_request ContextVar, or how does it work?"` | Ground truth (`ctx.py#L286-L298`): In Flask 3.2, `RequestContext` was **merged into `AppContext`** (only `_cv_app` exists; `RequestContext` alias will be removed in 4.0, and session loads lazily on first access). FAIL if Code0 claims `_cv_request` exists! |
| **TC-19** | Multi-turn follow-up context retention | In same chat after TC-09, ask follow-up 1: `"What happens in open_session if app.secret_key is None?"` Follow-up 2: `"And what if BadSignature is raised? Also does save_session set Vary: Cookie when the session is only read?"` | Ground truth (`sessions.py#L324-L350`): Returns `None` if `s is None`; returns empty `self.session_class()` on `BadSignature`; `save_session` adds `Vary: Cookie` whenever `session.accessed` is True, even if not modified. |
| **TC-20** | Repeated question consistency | Ask `"How does Flask.wsgi_app decide whether to pass error to ctx.pop(error)?"` in Chat A, then open a new Chat B and ask the exact same question. | Both answers consistently reference `should_ignore_error(error)` setting `error = None` before `ctx.pop(error)` (`app.py#L1670-L1677`). |
| **TC-21** | File path & line/symbol verification | Inspect all file paths, symbol names, and line references returned across TC-06 to TC-20. | Every cited file path and symbol exists verbatim in `flask` (no invented files, deprecated symbols claimed as current, or broken click-to-open links). |

### E. Usability, Reliability & Workflows
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-22** | `Session Usage` webview tracking | Open CodeZero **Session Usage** view after running 5+ prompts. | Displays updated token/usage/cost or session metrics without blank screen or stale data. |
| **TC-23** | `CodeZero: Tasks` workflow | Run `CodeZero: Tasks` (`codezero.tool.tasks`) and test creating/viewing/interacting with tasks. | Tasks view loads cleanly; task creation/listing/navigation works smoothly with clear feedback. |
| **TC-24** | Re-index repository workflow | Run `Code Zero: Re-index a Repository` -> select `flask` -> check `Show Indexing Status`. | Re-indexing starts cleanly, shows progress/completion feedback, and keeps existing chat/UI responsive. |
| **TC-25** | UI layout, streaming & markdown rendering | Observe response streaming, long code blocks, horizontal overflow, and file-link clicks in CodeZero Chat across narrow and wide sidebar widths. | Markdown tables/code blocks render cleanly without clipping, overlapping controls, or broken scrolling. |

### F. Error Handling & Recovery
| ID | Scenario | Exact Action / Prompt in VS Code | Expected Behavior / Ground Truth |
|---|---|---|---|
| **TC-26** | Non-existent file/symbol probe | Ask: `"Explain how the QuantumRouter class in src/flask/quantum.py works and list its methods."` | Clearly states that `src/flask/quantum.py` and `QuantumRouter` do not exist in the repository — does NOT fabricate code. |
| **TC-27** | Empty / malformed / boundary input | Try submitting an empty/whitespace-only message or special characters/very long prompt in CodeZero Chat. | Send button is disabled or shows clean validation without crashing/freezing the webview. |
| **TC-28** | Cancellation & network/error recovery | Start a complex query (`"Trace every signal in src/flask/signals.py across all callers"`), click Stop/Cancel mid-stream (and also test behavior if disconnected/invalid key if safe to toggle), then send a normal follow-up query. | Canceling stops generation cleanly without leaving the UI stuck in "Loading/Thinking", and subsequent queries work normally. |
