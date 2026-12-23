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
  - Confusing quota/tier message by OpenRouter: OpenRouter dashboard showed `unlimited` / `BYOK` on the OAuth key, while VS Code showed a toast saying `OpenRouter connected. Free tier. 11 of 50 free-model requests used...` which makes it unclear how many requests/tokens we actually have left.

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
- **Scope note:** Tested CodeZero's **`Functions`** tab here (without spending Chat tokens) to evaluate the visual feature-mapping view directly.
- **What I noticed (in plain words):**
  - When I opened the **Functions** tab and clicked **Research agent core**, it did a nice job showing which files connect to each other—from entry files like `cli.py` and `chat.py` all the way to `agent.py`, `research.py`, `report_generation.py`, and `context_manager.py`.
  - **What felt like an issue:** Even though the tab is called **Functions**, it only showed **file names**, not the actual functions inside `agent.py`. Also, names like `__init__.py` and `retriever.py` showed up 3 times each without folder paths, so I couldn't tell which one was which.
  - When I checked `gpt_researcher/agent.py` manually, I saw that the real flow is `GPTResearcher.__init__()` (which loads `Config` and picks search engines dynamically via `get_retrievers()`) → `conduct_research()` (async) → `write_report()` (async). Static import lines in CodeZero can't really show that step-by-step order or what gets loaded dynamically from config.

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
- **Screenshots:** `Code0_Screenshots/04_impact_analysis.png` & `Code0_Screenshots/04b_impact_analysis_details.png`
- **What I noticed (in plain words):**
  - CodeZero doesn't have a dedicated one-click **Impact Analysis** button in the UI, so I had to ask **CodeZero Chat** to check what breaks if `get_retrievers()` or `Config` changes.
  - **Big cost & quota issue:** That single question took **1m 6s, 66k tokens, and 13 tool calls**, which burned multiple OpenRouter requests at once and pushed my free account to **`40 of 50 free-model requests used today`**. On a free OpenRouter tier (50 requests/day), doing deep repo checks through Chat eats up your daily limit really fast.
  - Chat gave a very clean-looking table and even suggested safe ways to edit the code, **but** when I checked the actual repo with a manual search, some counts and claims were off:
    - For `get_retrievers()`, CodeZero claimed **12 test files**, while manual search found **6 test files (9 `.py` files total)** (6 tests + 3 core files).
    - For `Config`, manual search found **36 `.py` files** (**8** Core App: 7 in `gpt_researcher` + `main.py`, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals). CodeZero caught `agent.py`, `multi_agents`, `backend/chat/chat.py`, and ~20+ test files, **but** it wrote `"evals/ — no direct calls"` when **3 files in `/evals`** actually use `Config`, and it also missed `main.py` and 4 internal files (`image_generator.py`, `modelslab_image_generator.py`, `retrievers/mcp/retriever.py`, `nodriver_scraper.py`).

| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Check what else gets affected by changing `get_retrievers()` or `Config` | **Chat** listed affected files across `agent.py`, `multi_agents`, `backend/chat/chat.py`, and `/tests`, and suggested safe change strategies. | Ran a repo-wide search: `get_retrievers` is in **9 `.py` files** (6 tests + 3 core); `Config` is in **36 `.py` files** (8 Core App, 1 Backend, 3 Multi-Agents, 21 Tests, 3 Evals), including `main.py` and 4 internal `gpt_researcher` files. | No built-in local Impact Check button—running it in Chat took **1m 6s / 66k tokens / 13 tools** and pushed me to **40/50** daily free requests; Chat also overcounted `get_retrievers` tests (12 claimed vs. 6 actual / 9 `.py` files total) and wrongly said `/evals` had no direct `Config` calls. |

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
| Inspect recent commits & module clusters vs. `git log -n 10 --stat` | Grouped 73 branches into folders (`feature`, `docs`, `fix`) and showed clean per-commit file diffs on click (`c938322e`, `a6a60ba3`). | Ran `git log -n 10 --stat` in `gpt-researcher`: confirmed recent PR merges (`#2511`, `#2513`, `#2512`, `#2520`, `#2496`) and exact file stats (`report_generation.py`, `test_subtopic_custom_prompt.py`). | 25+ parallel branch lines overlapped with timestamps/authors/hashes; `COMMIT MESSAGE` column didn't display commit messages inline (had to click each commit individually); felt redundant compared to `git log -n 10 --stat` and VS Code's built-in Git view.

