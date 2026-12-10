# Facilitator Cheatsheet (One Page)

**Event:** futurepresent portfolio GTM engineering workshop | Thu 10 Dec 2026, 17:00-19:00 CET (11:00-13:00 EST)

---

## Key links
- Workshop page: `https://fpvc.gtmadviser.com`
- Starter repo: `https://github.com/gtmadviser/fpvc-gtm-engine` *(check public/private visibility before 17:00)*
- Soft follow-up call link: `https://cal.com/emanuel-morhard/30min`
- Google Meet link: `[PASTE FROM LUMA EVENT]`

---

## Live terminal commands (run inside repo root)
```bash
cd /Users/egm/Documents/4_Biz/gtm-adviser/futurepresent/fpvc-gtm-engine
claude   # or: codex
```
Open HTML mock in browser:
```bash
open demos/mock-campaign-dashboard.html
```
Optional dry-run script check (only if `.env` has working `BLITZAPI_API_KEY`):
```bash
python3 scripts/source_leads.py --limit 25 --dry-run
```
**NEVER run `push_to_lemlist.py` against a live campaign without explicit approval.**

---

## Block timings + cut order

| Time (CET) | Block | File to show |
|---|---|---|
| 17:00 (8m) | Welcome + chat warm-up + poll | Meet chat |
| 17:08 (12m) | Hook + 6 stages + metrics + fax story | `demos/mock-campaign-dashboard.html`, `demos/fax-channel-mini-demo.md` |
| 17:20 (25m) | Live Demo 1: Signal -> Copy | `demos/LIVE-SCRIPT.md`, `demos/room-map-prompt.md` |
| 17:45 (15m) | Demo 2: List + waterfall + infra | `demos/DEMO-2-LIST-AND-INFRA.md` |
| 18:00 (5m) | Break + pick Track A or B | `fpvc.gtmadviser.com`, `participant/START-HERE.md` |
| 18:05 (30m) | Hands-on sprint (4 prompts) | `participant/PROMPTS.md`, `participant/WORKSHEET.md` |
| 18:35 (10m) | GTME vs AI SDR + free signals + cadence | `docs/TALK-TRACK.md` |
| 18:45 (10m) | Open Q&A + peer exchange | `docs/QA-PREP.md` |
| 18:55 (5m) | Value-first close + David wrap | `fpvc.gtmadviser.com` |

**Cut order if running behind:**
1. Cut `18:35` block first (fold into 90-sec wrap).
2. Cut half of `17:45` Demo 2 second (show waterfall + infra table + paused JSON only).
3. Trim `18:30` hot seats from 3 to 1.
4. **Never cut** Demo 1 (`17:20`) or the 25-min hands-on core (`18:05-18:30`).

---

## Hands-on checkpoints (paste in chat on the minute)
- `18:05` **Min 0-5:** Prompt 1 (ICP + trigger in 3 lines) -> paste in chat
- `18:10` **Min 5-12:** Prompt 2 (Research 1 target account with URLs) -> thumbs up when done
- `18:17` **Min 12-20:** Prompt 3 (LinkedIn note + 2-step email through quality gates) -> paste Touch 1 in chat (type `PAIR` for peer review)
- `18:25` **Min 20-25:** Prompt 4 (One experiment card) -> lock your hypothesis
- `18:30` **Min 25-30:** 3 volunteer hot seats (90 sec each)

---

## Fallback order if anything fails
1. **Claude Code slow / error:** switch immediately to `examples/case-neels-ai.md`, `examples/case-inca.md`, `examples/case-polaron.md`, `examples/case-seltz.md`.
2. **Demo 2 API missing:** walk through the public sample table + paused JSON payload in `demos/DEMO-2-LIST-AND-INFRA.md`.
3. **No Meet polls:** paste 3-letter chat vote (`A-B-A`).
4. **No screen-share for volunteers:** paste volunteer's Touch 1 from Meet chat into a local editor and edit live.
5. **No LP cold outbound:** never suggest cold outbound for VC LP fundraising.
