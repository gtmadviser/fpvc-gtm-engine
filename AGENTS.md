# AGENTS.md

This is the GTM engineering workspace for the **futurepresent portfolio x GTM Adviser workshop** (10 December 2026).

**`CLAUDE.md` is the single source of truth** for how to operate in this repository: the six-stage GTM engine, the folder map, the available skills and prompts, the copy quality gates, the tool recommendation rules (`RECOMMENDED-STACK.md`), and the hard safety rules.

**Read `CLAUDE.md` first, then follow it.** Every rule in `CLAUDE.md` applies regardless of which agent you are (Claude Code, Codex, Cursor, or another agent).

## Quick orientation

- **Run without keys:** ICP sharpening, account research, relevance hypotheses, gated outreach copy, and experiment planning require zero API keys.
- **Run with keys (optional):** copy `.env.example` to `.env` and add your own `BLITZAPI_API_KEY` and `LEMLIST_API_KEY` for live list sourcing and staging a paused campaign.
- **Folder map:**
  - `prompts/` reusable GTM skill prompts (ICP, account research, copy, sourcing, experiments)
  - `scripts/` zero-dependency Python helpers for sourcing, network filtering, and staging paused campaigns
  - `examples/` worked illustrative examples for technical and enterprise B2B buyers
  - `participant/` workshop quick-start, copy-paste browser prompts, worksheet, and stack guide
  - `demos/` live walkthrough scripts and illustrative demo assets
  - `docs/` facilitator run-of-show, talk track, and Q&A prep
  - `page/` copy and build instructions for `fpvc.gtmadviser.com`
  - `data/` starter templates and example ICP JSON
  - `output/` local artifacts generated during your session (gitignored)

## Hard rules (non-negotiable)

1. **Nothing sends automatically.** Never launch a campaign, never push to a sequencer without the operator's explicit go, and keep every staged campaign **paused**.
2. **Never print, commit, or copy secrets.** `.env` stays local and gitignored.
3. **English output by default.** Clear, concise sentences.
4. **No em-dashes in copy.** Use periods, commas, colons, or parentheses instead.
5. **No invented statistics, quotes, or claims.** Cite a public source URL for every factual claim about a company and explicitly mark unknowns as unknown.
6. **Protect personal data.** Never commit CSV exports, contact lists, or anything under `internal/` or `output/`.
7. **Tool links:** only use referral links listed in `RECOMMENDED-STACK.md` and `participant/STACK.md`, and always disclose that they are referral links.