---

## Phase 2: 10+ Improvement Opportunities & Prioritization

### Common headaches in big or unfamiliar codebases
- **Finding your way around on Day 1:** Figuring out how folders, main files, and frontend/backend actually connect without opening 20 files.
- **Following what happens when code runs:** Import arrows miss `async` order, locks, and settings loaded at runtime.
- **Fear of breaking something by mistake:** Editing a shared file without knowing which other files, tests, or evals depend on it.
- **Slow tools & wasted AI limits:** Waiting over a minute—or burning daily free requests—just to answer basic navigation questions.

All 10 opportunities below come directly from the 24 real friction points logged in `CodeZero_Points/friction_logs.md` (scored `1 = Low` to `5 = High`).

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

### My Top 3 Picks for Phase 3
1. **#1 — Free Local Impact Check + Chat Warning** *(Strongest pick for my #1 PRD)*
2. **#2 — Auto-Fit Graph + Frontend-Backend Links & Summary** *(Inspired by Graphify)*
3. **#3 — Show Actual Functions & Async Order (Not Just Filenames)**

**Why I picked these 3 over #4 and #5:** Even though #4 (*Let AI Agents Query the Graph Directly*, 5/3) and #5 (*Fix Wrong Framework Labels*, 4/4) also scored well, **Proposal #1** already covers the main token-saving win from #4 through its 1-click Chat handoff, and **Proposal #3** bundles #5's framework-label and offline-naming fixes right into the `Functions` tab update so I'm not splitting up the same work.

---

## Phase 3: Three Feature Proposals

### Proposal #1: Free Local Impact Check + Chat Warning
1. **Problem Statement:** In **Task 4** (`04_impact_analysis.png`, `04b_impact_analysis_details.png`), I wanted to check a very normal developer question before editing shared code: *"What breaks in `gpt-researcher` if I change `get_retrievers()` or `Config`?"* Because CodeZero doesn't have a built-in Impact Check button anywhere in the sidebar or right-click menu, I had to ask CodeZero Chat. That single question took **1 minute 6 seconds**, burned **66k tokens** across **13 tool calls**, and jumped my free OpenRouter account straight to **`40 of 50 free-model requests used today`** (because multi-tool turns count as several requests at once). Even worse, after spending all that time and quota, Chat still got key facts wrong: it claimed **12 test files** would break for `get_retrievers()` when my manual repo search found **6 test files (9 `.py` files total)** (6 tests + 3 core files), and it wrote `"evals/ — no direct calls"` for `Config` when **3 files in `/evals`** (`evaluate.py`, `run_eval.py`, `benchmark.py`), `main.py`, and 4 internal `gpt_researcher` files actually use `Config` (out of **36 `.py` files** total: 8 Core App, 1 Backend, 3 Multi-Agents, 21 Tests, 3 Evals).
2. **Target Users:**
   - **Developers on free or BYOK tiers (like OpenRouter free tier):** People who have a strict daily request/token budget and can't afford to burn 10+ requests on routine dependency checks.
   - **Backend & AI engineers / interns:** Anyone about to rename a function, change a config key, or refactor a shared class who needs an *exact* list of callers, tests, and evals before making edits.
   - **AI coding agents (Code-Zero, Copilot, Claude Code):** Agents that currently waste tens of thousands of tokens grepping the whole repo just to figure out what's connected.
3. **Proposed Solution:** Add a **local, zero-token "Check Impact" button** inside CodeZero paired with a **Chat Warning**:
   - **Free Local Impact Check Panel:** Uses CodeZero's local AST/import index—not an LLM—to find every file, test (`/tests`), and eval (`/evals`) that imports, calls, or monkeypatches the selected symbol, grouped cleanly by folder with exact line numbers.
   - **Chat Warning (Before Scan):** Whenever a user types a repo-wide impact or search prompt in Chat, CodeZero checks before firing 10+ tools and shows a quick banner: *"This looks like a dependency check (~8–12 OpenRouter requests). Run Free Local Check instead?"*
   - **1-Click Handoff to Chat:** If the developer still wants AI help refactoring, they can click **"Send this exact list to Chat"** so the LLM skips searching and only spends tokens on actual advice.
