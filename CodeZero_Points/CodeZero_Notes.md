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
