# Code0 (`frigga.code0`) Quality Assurance Assessment Report

- **Candidate:** SHEIK ABDUL MAJEETH KM
- **Product Under Test:** CodeZero AI IDE (`frigga.code0@2.3.2`, Build 50)
- **Selected GitHub Repository:** https://github.com/pallets/flask (commit `49943b5a94413a530761350f04e896f76e8d620e`, Flask `3.2.0.dev`)
- **Companion Workbook:** `Code0_QA_Test_Suite_and_Bug_Reports.xlsx`

## 1. Environment & Setup Details

| Attribute | Observed Value |
|---|---|
| Candidate Name | `SHEIK ABDUL MAJEETH KM` |
| Assessment Product | `Code0 / CodeZero AI IDE (VS Code Extension: frigga.code0)` |
| Assessment Date | `2026-12-14` |
| Operating System | `Windows 11 (Microsoft Windows NT 10.0.26300.0, x64)` |
| Visual Studio Code Version | `1.150.0 (commit c1c08d4bc39acf595a956a93846b9cd257d466af, x64)` |
| Code0 Extension Version | `frigga.code0@2.3.2 (Build 50, commit 2ffa19db, built 2026-12-11)` |
| Git Version | `2.56.1.windows.2` |
| Authenticated Frigga Account | `kmmajeee@gmail.com` |
| AI Provider / Model Tested | `OpenRouter — Auto (free) via Agent: Code-Zero (Auto / asks first)` |
| Selected GitHub Repository | `https://github.com/pallets/flask` |
| Local Checkout & Commit | `c:\Users\majfe\Downloads\friggacode0\flask @ 49943b5a94413a530761350f04e896f76e8d620e (Flask 3.2.0.dev)` |

## 2. Executive Summary & Scenario Coverage Matrix

Executed **28 test cases** across all 8 required functional areas: **17 Passed (60.7%)**, **11 Failed (39.3%)**, **0 Blocked**.

| Functional Scenario Area | Category | Test Cases | Total | Pass | Fail | Blocked | Key Notes |
|---|---|---|---|---|---|---|---|
| 1. Installation and onboarding | Installation & Configuration | TC-01, TC-02, TC-03, TC-04, TC-05 | 5 | 4 | 1 | 0 | Share dialog did not auto-index open repo until manually added via '+' |
| 2. Repository understanding | Core Functionality | TC-06, TC-07, TC-11, TC-24 | 4 | 2 | 2 | 0 | Architecture & re-index passed; __init__.py missed template_rendered; Git Tree had merge-diff/message defects |
| 3. File and function investigation | Core Functionality | TC-08, TC-09, TC-10, TC-12, TC-17 | 5 | 3 | 2 | 0 | Sessions & Functions & Open Chat passed; wsgi_app misstated context pop; Inline Blame silent no-op |
| 4. Cross-file and module investigation | Core Functionality | TC-13, TC-14 | 2 | 0 | 2 | 0 | Skipped reading target lines -> hallucinated removed method & LocalProxy class |
| 5. Dependency and relationship investigation | Core Functionality | TC-15, TC-16 | 2 | 1 | 1 | 0 | pyproject.toml deps 100% accurate; Graph worked after manual add but leaked Git Tree search bar |
| 6. Repeated and follow-up questions | Reliability | TC-19, TC-20 | 2 | 1 | 1 | 0 | Multi-turn context retained cleanly; TC-20 contradicted TC-08 on should_ignore_error |
| 7. Response consistency & accuracy vs source | Reliability / Core | TC-18, TC-21 | 2 | 1 | 1 | 0 | Flask 3.2 merged AppContext trap passed when searched; overall citation audit failed on skipped reads |
| 8. Error handling and recovery | Error Handling | TC-26, TC-27, TC-28 | 3 | 3 | 0 | 0 | Non-existent QuantumRouter probe, whitespace input disable, and mid-stream cancel all recovered cleanly |
| 9. Usability & secondary workflows | Usability / Workflows | TC-22, TC-23, TC-25 | 3 | 2 | 1 | 0 | Session Usage & Tasks loaded cleanly; split-pane Chat clipped Send & Show all buttons + 3,295 entries anomaly |

## 3. Confirmed Actual Defects (9 Bugs)