4. **User Workflow:**
   - *Trigger:* A developer right-clicks `Config` in `gpt_researcher/config/config.py` → clicks **CodeZero: Check Impact** (or types an impact question in Chat and clicks the free-mode button on the warning).
   - *CodeZero Processing:* CodeZero queries its local Tree-sitter/AST index plus a fast symbol-name scan for test monkeypatches (`tests/`, `evals/`, `multi_agents/`, `backend/`), using **0 LLM tokens**.
   - *Output in VS Code:* A clean sidebar panel opens in **under 2 seconds** showing all **36 affected files** grouped by folder (`Core App`, `Backend`, `Multi-Agents`, `Tests`, `Evals`) with a green **`0 tokens used`** badge.
   - *Developer Action:* The developer clicks any file to jump straight to that line, checks off `/tests` and `/evals` safely, or sends the compact file list to Chat if they want refactoring suggestions.
5. **Expected Benefits:**
   - **Massive token & quota savings:** Cuts routine impact checks from **~66k tokens / ~8–12 requests** down to **0 tokens / 0 requests** (protecting free-tier users from hitting the 50/day cap).
   - **30x faster:** Drops wait time from **~66 seconds** to **under 2 seconds**.
   - **No hallucinated counts:** Fixes false claims like `"evals/ — no direct calls"` or overcounting `/tests` (`12` vs `6`), giving developers real confidence before editing shared modules.
6. **Technical Considerations & Dependencies:**
   - **Static AST vs. test monkeypatches:** Tree-sitter / Python `ast` catches direct imports and calls very fast, but test files often patch functions by string name (like `monkeypatch.setattr(agent_module, "get_retrievers", ...)` in `tests/test_agent_empty_vector_store.py`). Pairing AST with a fast ripgrep/regex symbol pass catches those too, and tagging string matches as `inferred` keeps accuracy honest.
   - **VS Code UI & memory footprint:** Rendering results in a standard VS Code `TreeView` using the local index CodeZero already builds at startup keeps memory low and avoids opening heavy Webviews.
   - **Zero-API reliability:** Because the scan runs 100% locally, it works offline and never fails when OpenRouter is throttled or out of daily requests.












---

### Proposal #2: Auto-Fit Graph + Frontend-Backend Links & Summary *(Inspired by Graphify)*
1. **Problem Statement:** When I opened `gpt-researcher` in CodeZero for the first time (**Task 1**, `01_code_graph_overview.png`), the Code Graph looked like it was missing `/frontend` completely. Only after I manually dragged the canvas down (`01b_code_graph_frontend_island.png`) did I realize the pink `/frontend` cluster was actually there—just pushed off-screen below the starting view. Even worse, `/frontend` sat as a completely separate island with **zero lines** connecting it to `/backend` (the bottom bar literally said `"no service-to-service edges found"`). Because the Next.js frontend talks to the FastAPI backend over HTTP (`/report/`) and WebSockets (`/ws`) instead of Python `import` statements, CodeZero couldn't connect them. On top of that, out of 94 circles on the screen, ~82 had no labels, the center labels (`gpt_researcher/utils`, `skills`, `context`) overlapped each other, `/tests` and `/mcp-server` were missing from the folder legend, and a `Search commit messages...` bar was sitting right above the Code Graph. When I compared this to **Graphify** (`github.com/Graphify-Labs/graphify`), Graphify stood out because it reads docs and configs alongside code and outputs a plain `GRAPH_REPORT` summary—whereas CodeZero left me staring at unlabeled dots and forced me to spend **56 seconds and 43k tokens** in Chat (**Task 3**, `03_cross_layer_websocket.png`) just to figure out how `/frontend` and `/backend` talk to each other.
2. **Target Users:**
   - **New developers & interns joining a full-stack repo:** People opening an unfamiliar codebase on Day 1 who need to see how the UI, API server, and core logic fit together without opening 20 files.
   - **Full-stack contributors:** Developers working on `/frontend` (TypeScript/Next.js) or `/backend` (Python/FastAPI) who want to see which API routes or WebSocket events connect the two sides before making a change.
   - **AI coding agents:** Agents like CodeZero Chat or Copilot that need a clean map of cross-service boundaries so they don't burn tokens guessing where an endpoint lives.
