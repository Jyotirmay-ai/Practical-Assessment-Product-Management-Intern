# CodeZero (`frigga.code0`) — Complete Friction & Issue Log

**Target Repo:** `github.com/assafelovic/gpt-researcher` (`our test repo`)  
**Editor:** VS Code Insiders + `frigga.code0` (v2.3.5)  
**Purpose:** Master list of every real friction point, bug, and gap observed during Phase 0 & Phase 1, used to build the Phase 2 Improvement Opportunities and Phase 3–4 Proposals/PRD.

---

## Phase 0: Environment Setup & Onboarding (`00_setup_indexing.png`)
1. **Not listed in VS Code fork galleries (e.g., Antigravity IDE):** Running `--install-extension frigga.code0` in Antigravity IDE failed (`Extension 'frigga.code0' not found`), requiring a manual `.vsix` download from the VS Code Marketplace or switching to VS Code Insiders.
2. **External website OAuth required:** Connecting an AI provider required leaving VS Code to log into an external website (OpenRouter), even though OAuth avoided manual API-key pasting.
3. **Confusing quota & tier messaging:** OpenRouter's dashboard showed `unlimited` / `BYOK` on the OAuth key, while VS Code showed `OpenRouter connected. Free tier. 11 of 50 free-model requests used...`, making it unclear how many requests or tokens were actually left.

---

## Phase 1 — Task 1: Cold-Start Architecture Graph (`01_code_graph_overview.png` & `01b_code_graph_frontend_island.png`)
4. **Off-screen viewport framing:** On initial load, `/frontend` (pink) rendered completely below the visible screen, making it look missing until manually dragged down.
5. **Disconnected `/frontend` island:** `/frontend` appeared with **0 edges** connecting it to `/backend` (`no service-to-service edges found`), because HTTP/WebSocket calls aren't static Python imports.
6. **Missing folders in legend & suppressed nodes:** `/tests` and `/mcp-server` exist in the repo but are missing from the `TOP-LEVEL FOLDERS` legend, and `36 unconnected hidden` nodes were suppressed.
7. **Unlabeled & overlapping nodes:** Out of 94 nodes, only ~12 hubs had labels, while central labels (`gpt_researcher/utils`, `skills`, `context`) overlapped.
8. **Misplaced search bar UI:** A `Search commit messages...` bar sits directly above the Code Graph, which feels out of place when exploring module architecture.
9. **No auto-generated architecture summary (vs. Graphify):** Unlike Graphify's `GRAPH_REPORT` + multimodal/config ingestion, CodeZero's Graph gives raw dots/arrows with no plain-English summary of what each module does.

---

## Phase 1 — Task 2: End-to-End Feature Mapping (`02_feature_mapping_research.png`)
10. **File-level only, not function-level:** Even though the tab is named **Functions**, it only draws **filenames** (`agent.py`, `research.py`, `report_generation.py`)—not actual methods (`GPTResearcher.__init__()` → `conduct_research()` → `write_report()`) or their execution order.
11. **Duplicate ambiguous filenames:** Repeated files like `__init__.py` (×3) and `retriever.py` (×3) show no folder paths, making it impossible to tell which module is which.
12. **Blind to `async` & dynamic config loading:** In `gpt_researcher/agent.py`, `Config(config_path)`, `get_retrievers(self.headers, self.cfg)`, `get_prompt_family()`, `DeepResearchSkill`, and `ImageGenerator` are loaded dynamically/conditionally inside `async` methods—invisible to static import lines.
13. **Clipped canvas:** `70 least-connected files not drawn` and the right side of the pipeline is cut off horizontally.

---

## Phase 1 — Task 3: Cross-Layer Tracing — Backend & WebSockets (`03_cross_layer_websocket.png` & `03b_functions_backend_bug.png`)
14. **Wrong framework label:** The **Functions** sidebar labeled this Python **FastAPI** repo as **`50 FEATURES · EXPRESS/FASTIFY`** (Node.js frameworks).
15. **External LLM dependency just to name groups:** Several feature groups showed **`Could not name this — OpenRouter`** when OpenRouter throttled/failed, leaving groups unnamed (`Name all 48 features`).
16. **Non-entry files listed as `ENTRY`:** Listed `README.md` and `logging_config.py` as `ENTRY` points, and listed `main.py` twice.
17. **Heavy token/time cost for Chat tracing:** Because **Functions** didn't show WebSocket events, tracing `/ws` and `POST /report/` required **CodeZero Chat** (`56s · 43k tokens · 12 tools`).
18. **Missed edge-case WebSocket commands & safety lock:** Chat missed incoming `chat` and `human_feedback` commands, outgoing `"type": "chat"` / `"type": "event"` messages, and the `running_task` async lock in `backend/server/server_utils.py`.

---

## Phase 1 — Task 4: Impact Analysis / Blast Radius (`04_impact_analysis.png` & `04b_impact_analysis_details.png`)
19. **No built-in local Impact Analysis button:** Checking what breaks if `get_retrievers()` or `Config` changes required running a heavy **Chat** prompt.
20. **Rapid quota burn on free tier:** That single Chat turn took **1m 6s, 66k tokens, and 13 tool calls**, burning multiple OpenRouter requests at once and pushing the account to **`40 of 50 free-model requests used today`**.
21. **Inaccurate file counts & missed callers:**
    - Overcounted `get_retrievers()` tests (claimed **12 test files**; manual search found **6 test files / 9 `.py` files total**: 6 tests + 3 core).
    - Falsely claimed `"evals/ — no direct calls"` for `Config`, when **3 files in `/evals`** (`evaluate.py`, `run_eval.py`, `benchmark.py`) import/use `Config`.
    - Missed `main.py` and 4 internal `gpt_researcher` files (`image_generator.py`, `modelslab_image_generator.py`, `retrievers/mcp/retriever.py`, `nodriver_scraper.py`) out of **36 `.py` files** total (**8** Core App: 7 in `gpt_researcher` + `main.py`, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals).

---

## Phase 1 — Task 5: Git Tree & Development Workflow (`05_git_tree_workflow.png`)
22. **Overlapping text & branch rails:** With 73 branches, the graph expanded into 25+ parallel colored lines that overlapped timestamps, author names, and commit hashes.
23. **Commit messages missing inline:** Even after scrolling right, the `COMMIT MESSAGE` column didn't show commit messages—you had to click each commit one by one and read the bottom-right pane.
24. **Redundant with terminal/VS Code Git:** `git log -n 10 --stat` showed recent PR merges and file diffs faster and more clearly without horizontal scrolling.
