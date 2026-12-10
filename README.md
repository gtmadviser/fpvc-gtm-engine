# fpvc-gtm-engine

An AI-first GTM engineering workspace for the **futurepresent portfolio x GTM Adviser workshop** (10 December 2026). Works both with **Claude Code / Codex** in the terminal and with **ChatGPT / Claude** in a browser.

Built for B2B startups selling into technical, niche, and enterprise markets (materials R&D, insurance, IT MSPs, AI infrastructure, B2B software), where signal-based, account-based, quality-gated outreach beats volume blasting.

> Everything stays local and yours to keep. Nothing sends unless you explicitly review and launch it.

---

## 5-Minute Quick Start

### Track A: Browser Only (Claude or ChatGPT)
1. Open [`participant/PROMPTS.md`](participant/PROMPTS.md) and [`participant/WORKSHEET.md`](participant/WORKSHEET.md).
2. Paste Prompts 1 through 4 into Claude or ChatGPT on your own company and one real target account.
3. Zero installs, zero API keys required.

### Track B: Claude Code or Codex
1. Clone the repository:
   ```bash
   git clone https://github.com/gtmadviser/fpvc-gtm-engine.git
   cd fpvc-gtm-engine
   ```
2. Start your agent inside the folder:
   ```bash
   claude   # or: codex
   ```
3. Run your first command (no API keys needed):
   > "Read CLAUDE.md. Run the 4-step sprint from participant/PROMPTS.md for my company: [1-line description of what you sell and who buys it]."
4. Optional, for live list sourcing and paused campaign staging later:
   ```bash
   cp .env.example .env
   ```
   Add your own `BLITZAPI_API_KEY` and `LEMLIST_API_KEY` to `.env` (gitignored, never commit keys). No `pip install` needed: Python 3 standard library only.

---

## The Six-Stage GTM Engine

```
1. Signal -> 2. Enrich -> 3. AI Relevance + Message -> 4. Sequence (with quality gates) -> 5. Nurture -> 6. Feedback Loop
```

- **Automated locally in this repo:** Signal research, ICP sharpening, relevance hypothesis, gated copywriting, experiment cards, optional list sourcing (`scripts/source_leads.py`), and optional **paused** staging (`scripts/push_to_lemlist.py`).
- **Connected externally as you scale:** Enrichment waterfalls (Clay, BetterContact, FullEnrich), deliverability infra (secondary domains + verification), CRM (HubSpot / Supabase), and multi-quarter nurture.

---

## Repo Map

```
README.md                  you are here
CLAUDE.md                  agent brain: workflow, copy quality gates, KPI hierarchy, safety rules
AGENTS.md                  Codex / generic agent entry point (routes to CLAUDE.md)
DEMO.md                    walkthrough overview of the 6-stage engine
RECOMMENDED-STACK.md       full tool catalog (with referral disclosure)
participant/
  START-HERE.md            Track A (browser) and Track B (repo) quick start
  PROMPTS.md               4 copy-paste hands-on prompts (work in any chat window)
  WORKSHEET.md             one-page fill-in sheet for the 30-min sprint
  STACK.md                 primary + alternative tool per stage (with referral disclosure)
  CHECKLIST-BEFORE-17H.md  3-minute prep before joining
examples/
  case-neels-ai.md         illustrative case: AI service desk -> UK IT MSP (FluidOne)
  case-inca.md             illustrative case: AI claims TPA -> German P&C insurer (BarmeniaGothaer)
  case-polaron.md          illustrative case: Materials AI -> European battery R&D (Umicore)
  case-seltz.md            illustrative case: AI web search API -> AI-agent platform (Dust)
demos/
  LIVE-SCRIPT.md           paste-ready commands for the live walkthrough
  DEMO-2-LIST-AND-INFRA.md sourcing, waterfalls, burner domains, paused-campaign dry run
  fax-channel-mini-demo.md channel-follows-ICP sequence design (illustrative)
  room-map-prompt.md       turn chat one-liners into live ICP + trigger + channel table
  mock-campaign-dashboard.html  visual 6-stage control room (illustrative sample data)
  CHEATSHEET.md            one-page facilitator reference
prompts/                   reusable skill prompts (ICP, account research, copy, experiment, sourcing)
scripts/                   zero-dependency Python scripts (sourcing, network filter, paused staging)
data/                      starter ICP JSON and brief template
output/                    local generated files (gitignored)
```

---

## Safety Guardrails

- **Nothing sends automatically.** Sequencer scripts only push into a **paused** campaign and require human review before launch.
- **No secrets in Git.** `.env`, `*.csv`, `output/`, `.gtm/`, and `internal/` are gitignored.
- **Evidence over fluff.** Cite a public URL for every factual claim about a company and mark unknowns as `Unknown`.

---

## Go Deeper

- Workshop hub, agenda, prompts, and stack: **https://fpvc.gtmadviser.com**
- Want async feedback on your 1-line experiment hypothesis, or want to discuss building your GTM engine together? Book 30 minutes at [cal.com/emanuel-morhard/30min](https://cal.com/emanuel-morhard/30min) or visit [GTM Adviser](https://gtmadviser.com).
