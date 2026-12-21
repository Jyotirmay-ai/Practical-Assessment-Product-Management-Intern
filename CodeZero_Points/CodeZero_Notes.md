# CodeZero (Code0) Exploration & Execution Notes

**Target Repo:** `github.com/assafelovic/gpt-researcher` (`our test repo`)  
**Editor:** VS Code Insiders + `frigga.code0` (v2.3.5)

---


## Phase 0: Environment Setup

- **Screenshot:** `Code0_Screenshots/00_setup_indexing.png`
- **Load / Indexing Time:** Felt snappy overall; took about **20–30 seconds** to load and turn on for `gpt-researcher`.
- **Agent / Provider Setup:** Used standalone **Code-Zero** agent connected to **OpenRouter** (`NVIDIA: Nemotron 3.5 Lightning`).
- **Onboarding Friction / Notes:**
  - OAuth login worked without manually copy-pasting an API key, **but** required leaving VS Code to go to an external website (OpenRouter) to log in.
  - A Confusing quota/tier message by OpenRouter: OpenRouter dashboard showed `unlimited` / `BYOK` on the OAuth key, while VS Code showed a toast saying `OpenRouter connected. Free tier. 11 of 50 free-model requests used...` which makes it unclear how many tokens we actually have left.

---


## Phase 1: Guided Exploration & 5 Usage Reflections

### Task 1: Cold-Start Architecture Onboarding
- **Screenshots:** `Code0_Screenshots/01_code_graph_overview.png` & `Code0_Screenshots/01b_code_graph_frontend_island.png`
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

#### Competitive Benchmark: CodeZero Graph vs. Graphify (`github.com/Graphify-Labs/graphify`)
- **Why compare:** Both tools build codebase knowledge graphs to help developers and AI coding agents navigate large repositories without hitting context/token limits.
- **Where Graphify is stronger:**
  1. **Multimodal & Config Ingestion:** Graphify parses code (Tree-sitter) plus docs, Markdown, SQL schemas, and configs into one graph; CodeZero relied on static imports only, leaving `/frontend` disconnected from `/backend` (`no service-to-service edges found`).
  2. **Readable Onboarding Output (`GRAPH_REPORT`):** Graphify generates a readable architecture summary alongside its interactive graph (`graph.html`), whereas CodeZero's Graph left ~82/94 nodes unlabeled, overlapped central labels, and placed `/frontend` off-screen below the initial viewport.
  3. **Direct Agent Graph Queries:** Graphify exposes `/graphify query`, `path`, and `explain` via MCP/skills for AI coding agents (Claude Code, Cursor, Copilot) to trace paths and save tokens, rather than serving only as a visual canvas.
- **PM Opportunity for CodeZero:** Combine CodeZero's `Verify inferred edges` capability with Graphify-style auto-generated module summaries, auto-fit viewport framing, and cross-protocol (HTTP/WebSocket/config) edge extraction.

---

### Task 2: End-to-End Feature Mapping (Core Research Pipeline)
- **Screenshot:** `Code0_Screenshots/02_feature_mapping_research.png`
- **What I noticed (in plain words):**
  - When I opened the **Functions** tab and clicked **Research agent core**, it did a nice job showing which files connect to each other—from entry files like `cli.py` and `chat.py` all the way to `agent.py`, `research.py`, `report_generation.py`, and `context_manager.py`.
  - **What felt like an issue:** Even though the tab is called **Functions**, it only showed **file names**, not the actual functions inside `agent.py`. Also, names like `__init__.py` and `retriever.py` showed up 3 times each without folder paths, so I couldn't tell which one was which.
  - When we checked `gpt_researcher/agent.py` manually, I saw that the real flow is `GPTResearcher.__init__()` (which loads `Config` and picks search engines dynamically via `get_retrievers()`) → `conduct_research()` (async) → `write_report()` (async). Static import lines in CodeZero can't really show that step-by-step order or what gets loaded dynamically from config.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `GPTResearcher` → `conduct_research()` → `write_report()` | Grouped `Research agent core` and showed the file-to-file flow from entry points (`cli.py`, `chat.py`) to `agent.py`, `report_generation.py`, and `context_manager.py`. | Checked `gpt_researcher/agent.py`: `__init__()` loads `Config(config_path)` and `get_retrievers()` dynamically; `conduct_research()` and `write_report()` are `async` methods calling `choose_agent()`, `ResearchConductor`, and `ReportGenerator`. | The `Functions` tab only shows **files**, not actual **methods/order**; duplicate names (`__init__.py` ×3, `retriever.py` ×3) have no folder paths; and it misses `async` flow and dynamic config-based loading.

---

