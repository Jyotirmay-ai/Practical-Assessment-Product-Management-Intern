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
- _In progress — see `CodeZero_Points/CodeZero_Notes.md`._