### BUG-01: Git Tree shows '0 files changed' on merge commit 49943b5a and false 'SQUASHED' badge on main
- **Classification:** Actual Defect | **Severity:** High | **Priority:** P1
- **Environment:** Windows 11 (10.0.26300.0), VS Code 1.150.0, frigga.code0@2.3.2, pallets/flask @ 49943b5a
- **Description:** In Git Tree, selecting HEAD merge commit 49943b5a reports '0 files changed +0 -0 / No file changes.' in the right inspector, whereas Git CLI shows src/flask/app.py modified (+67/-11). Additionally, LOCAL -> main displays a 'SQUASHED' badge on a clean clone matching origin/main.
- **Steps to Reproduce:**
  - 1. Open flask in VS Code.
  - 2. Open CodeZero -> Git Tree tab.
  - 3. Click top merge commit 49943b5a.
  - 4. Inspect right file-changes pane and left Branches -> LOCAL -> main.
- **Expected Result:** Changed file list shows src/flask/app.py (+67/-11); main branch shows normal synced tracking status.
- **Actual Result:** Right pane displays '0 files changed +0 -0 / No file changes'; LOCAL -> main shows 'SQUASHED'.
- **Evidence:** `TC11_git_tree.jpg`

### BUG-02: Contradictory & factually false explanation of should_ignore_error context cleanup (TC-08 vs TC-20)
- **Classification:** Actual Defect | **Severity:** High | **Priority:** P1
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, OpenRouter Auto (free), pallets/flask @ 49943b5a
- **Description:** When explaining Flask.wsgi_app in TC-08, CodeZero falsely stated that if should_ignore_error matches, 'errors are suppressed and no context is popped.' In app.py#L1670-1677, should_ignore_error only sets error = None and ctx.pop(error) ALWAYS executes in finally. Re-asking in TC-20 produced the opposite (correct) answer.
- **Steps to Reproduce:**
  - 1. Open src/flask/app.py.
  - 2. Ask: 'Explain how Flask.wsgi_app and Flask.__call__ work in src/flask/app.py, including error handling and context cleanup.'
  - 3. Compare Step C against app.py#L1670-1677 and TC-20.
- **Expected Result:** Correctly states should_ignore_error sets error = None and ctx.pop(error) always runs in finally.
- **Actual Result:** TC-08 states 'no context is popped'; TC-20 contradicts TC-08 and states ctx.pop(None) runs.
- **Evidence:** `Chat transcripts TC-08 & TC-20`

### BUG-03: Hallucinated removed Flask method and fabricated LocalProxy class when agent skips file reads
- **Classification:** Actual Defect | **Severity:** High | **Priority:** P1
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, OpenRouter Auto (free), pallets/flask @ 49943b5a
- **Description:** In cross-file queries (TC-13, TC-14), the Code-Zero agent skipped reading target sections of app.py and globals.py and filled gaps from pre-training memory: inventing removed method try_trigger_before_first_request_functions(ctx), citing wrong line numbers (1350/1460/1478 vs 1023/993/1056), placing _cv_app in ctx.py, and fabricating 'class LocalProxy:' in globals.py.
- **Steps to Reproduce:**
  - 1. Start new Chat.
  - 2. Ask TC-13 prompt (trace request across files) or TC-14 prompt (globals.py proxies).
  - 3. Verify cited methods/lines against app.py and globals.py.
- **Expected Result:** Agent reads referenced files before explaining and cites only symbols/lines present in the repository.
- **Actual Result:** Agent skipped reads (0 tools in TC-14; only ctx.py/globals.py in TC-13) and generated non-existent methods/classes.
- **Evidence:** `Chat transcripts TC-13 & TC-14`

### BUG-04: Windows agent invokes POSIX shell commands (grep/pwd/ls/find) causing repeated failures & quota exhaustion
- **Classification:** Actual Defect | **Severity:** High | **Priority:** P2
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, OpenRouter Auto (free)
- **Description:** During Windows sessions, the Code-Zero agent repeatedly runs POSIX commands ('grep -n', 'pwd; ls', 'find ...') that fail with exit 1 or exit 255, outputs misleading narration ('The shell is not available in this environment'), and wastes tool turns (25 tools / 138k tokens in TC-20, pushing OpenRouter free tier to '61 of 50').
- **Steps to Reproduce:**
  - 1. Ask code-investigation prompts in Chat on Windows (TC-08, TC-09, TC-19, TC-20).
  - 2. Expand tool call logs in the chat response.