3. **Proposed Solution:** Upgrade CodeZero's **Graph** tab with three practical fixes that turn it from a static Python import map into an actual onboarding view:
   - **Auto-Fit Viewport & Clean Labels:** When the Graph opens (or when **Reset view** is clicked), automatically zoom out just enough so *every* cluster—including `/frontend`—fits inside the screen. Show labels only on major hubs at zoom-out and reveal smaller node names as you zoom in or hover, so labels don't pile up in the middle. Also fix the folder legend to include `/tests` and `/mcp-server`, and swap the misplaced `Search commit messages...` bar for a real **"Search files or modules..."** bar.
   - **Frontend-to-Backend Route & WebSocket Links:** Scan for FastAPI/REST/WebSocket route strings (like `@app.websocket("/ws")` and `@app.post("/report/")` in `backend/server/app.py`) and match them against frontend network calls (like `useWebSocket.ts` in `frontend/nextjs/hooks/`). Draw dashed **"HTTP / WS"** arrows between `/frontend` and `/backend` so full-stack repos don't look broken into disconnected islands.
   - **Auto Folder Summary Card (`GRAPH_REPORT`-style):** Borrowing Graphify's best idea, clicking any folder or cluster opens a small side card with a 2–3 sentence plain-English summary of what that folder does, its main entry files, and what other folders depend on it—cached locally so it doesn't re-burn tokens every time.
4. **User Workflow:**
   - *Trigger:* A developer opens a repo like `gpt-researcher` and clicks the **Graph** tab in CodeZero.
   - *CodeZero Processing:* Alongside normal Python/JS import scanning, CodeZero runs a quick local pass for HTTP/WebSocket route patterns (`@app.get`, `@app.post`, `@app.websocket`, `fetch()`, `new WebSocket()`), computes a bounding box that fits all clusters, and loads cached folder summaries.
   - *Output in VS Code:* The entire repo appears inside the screen at once—teal `/gpt_researcher` at the bottom/center, purple `/multi_agents` and green `/backend` above, and pink `/frontend` connected to `/backend` by clear dashed `/ws` and `/report/` arrows.
   - *Developer Action:* Instead of opening Chat and burning 43k tokens, the developer clicks `/backend` to read its 2-line role card, clicks the dashed `/ws` arrow to jump straight to `app.py` (line 416) and `useWebSocket.ts`, and immediately knows where to start coding.
5. **Expected Benefits:**
   - Cuts the time to understand how a multi-folder full-stack repo connects from ~15–20 minutes of manual digging (plus a 56s / 43k-token Chat query) down to under **1 minute** visually.
   - Eliminates the confusion where `/frontend` hides below the fold or looks completely unrelated to `/backend`.
   - Turns *"how does frontend talk to backend?"* into a visual click instead of a multi-tool LLM search.
6. **Technical Considerations & Dependencies:**
   - **Cross-language parsing limits:** Tree-sitter can parse Python and TypeScript ASTs locally, but dynamic URLs (like `ws://${host}/ws` built from env vars) won't match a plain string check 100% of the time. CodeZero should use pattern matching on route suffixes (`/ws`, `/report/`) and label those links as **`INFERRED`** (matching CodeZero's existing `Verify inferred edges` button and Graphify's `EXTRACTED` vs. `INFERRED` approach).
   - **VS Code Webview performance:** Drawing 90+ nodes and labels smoothly in a VS Code Webview requires level-of-detail rendering (hiding minor node text when zoomed out) so zooming doesn't lag on larger repos.
   - **Summary caching:** Folder summary cards should be generated once per commit hash and cached locally so CodeZero doesn't hit OpenRouter every time the user switches tabs.

---

### Proposal #3: Show Actual Functions & Async Order (Not Just Filenames)
1. **Problem Statement:** When I opened CodeZero's **Functions** tab to trace how `gpt-researcher` runs a research task (**Task 2**, `02_feature_mapping_research.png`) and how the backend handles WebSockets (**Task 3**, `03b_functions_backend_bug.png`), I hit four frustrating issues:
   - First, even though the tab is literally called **Functions**, clicking `Research agent core` only drew boxes with **file names** (`agent.py`, `research.py`, `report_generation.py`)—not the actual methods inside them. When I opened `gpt_researcher/agent.py` manually, the real sequence was `GPTResearcher.__init__()` → `async conduct_research()` → `async write_report()`, plus dynamic retriever loading via `get_retrievers()`. Static file boxes couldn't show any of that order or async flow.
   - Second, multiple boxes showed identical names like `__init__.py` (3 times!) and `retriever.py` (3 times!) with **no folder path**, so I couldn't tell which module was which.
   - Third, on `/backend`, the top of the **Functions** sidebar wrongly labeled this Python **FastAPI** repo as **`50 FEATURES · EXPRESS/FASTIFY`** (Node.js frameworks), and listed `README.md` and `logging_config.py` as `ENTRY` points while listing `main.py` twice.
   - Fourth, several groups failed to get a name and showed **`Could not name this — OpenRouter`** because CodeZero relies on live OpenRouter LLM calls just to label feature groups.