### Task 3: Cross-Layer Tracing (FastAPI Backend + WebSockets)
- **Screenshots:** `Code0_Screenshots/03_cross_layer_websocket.png` & `Code0_Screenshots/03b_functions_backend_bug.png`
- **What I noticed (in plain words):**
  - First I checked the **Functions** tab for `/backend`, and I noticed 3 big issues right away:
    1. At the top, it labeled this Python **FastAPI** repo as **`50 FEATURES · EXPRESS/FASTIFY`** (which are Node.js frameworks, not Python!).
    2. Several groups failed to get a name and showed **`Could not name this — OpenRouter`**, because CodeZero depends on external LLM calls just to name feature groups.
    3. Under `ENTRY` points, it listed `README.md` and `logging_config.py` (which aren't web entry points) and listed `main.py` twice.
  - Because **Functions** didn't show the actual WebSocket events, I asked **CodeZero Chat** instead. Chat did a really good job explaining the main flow (in **56s, 43k tokens, 12 tools**) from the frontend (`useWebSocket.ts`) → `app.py` (`/ws`) → `websocket_manager.py` → `server_utils.py`, plus the REST endpoint `POST /report/`.
  - **Could a new developer safely add a new WebSocket event using only CodeZero?** Not completely. When I checked `backend/server/server_utils.py` (which acts like the traffic cop for WebSocket messages), I saw it also handles incoming `chat` and `human_feedback` commands, sends `"type": "chat"` and `"type": "event"` messages, and has a `running_task` lock so two jobs don't collide. CodeZero Chat missed those, so you still need to read `server_utils.py` manually before changing WebSocket events.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `/backend` WebSocket/REST request & streaming | **Chat** clearly traced the main flow: `useWebSocket.ts` → `/ws` (`app.py`) → `WebSocketManager` → `server_utils.py` → `CustomLogsHandler`, and `POST /report/` (`BackgroundTasks`). | Checked `backend/server/app.py`, `websocket_manager.py`, and `server_utils.py`: confirmed the main flow, and also found `human_feedback` & `chat` commands, `"type": "chat"` / `"type": "event"` messages, and the `running_task` lock. | `Functions` tab mislabeled Python FastAPI as `EXPRESS/FASTIFY`, failed to name groups (`Could not name this — OpenRouter`), and listed `README.md` as an `ENTRY` point; Chat took 56s / 43k tokens and still missed `chat`, `human_feedback`, `"type": "event"`, and the `running_task` lock.

---

### Task 4: Impact Analysis / Blast Radius Check
- **Screenshot:** `Code0_Screenshots/04_impact_analysis.png`
- **What I noticed (in plain words):**
  - CodeZero doesn't have a dedicated one-click **Impact Analysis** button in the UI, so I had to ask **CodeZero Chat** to check what breaks if `get_retrievers()` or `Config` changes.
  - **Big cost & quota issue:** That single question took **1m 6s, 66k tokens, and 13 tool calls**, which burned multiple OpenRouter requests at once and pushed my free account to **`40 of 50 free-model requests used today`**. On a free OpenRouter tier (50 requests/day), doing deep repo checks through Chat eats up your daily limit really fast.
  - Chat gave a very clean-looking table and even suggested safe ways to edit the code, **but** when we checked the actual repo with a manual search, some counts and claims were off:
    - For `get_retrievers()`, CodeZero said **12 test files**, while manual search found **9 `.py` files total** (6 test files + 3 core files).
    - For `Config`, manual search found **36 `.py` files**. CodeZero caught `agent.py`, `multi_agents`, `backend/chat/chat.py`, and ~20+ test files, **but** it wrote `"evals/ — no direct calls"` when **3 files in `/evals`** actually use `Config`, and it also missed `main.py` and 4 internal files (`image_generator.py`, `modelslab_image_generator.py`, `retrievers/mcp/retriever.py`, `nodriver_scraper.py`).

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Check downstream impact of changing `get_retrievers()` or `Config` | **Chat** listed affected files across `agent.py`, `multi_agents`, `backend/chat/chat.py`, and `/tests`, and suggested safe change strategies. | Ran a repo-wide search: `get_retrievers` is in **9 `.py` files** (6 tests + 3 core); `Config` is in **36 `.py` files**, including **3 files in `/evals`**, `main.py`, and 4 internal `gpt_researcher` files. | No built-in local Impact Analysis button—running it in Chat took **1m 6s / 66k tokens / 13 tools** and pushed me to **40/50** daily free requests; Chat also overcounted `get_retrievers` tests (12 vs. 6) and wrongly said `/evals` had no direct `Config` calls.

---

### Task 5: Git Tree & Development Workflow
- **Screenshot:** `Code0_Screenshots/05_git_tree_workflow.png`
- **What I noticed (in plain words):**
  - **What worked well:** The left **BRANCHES (73)** sidebar neatly grouped remote branches into folders (`feature (24)`, `docs (6)`, `fix (2)`, etc.), and clicking any commit showed a clean right-hand summary (e.g., `Commit c938322e` changing `multi_agents/agents/editor.py` `+1 -1`, or `a6a60ba3` changing `report_generation.py` and `test_subtopic_custom_prompt.py`).
  - **What felt broken / annoying:**
    1. **Text overlapping the graph lines:** Because `gpt-researcher` has 73 branches, the middle graph expanded into 25+ parallel colored vertical lines, and the timestamps/authors/hashes (`5d ago  Assaf Elovic  9392ff7`) literally rendered **on top of the colored lines**, making them hard to read.
    2. **Commit messages missing from the main list:** Even when I scrolled to the right, the `COMMIT MESSAGE` column didn't actually show the commit messages—only time, author, and hash. To read a commit message, I had to click each commit one by one and look at the bottom-right box.
    3. **Redundant with VS Code + terminal:** Running `git log -n 10 --stat` in the terminal immediately showed all commit messages, PR numbers, and changed files in one glance without horizontal scrolling.

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Inspect recent commits & module clusters vs. `git log -n 10 --stat` | Grouped 73 branches into folders (`feature`, `docs`, `fix`) and showed clean per-commit file diffs on click (`c938322e`, `a6a60ba3`). | Ran `git log -n 10 --stat` in `our test repo`: confirmed recent PR merges (`#2511`, `#2513`, `#2512`, `#2520`, `#2496`) and exact file stats (`report_generation.py`, `test_subtopic_custom_prompt.py`). | 25+ parallel branch lines overlapped with timestamps/authors/hashes; `COMMIT MESSAGE` column didn't display commit messages inline (had to click each commit individually); felt redundant compared to `git log -n 10 --stat` and VS Code's built-in Git view.

---

## Phase 2: 10+ Improvement Opportunities & Prioritization

All 10 opportunities below come directly from the 24 real friction points logged in `CodeZero_Points/friction_logs.md` (scored `1 = Low` to `5 = High`).

| # | Opportunity / Feature Idea | Actual Problem It Solves | Impact (1–5) | Feasibility (1–5) | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **One-Click Local Blast Radius + Request Warning** | In Task 4, CodeZero had no local impact button, so Chat took `1m 6s`, `66k` tokens, and `13` tools—jumping me to `40/50` free requests, overcounting tests (`12` vs `6`), and missing 3 `/evals` files. | 5 | 4 | **P0** |
| 2 | **Auto-Fit Graph + Frontend-Backend Links & Summary** | In Task 1 & 3 (and comparing with Graphify), `/frontend` loaded off-screen as an isolated island with `0` edges to `/backend`, ~82/94 nodes had no labels, and there was no simple folder summary. | 5 | 3 | **P0** |
| 3 | **Show Actual Functions & Async Order (Not Just Filenames)** | In Task 2 & 3, the `Functions` tab only showed filenames (`__init__.py` ×3, `retriever.py` ×3 with no folder paths), missed `async` order (`conduct_research` → `write_report`), and missed the `running_task` lock in `server_utils.py`. | 4 | 3 | **P0** |
| 4 | **Let AI Agents Query the Graph Directly (Save Tokens)** | In Task 3 & 4 (inspired by Graphify), Chat burned `43k–66k` tokens reading raw files instead of asking the graph for exact paths and dependencies. | 5 | 3 | **P1** |
| 5 | **Fix Wrong Framework Labels & Offline Group Naming** | In Task 3, `Functions` called this Python FastAPI repo `EXPRESS/FASTIFY` and showed `Could not name this — OpenRouter` whenever OpenRouter throttled. | 4 | 4 | **P1** |
| 6 | **Track Dynamic Config & Env-Var Imports** | In Task 2 & 4, `get_retrievers()` and `Config` load providers at runtime, which static import arrows miss completely. | 4 | 2 | **P1** |
| 7 | **Show Commit Messages Inline & Clean Up Git Tree Lanes** | In Task 5, 73 branches created 25+ colored lines that overlapped author/hash text, and the `COMMIT MESSAGE` column didn't actually show commit messages inline. | 3 | 4 | **P1** |
| 8 | **Clearer OpenRouter Quota & Login Flow** | In Phase 0 & Task 4, OAuth forced me to leave VS Code to log in, and OpenRouter's `unlimited` / `BYOK` label clashed with VS Code's `11/50` and `40/50` warnings. | 3 | 4 | **P2** |
| 9 | **Fix Graph Search Bar & Missing Legend Folders** | In Task 1, a `Search commit messages...` bar sat above the Code Graph, and `/tests` and `/mcp-server` were missing from the folder legend. | 3 | 5 | **P2** |
| 10 | **Publish CodeZero to Open VSX (for VS Code Forks)** | In Phase 0, Antigravity IDE couldn't find `frigga.code0` in its extension store (`Extension 'frigga.code0' not found`), forcing a manual `.vsix` install. | 3 | 5 | **P2** |

### My Top 3 Picks for Phase 3
1. **#1 — One-Click Local Blast Radius + Request Warning** *(Strongest pick for my #1 PRD)*
2. **#2 — Auto-Fit Graph + Frontend-Backend Links & Summary** *(Inspired by Graphify)*
3. **#3 — Show Actual Functions & Async Order (Not Just Filenames)**










