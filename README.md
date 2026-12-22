# Practical-Assessment-Product-Management-Intern

Product Exploration & Execution workspace for evaluating **Code0 (`frigga.code0`)** on `github.com/assafelovic/gpt-researcher`.

## Environment
- **Target Repo:** `github.com/assafelovic/gpt-researcher` (`our test repo`)
- **Editor & Extension:** VS Code Insiders + `frigga.code0` (v2.3.5)

---

## Phase 0: Environment Setup

- **Load / Indexing Time:** Felt snappy overall; took about **20–30 seconds** to load and turn on for `gpt-researcher`.
- **Agent / Provider Setup:** Standalone **Code-Zero** agent connected to **OpenRouter** (`NVIDIA: Nemotron 3.5 Lightning`).
- **Onboarding Friction / Notes:**
  - OAuth login worked without manually copy-pasting an API key, **but** required leaving VS Code to go to an external website (OpenRouter) to log in.
  - Confusing quota/tier messaging by OpenRouter: OpenRouter dashboard showed `unlimited` / `BYOK` on the OAuth key, while VS Code showed a toast saying `OpenRouter connected. Free tier. 11 of 50 free-model requests used...`, making it unclear how many requests/tokens remain.

![Phase 0 Setup & Indexing](Code0_Screenshots/00_setup_indexing.png)

---

## Phase 1: Guided Exploration & 5 Usage Reflections

### Task 1: Cold-Start Architecture Onboarding
- **(a) What Code0 got right:**
  - Color-coded top-level modules (`gpt_researcher` in teal, `multi_agents` in purple, `backend` in green, `frontend` in pink, `evals` in yellow, `deep_agents` in orange) and accurately showed Python dependency direction (`multi_agents` and `backend` pointing into `gpt_researcher`).
  - Clearly surfaced core engine hubs by connection size (`retrievers` fanning out to 20+ integrations, `actions`, `scraper`, `gpt_researcher/config`, `gpt_researcher/utils`) and frontend clusters (`ResearchBlocks`, `components`, `(gr)/_components`).
