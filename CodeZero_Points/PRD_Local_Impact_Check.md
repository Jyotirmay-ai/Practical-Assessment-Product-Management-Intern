# PRD: Free Local Impact Check + Chat Warning

**Product:** CodeZero (`frigga.code0` VS Code Extension)  
**Author:** Jyotirmay Biswas  
**Target Repo Tested:** `github.com/assafelovic/gpt-researcher`  
**Status:** Final Draft (Proposal #1)

---

## 4.1 Problem Statement & Objectives
- **What went wrong when I tested it:** Before changing a shared function or config class in a big repo like `gpt-researcher`, a developer needs to know which files, tests, and evals could break. Right now, CodeZero has no local button for that. When I asked CodeZero Chat what breaks if I change `get_retrievers()` or `Config` (`04_impact_analysis.png`, `04b_impact_analysis_details.png`), it took **1 minute 6 seconds**, used **66k tokens** across **13 tool calls**, and pushed my free OpenRouter account to **`40 of 50 free-model requests used today`**. Even after using all that quota, Chat got some counts wrong—it said **12 test files** for `get_retrievers()` when my manual search found **9 `.py` files total** (6 tests + 3 core), and it wrote `"evals/ — no direct calls"` for `Config` when **3 files in `/evals`** actually use it (out of **36 `.py` files** total).
- **Why current tools fall short:** VS Code's built-in search (`Ctrl+Shift+F`) just shows raw text hits, including comments, without grouping them nicely into folders like `Core App`, `Tests`, or `Evals`. On the other hand, CodeZero Chat runs heavy AI tool loops that are slow, eat up free daily limits, and still miss files.
- **What we want to achieve (3 goals):**
  1. **Make impact checks fast and free:** Show affected files grouped by folder in **under 2 seconds**, using **0 AI tokens**.
  2. **Get the counts right:** Check the actual code structure on the user's laptop so `/tests`, `/evals`, and other callers aren't missed or overcounted.
  3. **Protect free-tier users:** Warn users in Chat before a heavy scan burns ~8–12 requests, and let them send the exact local file list to Chat in one click if they still want AI help.

---

## 4.2 Target Personas & User Stories

### Persona 1: Aarav — New Backend Developer / Intern
- **Who he is:** Just joined a 1,000-file Python/AI project like `gpt-researcher`. Needs to edit a shared config or helper without accidentally breaking tests or evals.
- **What frustrates him:** Worrying he missed a hidden caller, and waiting over a minute for Chat to scan the whole repo.

### Persona 2: Maya — Free-Tier / AI-Assisted Developer
- **Who she is:** Uses CodeZero with OpenRouter's free tier (50 requests/day) or her own API key, alongside tools like Copilot or Claude Code.
- **What frustrates her:** Burning 10+ daily requests just to ask *"what files use this?"*, and being caught off guard by confusing quota warnings (`unlimited` vs. `40/50`).

### User Stories
1. **As a** new developer, **I want** to right-click a class or function (like `Config`) and click **"Check Impact"**, **so that** I see every affected file grouped by folder in under 2 seconds.
2. **As a** developer editing shared code, **I want** `Tests` and `Evals` shown separately from `Core App` and `Backend`, **so that** I know what to re-run before pushing my code.
3. **As a** developer working with Python tests, **I want** tests that mention a function name inside quotes (instead of importing it normally) to still show up as **`[Possible]`**, **so that** I don't miss sneaky test failures.
4. **As a** free-tier OpenRouter user, **I want** CodeZero Chat to warn me before running a heavy repo-wide scan and offer the free local check instead, **so that** I don't burn through my 50/day limit.
5. **As an** AI-assisted developer, **I want** a **"Send Files to CodeZero Chat"** button on the sidebar results, **so that** Chat already has the exact file list and doesn't waste 66k tokens searching for it.
6. **As a** developer working offline or when OpenRouter is down, **I want** the local impact check to work without internet or API keys, **so that** I'm never stuck waiting on an external service.

---

## 4.3 Functional & Non-Functional Requirements

### Functional Requirements (What it must do)
| ID | Priority | Requirement |
| :--- | :--- | :--- |
| **FR-1** | **P0 (Must-Have)** | Add **"CodeZero: Check Impact"** to the right-click menu in VS Code and the CodeZero sidebar for any function, class, or config symbol. |
| **FR-2** | **P0 (Must-Have)** | Scan code structure locally (plus a quick search for tests that mention the name in quotes) and group every affected file by folder (`Core App`, `Backend`, `Multi-Agents`, `Tests`, `Evals`). |
| **FR-3** | **P0 (Must-Have)** | Mark exact imports clearly and tag indirect/quote-based matches as **`[Possible]`**. Clicking any file should open it right in VS Code. |
| **FR-4** | **P0 (Must-Have)** | Show a clear **`0 tokens used`** badge and the total affected file count (e.g., `36 files affected`) at the top of the sidebar. |
| **FR-5** | **P0 (Must-Have)** | In **CodeZero Chat**, spot repo-wide *"what breaks?"* questions using a simple local keyword/symbol check (0 tokens) before running tool loops, show a warning card (`~8–12 requests — Run Free Local Check instead?`), and include a **"Don't warn me again"** option for users on paid or unlimited plans. |
| **FR-6** | **P1 (Should-Have)** | Add a **"Send Files to CodeZero Chat"** button at the bottom of the sidebar so Chat receives the exact verified file list without searching the repo again. |
| **FR-7** | **P1 (Should-Have)** | Show a small warning banner if the user has unsaved files or unindexed folders, so they know results might be missing their latest edits. |

### Non-Functional Requirements (Speed, privacy & reliability)
- **Speed:** Most checks (95%+) should finish in **under 2 seconds** on repos up to 5,000 files (compared to **66 seconds** in Chat).
- **Zero Tokens & Offline:** The local check must use **0 AI tokens**, make **0 network calls**, and work even when OpenRouter is throttled or offline.
- **Privacy:** Source code stays on the user's laptop—nothing is sent out during a local impact check.
- **Light on RAM:** Reuse the index CodeZero already builds at startup and show results in a simple built-in VS Code sidebar list so VS Code doesn't slow down (target: **under +50 MB extra RAM**).

### Out of Scope (v1)
- **No automatic code editing:** v1 only finds affected files and sends the list to Chat—it doesn't edit or refactor code on its own.
- **One repo at a time:** Checking dependencies across multiple repos or workspaces is something I'd save for a later version.
- **Python & JS/TS first:** Starting with the stack in `gpt-researcher` before adding other languages like Go, Java, or Rust.

---

## 4.4 User Journey & Workflow Diagram
![User Flow Diagram](../Code0_Screenshots/07_user_flow.png)

- **Way 1 (Right-click):** Right-click `Config` → click **Check Impact** → local scan runs in under 2 seconds (0 tokens) → sidebar shows all **36 affected files** grouped by folder (`Core App / Backend / Multi-Agents / Tests / Evals`).
- **Way 2 (From Chat):** Ask *"what breaks?"* in Chat → warning card pauses before heavy tools run → click **`Run Free Local Check`** to switch to the free sidebar scan, **or** click **`Run Chat Anyway`** if you still want the current slow Chat scan (`~66s • ~66k tokens • ~13 tools`).
- **Optional Handoff:** From the sidebar results, click **`Send 36 Files`** → Chat opens with that exact list already attached (`est. ~3s • ~4k tokens • 1 tool`).
- **Edge Cases Covered:** Warn if a file is unsaved or unindexed, and tag guessed/quote-based matches as **`[Possible]`**.
- *(Note: `~8–12 requests` is an estimate from the Task 4 run, where `13` tool calls pushed the account toward `40 of 50` requests.)*

---

## 4.5 Wireframes / UI Mockups
![Wireframe UI Mockups](../Code0_Screenshots/08_wireframe_ui.png)

- **Screen 1 — Free Impact Check (Sidebar):** Right-clicking `Config` opens a clean sidebar listing all **36 affected files** (**8** Core App, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals) with `0 tokens used`, expandable folders, and a **`Send 36 Files to CodeZero Chat`** button.
- **Screen 2 — Chat Warning (Before Scan):** When someone asks *"What breaks if I change Config?"* in Chat, a warning card pauses before heavy scans run, shows remaining free quota (`10 of 50 left today`), and offers **`Run Free Local Check (0 reqs)`** as the main button.
- **Screen 3 — Fast Chat Reply (With List):** After clicking **`Send 36 Files`** on Screen 1, Chat already has the exact list attached and skips searching the whole repo—turning a **66s / 66k-token / 13-tool** scan into a short, focused reply (est. `~3s • ~4k tokens • 1 tool`, saving roughly `94%` of tokens).

---

## 4.6 Implementation Milestones (6–8 Week Roadmap)
*(I'd confirm final effort estimates with engineering before locking dates.)*

| Phase | Timeline | What Gets Built |
| :--- | :--- | :--- |
| **Phase 1: Basic Local Check (MVP)** | **Weeks 1–3** | Build the local code-structure lookup + simple search for quote-based test matches; add right-click **"CodeZero: Check Impact"** and the folder-grouped VS Code sidebar (`0 tokens`). |
| **Phase 2: Chat Warning & 1-Click Send** | **Weeks 4–5** | Detect repo-wide impact questions in CodeZero Chat, show the warning card (`Run Free Local Check` vs. `Run Chat Anyway`), and build the **"Send Files to CodeZero Chat"** handoff. |
| **Phase 3: Testing, Polish & Rollout** | **Weeks 6–8** | Test on real open-source repos (starting with `gpt-researcher`), add the unsaved-file warning banner, track opt-in speed/token-savings stats, and roll out to all users. |

---

## 4.7 Success Metrics & Acceptance Criteria

### How We Know It Worked
- **North Star Metric** *(the main sign people find it useful)*: **Weekly Local Impact Checks per Active User** — target: **at least 3 checks per developer each week**.
- **Value Metrics:**
  - **Tokens saved per impact check:** aim for **90%+ reduction** compared to Chat-only scans (like `66k → 0 tokens`).
  - **Warning click-through rate:** **60%+** of warned users pick the free local check instead of running a heavy Chat scan.
- **Safety / Quality Checks** *(making sure we didn't hurt speed or accuracy)*:
  - **Speed:** 95%+ of checks finish in **under 2 seconds** on repos up to 5,000 files.
  - **Accuracy:** Fewer than **5%** missed files on Python/TS repos compared to a manual search (like **9** files for `get_retrievers()` and **36** files for `Config`).
  - **Memory:** Under **+50 MB** extra RAM in VS Code.

### Acceptance Criteria (`Given / When / Then`)
*(Simple pass/fail checks QA or engineers can test directly.)*
1. **Local Check Speed & Accuracy:**
   - **Given** `gpt-researcher` is open in VS Code, **When** a user right-clicks `Config` and picks **Check Impact**, **Then** the sidebar shows all **36** matching `.py` files (**8** Core App, **1** Backend, **3** Multi-Agents, **21** Tests, **3** Evals) in **under 2 seconds** using **0 AI tokens**.
2. **Quote-Based Test Matches:**
   - **Given** a test references `"get_retrievers"` in quotes instead of importing it normally, **When** the user runs **Check Impact** on `get_retrievers`, **Then** that test still appears under `Tests` tagged as **`[Possible]`**.
3. **Chat Warning Before Heavy Scans:**
   - **Given** a user is on a free OpenRouter tier, **When** they ask *"what breaks if I change Config?"* in Chat, **Then** Chat shows the warning card **before** running heavy tool calls and offers **`Run Free Local Check (0 reqs)`** as the main button.
4. **1-Click Send to Chat:**
   - **Given** the sidebar has finished showing the 36 affected files, **When** the user clicks **Send 36 Files to CodeZero Chat**, **Then** Chat opens with that exact list attached and answers without scanning the whole repo again.