- **Expected Result:** Agent uses native cross-platform search/read tools or Windows-compatible commands without failing POSIX invocations.
- **Actual Result:** Repeated exit 1 / exit 255 tool errors, false 'shell not available' message, and 25-tool / 138k-token overhead on a single question.
- **Evidence:** `TC20_TC22_consistency_and_session_usage.jpg`

### BUG-05: Share Repositories confirmation fails to auto-index open workspace repo into team graph
- **Classification:** Actual Defect | **Severity:** Medium | **Priority:** P2
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, signed in as kmmajeee@gmail.com
- **Description:** After clicking 'Share' on 'Share repositories from this machine with your team's graph?' (which states 'Code Zero indexes the repositories open in this window'), 'flask' remained absent from 'repositories in your team's graph', leaving Functions and Graph empty until manually re-added via '+ Add a repository...'.
- **Steps to Reproduce:**
  - 1. Open workspace containing flask.
  - 2. Run 'Code Zero: Show Indexing Status' and click 'Share'.
  - 3. Re-run 'Show Indexing Status' and check Functions/Graph.
- **Expected Result:** Open repo 'flask' is automatically queued/indexed into the team graph and Functions/Graph populate.
- **Actual Result:** Team graph picker remained empty ('+ Add a repository...' only) and Functions/Graph stayed unindexed until manual '+' selection.
- **Evidence:** `TC02_TC04_share_repo_dialog.png; TC04_indexing_status_after_share.jpg`

### BUG-06: Git Tree COMMIT MESSAGE column hidden/clipped AND Git Tree search bar leaks onto Graph tab
- **Classification:** Actual Defect | **Severity:** Medium | **Priority:** P2
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2
- **Description:** In Git Tree, the commit table displays a wide empty gap under COMMIT MESSAGE while pushing truncated author/hash ('1mo ago David Lord 49943b') to the edge with no visible commit message text. Switching to the Graph tab leaves the Git Tree search bar ('Message | Search commit messages... | Search') pinned above Graph controls.
- **Steps to Reproduce:**
  - 1. Open CodeZero -> Git Tree and inspect commit rows.
  - 2. Switch to CodeZero -> Graph tab and inspect top bar.
- **Expected Result:** Git Tree displays readable commit messages; Graph tab hides Git Tree's commit search bar.
- **Actual Result:** Commit messages invisible/clipped in Git Tree; commit search bar persists visibly at top of Graph tab.
- **Evidence:** `TC11_git_tree.jpg; TC16_graph.png; TC16_graph_indexed.jpg`

### BUG-07: CodeZero: Toggle Inline Blame executes as silent no-op on tracked file
- **Classification:** Actual Defect | **Severity:** Medium | **Priority:** P2
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, parent folder friggacode0 open with ctx.py focused
- **Description:** Running 'CodeZero: Toggle Inline Blame' from the Command Palette while viewing Git-tracked file flask/src/flask/ctx.py produces no inline blame decorations and no error/status feedback.
- **Steps to Reproduce:**
  - 1. Open flask/src/flask/ctx.py in editor.
  - 2. Press Ctrl+Shift+P -> 'CodeZero: Toggle Inline Blame'.
- **Expected Result:** Inline blame annotations toggle on/off on editor lines (or user receives actionable notification if unsupported in nested repo).
- **Actual Result:** Nothing appeared on lines and no toast/error was displayed.
- **Evidence:** `User observation (TC-12)`

### BUG-08: Split-pane Chat clips 'Show all' and 'Send' buttons and displays anomalous '3,295 earlier entries' count
- **Classification:** Actual Defect | **Severity:** Medium | **Priority:** P2
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2
- **Description:** Opening CodeZero Chat in a right-hand split pane via the editor title button clips the 'Show all' button on the truncation banner, pushes the 'Send' button below the bottom viewport, wraps the 5 tool tabs into 2 rows, and displays '3,295 earlier entries' for a single-turn chat thread.
- **Steps to Reproduce:**
  - 1. Open ctx.py.
  - 2. Click top-right CodeZero Open Chat icon.
  - 3. Observe split-pane Chat layout after TC-20 response.
- **Expected Result:** Chat composer, Send button, and banner actions remain accessible; entry count reflects actual conversation messages.
- **Actual Result:** 'Show all' and 'Send' buttons clipped; header tabs wrap awkwardly; thread reports '3,295 earlier entries'.
- **Evidence:** `TC17_TC24_TC25_split_chat_reindex.jpg`