- **(b) Cluttered / confusing nodes or missing modules:**
  - **Off-screen framing:** `/frontend` (pink) loaded completely **below the initial viewport**, making it look missing until manually dragged into view.
  - **Disconnected frontend:** `/frontend` appears as an isolated island with **0 edges** to `/backend` (`no service-to-service edges found`, since HTTP/WebSocket calls aren't static imports).
  - `/tests` and `/mcp-server` exist in the repo but are missing from the top-level folder legend, and `36 unconnected hidden` nodes are suppressed.
  - Only ~12 of 94 nodes are labeled, central labels (`gpt_researcher/utils`, `skills`, `context`) overlap, and a `Search commit messages...` bar sits above the Code Graph.
- **(c) One feature idea to make cold-start onboarding faster:**
  - **Auto-Fit Viewport + Cross-Protocol Edge Overlay:** Auto-zoom to fit all clusters (including `/frontend`) on initial load, detect HTTP/WebSocket bridges between `/frontend` and `/backend`, and show a 1-line module role summary on hover/click.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Understand repo structure (`/gpt_researcher`, `/backend`, `/multi_agents`, `/frontend`) | Visualized Python import dependencies across `gpt_researcher`, `multi_agents`, `backend`, `evals`, and `deep_agents`, plus `/frontend` UI clusters (`ResearchBlocks`, `components`). | Checked Explorer folder tree and `README.md`: repo also includes `/mcp-server` and `/tests`, and `/frontend` (Next.js) communicates with `/backend` (FastAPI) over HTTP/WebSockets. | `/frontend` loaded off-screen below the initial viewport and appeared as a disconnected island with 0 edges to `/backend` (`no service-to-service edges found`); `/tests` & `/mcp-server` are missing from the legend; most of the 94 nodes lack labels and center labels overlap. |

![Task 1 Code Graph Overview](Code0_Screenshots/01_code_graph_overview.png)
![Task 1 Code Graph Frontend Island](Code0_Screenshots/01b_code_graph_frontend_island.png)

#### Competitive Benchmark: CodeZero Graph vs. Graphify (`github.com/Graphify-Labs/graphify`)
- **Why compare:** Both tools build codebase knowledge graphs to help developers and AI coding agents navigate large repositories without hitting context/token limits.
- **Where Graphify is stronger:**
  1. **Multimodal & Config Ingestion:** Graphify parses code (Tree-sitter) plus docs, Markdown, SQL schemas, and configs into one graph; CodeZero relied on static imports only, leaving `/frontend` disconnected from `/backend` (`no service-to-service edges found`).
  2. **Readable Onboarding Output (`GRAPH_REPORT`):** Graphify generates a readable architecture summary alongside its interactive graph (`graph.html`), whereas CodeZero's Graph left ~82/94 nodes unlabeled, overlapped central labels, and placed `/frontend` off-screen below the initial viewport.
  3. **Direct Agent Graph Queries:** Graphify exposes `/graphify query`, `path`, and `explain` via MCP/skills for AI coding agents (Claude Code, Cursor, Copilot) to trace paths and save tokens, rather than serving only as a visual canvas.
- **PM Opportunity for CodeZero:** Combine CodeZero's `Verify inferred edges` capability with Graphify-style auto-generated module summaries, auto-fit viewport framing, and cross-protocol (HTTP/WebSocket/config) edge extraction.

---

### Task 2: End-to-End Feature Mapping (Core Research Pipeline)
- **Scope note:** Tested CodeZero's **`Functions`** tab directly (without spending Chat tokens) to evaluate its visual feature-mapping view.
- When opening the **Functions** tab and clicking **Research agent core**, CodeZero showed file-to-file connections from entry points (`cli.py`, `chat.py`) to `agent.py`, `research.py`, `report_generation.py`, and `context_manager.py`.
- **Friction:** Even though the tab is called **Functions**, it only showed **file names**, not the actual methods (`__init__()` → `conduct_research()` → `write_report()`). Repeated filenames like `__init__.py` (×3) and `retriever.py` (×3) had no folder paths, and static imports missed `async` execution order and dynamic config loading (`get_retrievers()`).

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `GPTResearcher` → `conduct_research()` → `write_report()` | Grouped `Research agent core` and showed the file-to-file flow from entry points (`cli.py`, `chat.py`) to `agent.py`, `report_generation.py`, and `context_manager.py`. | Checked `gpt_researcher/agent.py`: `__init__()` loads `Config(config_path)` and `get_retrievers()` dynamically; `conduct_research()` and `write_report()` are `async` methods calling `choose_agent()`, `ResearchConductor`, and `ReportGenerator`. | The `Functions` tab only shows **files**, not actual **methods/order**; duplicate names (`__init__.py` ×3, `retriever.py` ×3) have no folder paths; and it misses `async` flow and dynamic config-based loading. |

![Task 2 Feature Mapping](Code0_Screenshots/02_feature_mapping_research.png)

---

### Task 3: Cross-Layer Tracing (FastAPI Backend + WebSockets)
- In the **Functions** tab for `/backend`, CodeZero mislabeled this Python **FastAPI** repo as **`50 FEATURES · EXPRESS/FASTIFY`** (Node.js frameworks), failed to name several groups (`Could not name this — OpenRouter`), and listed `README.md` and `logging_config.py` as `ENTRY` points.
- Using **CodeZero Chat** (`56s · 43k tokens · 12 tools`) traced the main `/ws` flow (`useWebSocket.ts` → `app.py` → `websocket_manager.py` → `server_utils.py`) and `POST /report/`, **but** missed incoming `chat` and `human_feedback` commands, outgoing `"type": "chat"` / `"type": "event"` messages, and the `running_task` lock in `server_utils.py`.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `/backend` WebSocket/REST request & streaming | **Chat** clearly traced the main flow: `useWebSocket.ts` → `/ws` (`app.py`) → `WebSocketManager` → `server_utils.py` → `CustomLogsHandler`, and `POST /report/` (`BackgroundTasks`). | Checked `backend/server/app.py`, `websocket_manager.py`, and `server_utils.py`: confirmed the main flow, and also found `human_feedback` & `chat` commands, `"type": "chat"` / `"type": "event"` messages, and the `running_task` lock. | `Functions` tab mislabeled Python FastAPI as `EXPRESS/FASTIFY`, failed to name groups (`Could not name this — OpenRouter`), and listed `README.md` as an `ENTRY` point; Chat took 56s / 43k tokens and still missed `chat`, `human_feedback`, `"type": "event"`, and the `running_task` lock. |

![Task 3 WebSocket Cross-Layer Trace](Code0_Screenshots/03_cross_layer_websocket.png)
![Task 3 Functions Backend Bugs](Code0_Screenshots/03b_functions_backend_bug.png)

---

### Task 4: Impact Analysis / Blast Radius Check
- CodeZero lacks a dedicated one-click **Impact Analysis** button in the UI, so running the check in **Chat** took **1m 6s, 66k tokens, and 13 tool calls**—burning multiple OpenRouter requests at once and pushing the free account to **`40 of 50 free-model requests used today`**.
- Manual repo-wide search found `get_retrievers` in **9 `.py` files** (**6** test files + **3** core, vs. CodeZero's claim of **12** test files) and `Config` in **36 `.py` files** (**8** Core App: 7 in `gpt_researcher` + `main.py`, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals—including 3 `/evals` files where CodeZero claimed `"evals/ — no direct calls"`).

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Check downstream impact of changing `get_retrievers()` or `Config` | **Chat** listed affected files across `agent.py`, `multi_agents`, `backend/chat/chat.py`, and `/tests`, and suggested safe change strategies. | Ran a repo-wide search: `get_retrievers` is in **9 `.py` files** (6 tests + 3 core); `Config` is in **36 `.py` files** (8 Core App, 1 Backend, 3 Multi-Agents, 21 Tests, 3 Evals), including `main.py` and 4 internal `gpt_researcher` files. | No built-in local Impact Check button—running it in Chat took **1m 6s / 66k tokens / 13 tools** and pushed me to **40/50** daily free requests; Chat also overcounted `get_retrievers` tests (12 claimed vs. 6 actual / 9 `.py` files total) and wrongly said `/evals` had no direct `Config` calls. |

![Task 4 Impact Analysis Summary](Code0_Screenshots/04_impact_analysis.png)
![Task 4 Impact Analysis Details](Code0_Screenshots/04b_impact_analysis_details.png)

---

### Task 5: Git Tree & Development Workflow
- **What worked well:** Grouped 73 remote branches into folders (`feature`, `docs`, `fix`) and showed clean per-commit file stats on click (`c938322e`, `a6a60ba3`).
- **Friction:** With 73 branches, 25+ parallel colored lines overlapped timestamps/authors/hashes, and the `COMMIT MESSAGE` column didn't display commit messages inline—making `git log -n 10 --stat` faster and clearer.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Inspect recent commits & module clusters vs. `git log -n 10 --stat` | Grouped 73 branches into folders (`feature`, `docs`, `fix`) and showed clean per-commit file diffs on click (`c938322e`, `a6a60ba3`). | Ran `git log -n 10 --stat` in `our test repo`: confirmed recent PR merges (`#2511`, `#2513`, `#2512`, `#2520`, `#2496`) and exact file stats (`report_generation.py`, `test_subtopic_custom_prompt.py`). | 25+ parallel branch lines overlapped with timestamps/authors/hashes; `COMMIT MESSAGE` column didn't display commit messages inline (had to click each commit individually); felt redundant compared to `git log -n 10 --stat` and VS Code's built-in Git view. |

![Task 5 Git Tree Workflow](Code0_Screenshots/05_git_tree_workflow.png)

---

## Phase 2: 10+ Improvement Opportunities & Prioritization

All 10 ideas below come directly from the 24 real issues logged in [friction_logs.md](CodeZero_Points/friction_logs.md) (scored `1 = Low` to `5 = High`).

| # | Opportunity / Feature Idea | Actual Problem It Solves | Impact (1–5) | Feasibility (1–5) | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Free Local Impact Check + Chat Warning** | In Task 4, CodeZero had no local impact button, so Chat took `1m 6s`, `66k` tokens, and `13` tools—jumping me to `40/50` free requests, overcounting tests (`12` claimed vs. `6` actual / `9` `.py` files total), and missing 3 `/evals` files. | 5 | 4 | **P0** |
| 2 | **Auto-Fit Graph + Frontend-Backend Links & Summary** | In Task 1 & 3 (and comparing with Graphify), `/frontend` loaded off-screen as an isolated island with `0` edges to `/backend`, ~82/94 nodes had no labels, and there was no simple folder summary. | 5 | 3 | **P0** |
| 3 | **Show Actual Functions & Async Order (Not Just Filenames)** | In Task 2 & 3, the `Functions` tab only showed filenames (`__init__.py` ×3, `retriever.py` ×3 with no folder paths), missed `async` order (`conduct_research` → `write_report`), and missed the `running_task` lock in `server_utils.py`. | 4 | 3 | **P0** |
| 4 | **Let AI Agents Query the Graph Directly (Save Tokens)** | In Task 3 & 4 (inspired by Graphify), Chat burned `43k–66k` tokens reading raw files instead of asking the graph for exact paths and dependencies. | 5 | 3 | **P1** |
| 5 | **Fix Wrong Framework Labels & Offline Group Naming** | In Task 3, `Functions` called this Python FastAPI repo `EXPRESS/FASTIFY` and showed `Could not name this — OpenRouter` whenever OpenRouter throttled. | 4 | 4 | **P1** |
| 6 | **Track Dynamic Config & Env-Var Imports** | In Task 2 & 4, `get_retrievers()` and `Config` load providers at runtime, which static import arrows miss completely. | 4 | 2 | **P1** |
| 7 | **Show Commit Messages Inline & Clean Up Git Tree Lanes** | In Task 5, 73 branches created 25+ colored lines that overlapped author/hash text, and the `COMMIT MESSAGE` column didn't actually show commit messages inline. | 3 | 4 | **P1** |
| 8 | **Clearer OpenRouter Quota & Login Flow** | In Phase 0 & Task 4, OAuth forced me to leave VS Code to log in, and OpenRouter's `unlimited` / `BYOK` label clashed with VS Code's `11/50` and `40/50` warnings. | 3 | 4 | **P2** |
| 9 | **Fix Graph Search Bar & Missing Legend Folders** | In Task 1, a `Search commit messages...` bar sat above the Code Graph, and `/tests` and `/mcp-server` were missing from the folder legend. | 3 | 5 | **P2** |
| 10 | **Publish CodeZero to Open VSX (for VS Code Forks)** | In Phase 0, Antigravity IDE couldn't find `frigga.code0` in its extension store (`Extension 'frigga.code0' not found`), forcing a manual `.vsix` install. | 3 | 5 | **P2** |

### Selected Top 3 for Phase 3 Proposals
1. **#1 — Free Local Impact Check + Chat Warning** *(Strongest pick for #1 PRD; labelled "Local Blast Radius" in the earlier matrix sketch)*
2. **#2 — Auto-Fit Graph + Frontend-Backend Links & Summary** *(Inspired by Graphify)*
3. **#3 — Show Actual Functions & Async Order (Not Just Filenames)**

![Phase 2 Impact vs Feasibility Matrix](Code0_Screenshots/06_prioritization_matrix.png)

---

## Phase 3: Three Feature Proposals

### Proposal #1: Free Local Impact Check + Chat Warning *(Selected for #1 PRD)*
- **Problem:** Checking what breaks for `get_retrievers()` or `Config` in Chat took **1m 6s / 66k tokens / 13 tools**, pushed OpenRouter free tier to **40/50**, overcounted tests (`12` claimed vs. `6` actual / `9` `.py` files total), and missed **3 `/evals` files**, `main.py`, and 4 internal callers out of **36** `Config` files (**8** Core App, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals).
- **Solution:** A local, 0-token **Check Impact** button (AST + quote-based test symbol scan) returning exact grouped callers in `< 2s`, paired with a **Chat Warning** (`~8–12 requests`) and a 1-click **"Send list to Chat"** handoff.

### Proposal #2: Auto-Fit Graph + Frontend-Backend Links & Summary *(Inspired by Graphify)*
- **Problem:** `/frontend` loaded off-screen as an isolated island with `0` edges to `/backend` (`no service-to-service edges found`), ~82/94 nodes lacked labels, `/tests` & `/mcp-server` were missing from the legend, and there was no plain-English folder summary.
- **Solution:** Auto-fit viewport on open, detect HTTP/WebSocket route bridges (`app.py` ↔ `useWebSocket.ts`) tagged as `INFERRED`, declutter labels by zoom level, and add cached `GRAPH_REPORT`-style folder summary cards.

### Proposal #3: Show Actual Functions & Async Order (Not Just Filenames)
- **Problem:** `Functions` tab only showed filenames (with `__init__.py` ×3 and `retriever.py` ×3 lacking paths), missed `async` execution order (`conduct_research` → `write_report`) and `server_utils.py` locks, mislabeled Python FastAPI as `EXPRESS/FASTIFY`, and showed `Could not name this — OpenRouter`.
- **Solution:** Click-to-expand method chains with `1→2→3` and `async`/`dynamic` badges, short parent paths on duplicate filenames, deterministic framework detection from `pyproject.toml`/decorators, and offline naming fallbacks.

*(Full 6-section proposals are in [CodeZero_Notes.md](CodeZero_Points/CodeZero_Notes.md).)*

---

## Phase 4: Complete PRD — Free Local Impact Check + Chat Warning
- **Full PRD:** [PRD_Local_Impact_Check.md](CodeZero_Points/PRD_Local_Impact_Check.md) *(covers Sections 4.1–4.7: problem & goals, 2 personas + 6 user stories, P0/P1 requirements, 6–8 week roadmap, North Star + safety metrics, and `Given / When / Then` acceptance criteria).*
- **Key Impact:** Turns a **66s / 66k-token / 13-tool** Chat scan (that missed 3 `/evals` files) into an exact **< 2s / 0-token** local check across all **36** `Config` files (**8** Core App, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals)—plus a Chat warning card and 1-click file-list handoff.

![Phase 4 User Flow Diagram](Code0_Screenshots/07_user_flow.png)
![Phase 4 Wireframe UI Mockups](Code0_Screenshots/08_wireframe_ui.png)

---

## Phase 5: Final Packaging, Rubric Audit & Submission
- _Next up._
