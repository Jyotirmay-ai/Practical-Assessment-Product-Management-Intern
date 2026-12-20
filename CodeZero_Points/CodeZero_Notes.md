# CodeZero (Code0) Exploration & Execution Notes

**Target Repo:** `github.com/assafelovic/gpt-researcher` (`our test repo`)  
**Editor:** VS Code Insiders + `frigga.code0` (v2.3.5)

---

## Phase 0: Environment Setup

- **Screenshot:** `Code0_Screenshots/00_setup_indexing.png`
- **Load / Indexing Time:** Felt snappy overall; took about **20–30 seconds** to load and turn on for `gpt-researcher`.
- **Agent / Provider Setup:** Used standalone **Code-Zero** agent connected to **OpenRouter** (`NVIDIA: Nemotron 3.5`).
- **Onboarding Friction / Notes:**
  - OAuth login worked without manually copy-pasting an API key, **but** required leaving VS Code to go to an external website (OpenRouter) to log in.
  - Confusing quota/tier messaging: OpenRouter dashboard showed `unlimited` / `BYOK` on the OAuth key, while VS Code showed a toast saying `OpenRouter connected. Free tier. 11 of 50 free-model requests used...`.

---

## Phase 1: Guided Exploration & 5 Usage Reflections

### Task 1: Cold-Start Architecture Onboarding (`01_code_graph_overview.png`)
| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Understand repo structure (`/gpt_researcher`, `/backend`, `/multi_agents`, `/frontend`) | _Pending_ | _Pending_ | _Pending_ |

### Task 2: End-to-End Feature Mapping (`02_feature_mapping_research.png`)
| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `GPTResearcher` → `conduct_research()` → `write_report()` | _Pending_ | _Pending_ | _Pending_ |

### Task 3: Cross-Layer Tracing — FastAPI + WebSockets (`03_cross_layer_websocket.png`)
| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Trace `/backend` WebSocket/REST request & streaming | _Pending_ | _Pending_ | _Pending_ |

### Task 4: Impact Analysis / Blast Radius Check (`04_impact_analysis.png`)
| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Check downstream impact of changing a shared config/retriever | _Pending_ | _Pending_ | _Pending_ |

### Task 5: Git Tree & Development Workflow (`05_git_tree_workflow.png`)
| Goal | What Code0 Helped With | What I Verified Manually | Friction / Gap Found |
| :--- | :--- | :--- | :--- |
| Inspect recent commits & module clusters vs. `git log -n 10 --stat` | _Pending_ | _Pending_ | _Pending_ |

---

## Phase 2: 10+ Improvement Opportunities (Running List)
_Will populate from Phase 1 friction logs._

---

## Phase 3: Top 3 Feature Proposals
_Will select top 3 after Phase 2._

---

## Phase 4: #1 PRD Notes
_Will build from strongest Phase 3 proposal._
