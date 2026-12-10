# Start Here: futurepresent GTM Engineering Workshop

Pick your track before the hands-on block starts at **18:05 CET (12:05 EST)**. Both tracks run the exact same four prompts on your own company and require **zero API keys**.

---

## Track A: Browser Only (Fastest, 1 minute setup)

Best if you do not use Claude Code or Codex yet and want to focus purely on your ICP, target account, copy, and experiment.

1. Open **Claude** (`https://claude.ai`) or **ChatGPT** (`https://chatgpt.com`) in your browser (enable web search if your plan has it).
2. Open [`participant/PROMPTS.md`](PROMPTS.md) (or copy the prompts directly from `fpvc.gtmadviser.com`).
3. Open [`participant/WORKSHEET.md`](WORKSHEET.md) (or a blank doc) to paste your 4 outputs.
4. Run Prompts 1 through 4 in order on your own company during the 30-minute sprint.

---

## Track B: Claude Code or Codex (Builder Track, 3 minute setup)

Best if you already run an agentic CLI and want reusable Markdown files, local scripts, and the full starter workspace.

1. Clone this repository:
   ```bash
   git clone https://github.com/gtmadviser/fpvc-gtm-engine.git
   cd fpvc-gtm-engine
   ```
2. Start your agent inside the folder:
   ```bash
   claude
   # or: codex
   ```
3. Tell your agent:
   > "Read CLAUDE.md. We are running the 4-step hands-on sprint from participant/PROMPTS.md for my company: [1-line description of what you sell and who buys it]."
4. All generated files save locally under `output/` (gitignored, never pushed).

**API keys are optional.** You only need `BLITZAPI_API_KEY` and `LEMLIST_API_KEY` (copied into a local `.env` from `.env.example`) if you later want to pull a 25 to 50 contact list and stage a **paused** campaign.

---

## The 30-minute hands-on schedule (18:05 to 18:35 CET)

| Minutes | Prompt | Deliverable |
|---|---|---|
| 0 to 5 | Prompt 1: ICP + Trigger | 3-line ICP + observable "why now" trigger |
| 5 to 12 | Prompt 2: Account Research | Public briefing on 1 real target account with URLs |
| 12 to 20 | Prompt 3: Gated Copy | LinkedIn note + DM + 2-step email passing quality gates |
| 20 to 25 | Prompt 4: One Experiment | Test card with metric closest to money + review date |
| 25 to 30 | Hot-seat & Share | Paste your Touch 1 and 1-line hypothesis in chat |

---

## Ground rules

- Nothing sends automatically. Never launch a sequence without reviewing every variable and email verification status.
- Cite a public source URL for every factual claim about a prospect company, and mark unknowns as `Unknown`.
- Channel follows ICP. If your buyers are PhDs, enterprise executives, or developers, lead with LinkedIn, warm intros, events, or technical proof rather than mass cold email.