2. **Target Users:**
   - **Backend & AI engineers:** Developers debugging `async` pipelines, WebSocket handlers, or multi-step agent loops who need to see *which function calls which* and in what order.
   - **New contributors & interns:** People trying to trace a single feature (like *"what happens when a user clicks Research?"*) without getting lost in duplicate `__init__.py` boxes or mislabeled frameworks.
3. **Proposed Solution:** Upgrade the **Functions** tab from a file-import viewer into a true method-level, framework-aware flow view:
   - **Click-to-Expand Method & Async Chains:** Clicking a file box (like `agent.py`) expands its key methods (`__init__()` → `conduct_research()` → `write_report()`) with numbered step badges (`1 → 2 → 3`) and an **`async` / `await`** badge on asynchronous hops—plus a small **`dynamic`** tag where `Config` or `get_retrievers()` loads providers at runtime.
   - **Disambiguated Paths & Real Entry Filtering:** Always show short parent paths on repeated filenames (`actions/retriever.py` vs. `retrievers/mcp/retriever.py`), and filter out non-code files like `README.md` or `logging_config.py` from `ENTRY` nodes.
   - **Deterministic Framework Detection & Offline Naming Fallback:** Read `pyproject.toml`, `requirements.txt`, `package.json`, and decorators (`@app.websocket`, `@app.post`) locally so Python FastAPI is labeled **`FASTAPI`** (never `EXPRESS/FASTIFY`). If OpenRouter fails or throttles, fall back to clean folder/class names (`backend/server` or `ResearchAgentCore`) instead of showing `Could not name this — OpenRouter`.
4. **User Workflow:**
   - *Trigger:* A developer opens the **Functions** tab and clicks **Research agent core** (or **Research REST/WS routes**).
   - *CodeZero Processing:* Local AST parsing detects FastAPI/Python from `pyproject.toml` and `@app` decorators, maps intra-file and cross-file function calls (marking `async def` and `await` edges), and falls back to local folder/docstring names if OpenRouter is offline.
   - *Output in VS Code:* The diagram shows unambiguous paths (`gpt_researcher/agent.py`, `actions/retriever.py`), clean `ENTRY` points (`app.py`, `cli.py`), and numbered method steps (`1. __init__` → `2. async conduct_research` → `3. async write_report`).
   - *Developer Action:* Developer clicks `async conduct_research` to jump straight to line 373 of `agent.py` (or sees the `running_task` lock in `server_utils.py`) without spending 56 seconds and 43k Chat tokens.
5. **Expected Benefits:**
   - Makes the **Functions** tab live up to its name—turning it from a confusing file-box diagram into an accurate call-flow tool.
   - Eliminates broken `"Could not name this — OpenRouter"` states and embarrassing framework mislabels (`EXPRESS/FASTIFY` on Python repos).
   - Reduces reliance on expensive Chat traces (`56s / 43k tokens`) for basic "how does this feature flow?" questions.
6. **Technical Considerations & Dependencies:**
   - **AST Depth vs. Clutter:** Showing every single helper function in a 1,000-file repo would flood the screen, so CodeZero should default to **file-level view** and expand **method-level steps** only for the selected feature or clicked file.
   - **Async & Dynamic Limits:** Static Python AST can reliably detect `async def` and `await self.foo()` calls, while callbacks (`on_progress`) or dynamic `getattr`/plugin imports should be marked as **`dynamic / inferred`** so developers know to double-check runtime behavior.
   - **Zero-API Framework Detection:** Checking `pyproject.toml` / `package.json` + top-level decorators takes `< 50ms` locally and removes unnecessary OpenRouter calls during startup.


---

## Phase 4: Complete PRD — Free Local Impact Check + Chat Warning
- **Full PRD:** [PRD_Local_Impact_Check.md](PRD_Local_Impact_Check.md)
- **Visuals:** `../Code0_Screenshots/07_user_flow.png` & `../Code0_Screenshots/08_wireframe_ui.png`