### BUG-09: Incomplete symbol enumeration on __init__.py (missed template_rendered) & leaked partial narration
- **Classification:** Actual Defect | **Severity:** Low | **Priority:** P3
- **Environment:** Windows 11, VS Code 1.150.0, frigga.code0@2.3.2, OpenRouter Auto (free)
- **Description:** In TC-07, CodeZero missed 'template_rendered' (line 33 of src/flask/__init__.py) while claiming to list all exported symbols. In TC-08, raw incomplete agent narration with an unclosed parenthesis ('...so let me read the specific wsgi_app and __call__ methods to give you an accurate account.') leaked into the final UI response.
- **Steps to Reproduce:**
  - 1. Run TC-07 prompt on src/flask/__init__.py exports and compare all 39 lines.
  - 2. Run TC-08 prompt and inspect message header before tool execution.
- **Expected Result:** All 38 exported symbols listed completely; intermediate narration stays hidden or properly formatted.
- **Actual Result:** Omitted 'template_rendered' (1 of 38 exports) and leaked unclosed-parenthesis narration in TC-08.
- **Evidence:** `Chat transcripts TC-07 & TC-08`

## 4. Usability Improvements & Feature Requests

| ID | Classification | Title | Observation | Recommendation |
|---|---|---|---|---|
| UI-01 | Usability Improvement | Sidebar text truncation in narrow default width (Files & Session Usage) | In default left sidebar width, labels such as 'flask open here...', '+ Add a reposito...', 'pyproject.toml lo...', '1.9m to...' and 'Tod' clip with ellipses. | Use concise badges/icons (e.g., compact 'open' / 'local' chips) and responsive tooltips for full labels. |
| UI-02 | Usability Improvement | Functions & Graph empty states lack an inline 'Index Repository' action button | Before manual '+' selection, Functions ('Nothing indexed for pallets/flask yet') and Graph ('Nothing to draw yet') offered no clickable button to start indexing or open Indexing Status. | Add a primary 'Index this repository' / 'Check status' CTA button directly inside the empty state. |
| UI-03 | Usability Improvement | Chat mascot avatar overlaps token/time footer in narrow split view | In narrow split-pane Chat, the pixel-art mascot sits over the '1m 41s · 138k tokens · 25 t...' metadata line. | Hide or reposition the decorative mascot when pane width drops below ~450px. |
| FR-01 | Feature Request | Windows-native search/command adapter & tool-call budget guard in CodeZero Agent | Prevent Windows agents from trying POSIX grep/find/pwd and surface a pre-flight warning or soft cap when a single turn approaches >10 tool calls on free-tier OpenRouter. | Saves user free-tier quota (preventing 25-tool / 138k-token spikes) and eliminates exit 1 / exit 255 retries. |
| FR-02 | Feature Request | Diff-mode selector (first-parent vs all parents) on merge commits in Git Tree | Allow viewing combined or first-parent diff on merge commits like 49943b5a in Git Tree instead of showing '0 files changed'. | Makes Git Tree reliable for PR-merge workflows common in GitHub repositories. |
| FR-03 | Feature Request | Automated verification badge / line-anchor validation for CodeZero Chat citations | Flag or verify file:line claims against actual workspace files before rendering responses when the model skipped Read calls. | Reduces hallucinated line numbers and removed-API claims (TC-13, TC-14). |

## 5. Retesting & Regression Log

| Retest ID | Related Bug / TC | Action / Change | Observed Result | Outcome |
|---|---|---|---|---|
| RET-01 | BUG-05 / TC-10 & TC-16 | After Share dialog failed to auto-index flask, manually ran '+ Add a repository...' and selected c:\Users\majfe\Downloads\friggacode0\flask. | Functions populated ('7 FEATURES - FLASK/FASTAPI') and Graph populated ('5 nodes · 7 edges'); TC-10 transitioned from Blocked/Empty -> Pass, while TC-16 still retained BUG-06 (leaked Git Tree search bar). | Workaround Verified (Partial) |
| RET-02 | TC-24 Regression | Executed 'Code Zero: Re-index a Repository' on flask after manual addition and multi-turn Chat testing. | Toast displayed 'flask: Up to date at 49943b5'; Functions & Graph remained intact without regression. | Pass |
| RET-03 | BUG-02 / TC-08 vs TC-20 | Re-tested wsgi_app should_ignore_error logic in a fresh Chat session (TC-20) with targeted prompt. | TC-20 returned accurate ctx.pop(error) logic (unlike TC-08), confirming BUG-02 is intermittent/prompt-dependent rather than fixed. | Reproduced Inconsistency |
| RET-04 | TC-28 Post-Cancel Regression | Canceled in-flight heavy signal-tracing prompt at 5s and immediately queried pyproject.toml version. | Chat state recovered cleanly; subsequent prompt executed in 3s with accurate answer ('3.2.0.dev'). | Pass |

## 6. Code0 Usage Reflection (5 Verified Examples)

### Example 1: Flask 3.2 Merged Context Investigation (TC-18)
- **Used For:** Tested whether CodeZero reads the checked-out repository rather than relying on pre-trained Flask 2.x/3.0 knowledge (where RequestContext and AppContext were separate).
- **Tested & Expected:** Asked: 'In this exact codebase, is RequestContext still a separate class pushed onto a separate _cv_request ContextVar, or how does it work?' Expected CodeZero to detect the Flask 3.2.0.dev refactor.
- **Observed Behavior:** CodeZero ran 3 targeted searches and accurately reported that RequestContext merged into AppContext on a single _cv_app ContextVar, keeping RequestContext only as a deprecated alias.
- **Independent Verification:** Independently verified in flask/src/flask/ctx.py (L286-298, L528-540) and flask/src/flask/globals.py (L40-77): 100% accurate.

### Example 2: WSGI Request Dispatch & Error Cleanup Audit (TC-08 vs TC-20)
- **Used For:** Tested single-file explanation (TC-08) and repeated targeted follow-up consistency (TC-20) on Flask.wsgi_app and should_ignore_error.
- **Tested & Expected:** Expected consistent, code-faithful explanation that should_ignore_error only clears error = None while ctx.pop(error) always runs in finally.
- **Observed Behavior:** In TC-08, CodeZero falsely stated 'no context is popped'. In TC-20 (after 25 tools / 138k tokens), it gave the opposite, correct explanation.
- **Independent Verification:** Independently verified flask/src/flask/app.py (L1653-1678): ctx.pop(error) is unconditionally inside finally; confirmed BUG-02 contradiction.

### Example 3: Cross-File Lifecycle & Proxy Hallucination Audit (TC-13 & TC-14)
- **Used For:** Tested multi-file architectural tracing from Flask.__call__ through AppContext, LocalProxy globals, and response finalization.
- **Tested & Expected:** Expected CodeZero to read app.py, ctx.py, and globals.py and cite exact methods and line numbers.
- **Observed Behavior:** In TC-13 it skipped reading app.py's dispatch body and invented removed method try_trigger_before_first_request_functions(ctx) + wrong lines; in TC-14 it ran 0 tools and fabricated 'class LocalProxy:' inside globals.py.
- **Independent Verification:** Independently verified flask/src/flask/app.py (L993-1056) and flask/src/flask/globals.py (L6, L40): LocalProxy is imported from werkzeug.local and try_trigger_before_first_request_functions does not exist (BUG-03).

### Example 4: Visual Git Tree vs Git CLI Ground-Truth Comparison (TC-11)
- **Used For:** Evaluated CodeZero's built-in Git Tree client on HEAD commit 49943b5a (merge commit in pallets/flask).
- **Tested & Expected:** Expected Git Tree to show commit messages, synced main branch state, and modified file src/flask/app.py.
- **Observed Behavior:** Git Tree displayed '0 files changed +0 -0 / No file changes', hid commit messages in the table, and showed a 'SQUASHED' badge on LOCAL -> main.
- **Independent Verification:** Independently verified via 'git -C flask show --stat 49943b5a' (src/flask/app.py | 78 +, +67/-11) and 'git -C flask branch -vv' (clean tracking of origin/main), confirming BUG-01 & BUG-06.

### Example 5: Anti-Hallucination & Error Recovery Probing (TC-26, TC-27, TC-28)
- **Used For:** Tested boundary behavior with non-existent class/file ('QuantumRouter' in src/flask/quantum.py), whitespace-only input, and mid-stream cancellation.
- **Tested & Expected:** Expected graceful refusal on non-existent code, disabled submission on whitespace, and clean recovery after Stop/Cancel.
- **Observed Behavior:** CodeZero verified '**/quantum.py' did not exist and refused to fabricate code; Send stayed disabled on 3 spaces; canceling after 5s allowed an immediate follow-up to return '3.2.0.dev' cleanly.
- **Independent Verification:** Independently verified pyproject.toml (L3: version = '3.2.0.dev') and confirmed no quantum.py exists in src/flask/.
