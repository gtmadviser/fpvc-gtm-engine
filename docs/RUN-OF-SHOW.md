# Run of Show: futurepresent Portfolio GTM Engineering Workshop

- **Date:** Thursday, 10 December 2026
- **Time:** 17:00 to 19:00 CET (11:00 to 13:00 EST), 120 minutes
- **Format:** Online, Google Meet (link distributed via Luma event)
- **Host:** David Meiborg, Partner at futurepresent ($300M Fund I, US + Europe)
- **Facilitator:** Emanuel Morhard (GTM Adviser, `gtmadviser.com`)
- **Audience:** ~14 registered founders and GTM operators across pre-seed to Series A/growth, US and Europe, mostly niche technical and enterprise B2B (materials R&D, P&C insurance, IT MSPs, AI infrastructure, commerce, logistics)
- **Goal:** Compact, practical best-practice session plus open Q&A and peer exchange. Value-first, zero hard sell. Every team leaves with a concrete artifact and one testable outbound experiment.

---

## Master timing table

| CET | EST | Min | Block | Primary asset / file | Audience action |
|---|---|---:|---|---|---|
| 17:00 | 11:00 | 8 | Welcome, framing, chat warm-up, quick poll | Google Meet chat + poll | Post 1-line intro in chat; vote in poll |
| 17:08 | 11:08 | 12 | Hook + 6-stage system map + KPI hierarchy + channel story | `demos/mock-campaign-dashboard.html`, `demos/fax-channel-mini-demo.md` | Listen, drop questions in chat |
| 17:20 | 11:20 | 25 | Live Demo 1: Signal to gated message (Claude Code) | `demos/LIVE-SCRIPT.md`, `demos/room-map-prompt.md`, `examples/case-neels-ai.md` | Volunteer a company; critique copy against quality gates |
| 17:45 | 11:45 | 15 | Demo 2: List sourcing, waterfall enrichment, email infra, paused staging | `demos/DEMO-2-LIST-AND-INFRA.md`, `scripts/source_leads.py` | Ask stack/deliverability questions in chat |
| 18:00 | 12:00 | 5 | Break + pick Track A (browser) or Track B (repo) | `fpvc.gtmadviser.com`, `participant/START-HERE.md` | Open page, choose Track A or Track B |
| 18:05 | 12:05 | 30 | Remote hands-on sprint (4 prompts, no breakout rooms needed) | `participant/PROMPTS.md`, `participant/WORKSHEET.md` | Run 4 prompts on own company; paste outputs; 3 hot-seat screen shares |
| 18:35 | 12:35 | 10 | From one-off to system: GTME vs AI SDR, free signals, weekly cadence | `docs/TALK-TRACK.md` | Share favorite signal source in chat |
| 18:45 | 12:45 | 10 | Open Q&A and peer exchange | `docs/QA-PREP.md` | Peer sharing + drop 1-line hypothesis in chat |
| 18:55 | 12:55 | 5 | Value-first close + homework + David wrap-up | `fpvc.gtmadviser.com`, `https://cal.com/emanuel-morhard/30min` | Save repo/page link; commit to 1 experiment |

---

## Block-by-block plan

### 17:00 to 17:08 (8 min) | Welcome, rules, warm-up
- **What happens:**
  - `17:00` David welcomes the portfolio (2 min), sets context on why GTM engineering matters right now, hands to Emanuel.
  - `17:02` Emanuel 1-line intro (GTM engineer/advisor; built GTM engines with teams like Dash0 and Fonio), house rules: cameras optional, chat always open, interrupt with questions anytime, everything shared stays live on `fpvc.gtmadviser.com`.
  - `17:04` Chat warm-up prompt (paste into Meet chat):
    `One line in chat: Company | Who you sell to | Current outbound channel (or "none yet")`
  - `17:06` Quick Meet poll (3 questions, 60 seconds total):
    1. Do you have an outbound motion running today? (Yes / Testing / Not yet)
    2. Do you have a dedicated GTM engineer or outbound hire? (Yes / Founder-led / Agency)
    3. Do you use Claude Code or Codex weekly? (Yes / Browser AI only / Neither yet)
- **Why this matters:** Chat answers give Emanuel real companies to pick for Live Demo 1 and the room-map hero moment.
- **Fallback:** If chat is slow, call on a pre-known portfolio company archetype (MSPs or claims) or start directly with the default demo case (Neels AI). If Meet polls are unavailable, run 1/2/3 voting in Meet chat.

### 17:08 to 17:20 (12 min) | Hook, 6-stage map, KPI hierarchy, channel-follows-ICP
- **What Emanuel says/shows:**
  - `17:08` Core thesis: "The outbound playbook is commoditized. Everyone has the same list tools and the same LLM prompts. The edge is the system you engineer around signals, quality gates, and iteration."
  - `17:10` Screen share `demos/mock-campaign-dashboard.html` (explicitly label it as illustrative sample data, not a product claim). Walk through the 6 stages:
    1. Signal (why now?)
    2. Enrich (company, personas, context)
    3. AI relevance + message (hypothesis, not generic spam)
    4. Sequence with quality gates (LinkedIn-first + email, paused before review)
    5. Nurture (loop over time, not one-and-done)
    6. Feedback loop (replies, meetings, pipeline feed back into signals and ICP)
  - `17:14` Metric hierarchy (optimize closest to money):
    1. Opportunities per 1,000 reaches
    2. Opportunities per reply
    3. Positive reply rate
    4. Raw reply rate (last; beware the reply-vanity trap). Never optimize open rates.
  - `17:16` Real-world anchor: share 2 to 3 verified campaign numbers `[REAL NUMBER: ask Emanuel - fill 2-3 real campaign metrics from Fonio/Dash0/Forgent/Emidat before 17:00]`.
  - `17:18` Channel follows ICP story: the fax-to-tax-advisors / pharmacies example (`demos/fax-channel-mini-demo.md`). Tax practices and medical offices still run fax for official workflows, almost no pitches arrive there, and a Day 0 fax followed by Day 1 phone/LinkedIn/email creates an unfair pattern interrupt. Note: keep it framed as a general tax-tech / pharmacy story, not calling out any attendee.
- **Audience action:** Drop one surprising channel or bottleneck in chat.
- **Fallback:** If browser fails to render the HTML mock, narrate the 6 stages directly from `CLAUDE.md` or `fpvc.gtmadviser.com`.

### 17:20 to 17:45 (25 min) | Live Demo 1: Signal to gated message (Claude Code)
- **What Emanuel says/shows:**
  - `17:20` Honest framing up front: "This repo runs Signal, AI Relevance, and Gated Copy live. Enrichment waterfalls, CRM sync, nurture, and the feedback loop live in Clay and your CRM. I will show you what runs live and talk straight about what stays manual or external."
  - `17:22` Optional 2-minute interactive hero moment (`demos/room-map-prompt.md`): grab 3 to 5 chat one-liners from the warm-up, run the room-map prompt live to output ICP + trigger + best channel for each. Ask one volunteer if they want to be the live target; default to **Neels AI** (IT MSPs) if no volunteer jumps in.
  - `17:25` Follow `demos/LIVE-SCRIPT.md` step by step in Claude Code:
    - Step 1 (5 min): Account research on one real target MSP (`prompts/account-research.md`) with cited URLs and "why now" trigger.
    - Step 2 (4 min): Decision-maker roles (COO, VP Service Delivery, Managing Director) and ICP-fit score (1 to 5) with reasoning.
    - Step 3 (5 min): Relevance hypothesis ("why this account, why this pain, why now").
    - Step 4 (6 min): Gated LinkedIn connection note, DM1, and 2-step email (`prompts/copy.md`). Check every single quality gate out loud: scenario first, un-reusable line 1, 50 to 70 words, zero em-dashes, zero fake stats, one soft ask, no guilt framing, soft opt-out only in P.S.
    - Step 5 (3 min): Briefly show how the same engine adapts to a slower enterprise buyer (`examples/case-inca.md`) and a deep-tech R&D buyer (`examples/case-polaron.md`) so the whole room sees their motion reflected.
- **Audience action:** Vote in chat on whether line 1 passes the "could this be sent to 10,000 people?" test; call out any fluff word to cut.
- **Fallback:** If Claude Code hangs, hits rate limits, or web fetch fails, immediately switch to the pre-run local file `examples/case-neels-ai.md` (and `examples/case-inca.md` / `examples/case-polaron.md`) and walk through the exact output with zero lost momentum.

### 17:45 to 18:00 (15 min) | Demo 2: List sourcing, waterfall enrichment, email infra, paused staging
- **What Emanuel says/shows:** Follow `demos/DEMO-2-LIST-AND-INFRA.md`.
  - `17:45` Sourcing 25 to 50 real decision-makers: show `data/icp.example.json` and `scripts/source_leads.py` (or the pre-built public sample list in `demos/DEMO-2-LIST-AND-INFRA.md`). Explain why small batches (25 to 50) beat 10,000-row blasts.
  - `17:48` Waterfall enrichment explained on screen:
    - Contact waterfall: Provider A -> validate -> if missing/invalid, fall back to Provider B -> validate -> Provider C.
    - Persona waterfall: look for primary persona first (e.g., VP Service Delivery), fall back to COO, then Managing Director.
    - Email verification: 100% of every list verified before send (Kitt, ZeroBounce, BounceBan for catch-alls); bounce rate above 2% pauses the campaign.
  - `17:52` Deliverability and burner infrastructure:
    - Never send cold email from the primary company domain.
    - Secondary lookalike domains (`.com`, redirecting to main site), 2 to 3 mailboxes per domain (2 is the clean default), 20 to 30 emails per mailbox per day, 2 to 3 weeks warm-up, SPF/DKIM/DMARC verified authoritatively.
    - Small niche ICPs (under a few hundred accounts, e.g., insurers or battery R&D): lead with LinkedIn + warm intros, not a 50-mailbox fleet.
  - `17:57` Paused staging dry run: show the exact `scripts/push_to_lemlist.py` payload and dry-run JSON for a **paused** campaign. Emphasize: never launch from a script, always inspect in the sequencer UI first.
- **Audience action:** Drop tool or deliverability questions in chat for quick answers or Q&A.
- **Fallback:** If any API call or network check fails, walk through the dry-run payload and sample table directly in `demos/DEMO-2-LIST-AND-INFRA.md`.

### 18:00 to 18:05 (5 min) | Break and Track Selection
- **What happens:**
  - 5-minute bio/coffee break.
  - Paste `https://fpvc.gtmadviser.com` (and repo URL if opened) into Google Meet chat.
  - Everyone picks their track before `18:05`:
    - **Track A (Browser only):** ChatGPT or Claude in the browser + copy-paste the 4 prompts from `fpvc.gtmadviser.com` (or `participant/PROMPTS.md`).
    - **Track B (Claude Code / Codex):** Clone the repo, open `claude` or `codex`, run the 4 prompts locally. No API keys needed for the sprint.
- **Fallback:** If the page URL is not yet live or someone cannot access GitHub, paste the 4 prompts from `participant/PROMPTS.md` directly into Google Meet chat.

### 18:05 to 18:35 (30 min) | Remote Hands-On Sprint (No Breakout Rooms Needed)
- **Format:** Everyone works silently or in optional chat pairs on THEIR OWN company, running the exact same 4 prompts (`participant/PROMPTS.md`) and logging outputs in `participant/WORKSHEET.md` (or a scratch doc). Emanuel keeps a visible timer or announces every checkpoint in voice + chat, answers questions live in chat, and runs 3 short hot-seat reviews at the end.
- **Fixed 5-minute checkpoint plan:**
  - `18:05 to 18:10` (Min 0-5) **Prompt 1: ICP + Trigger in 3 lines.** Best-fit vs worst-fit, buyer vs user, and one observable "why now" trigger. Checkpoint: paste your 3-line ICP + trigger in chat.
  - `18:10 to 18:17` (Min 5-12) **Prompt 2: Research 1 real target account.** Name one real prospect company; pull public signals with source URLs, "why now" trigger, 2 to 3 roles, and mark unknowns. Checkpoint: thumbs up in chat when you have a real trigger with a URL.
  - `18:17 to 18:25` (Min 12-20) **Prompt 3: Gated LinkedIn note + 2-step email.** Generate outreach from Prompt 2, then self-audit against the quality gates (50 to 70 words, scenario first, zero em-dashes, un-reusable line 1, one soft ask). Checkpoint: paste your best email touch 1 into chat.
  - `18:25 to 18:30` (Min 20-25) **Prompt 4: One experiment card.** Hypothesis, metric closest to money, sample size, channel, owner, review date. Checkpoint: finalize your 1-line hypothesis.
  - `18:30 to 18:35` (Min 25-30) **Live hot-seat feedback (3 volunteers x ~90 sec each, or 2 volunteers x 2.5 min).** Volunteer shares screen or Emanuel reads their pasted email from chat; quick live rewrite on line 1 and CTA; rest of room pastes outputs in chat for async feedback.
- **Optional chat pairing:** "If you want a peer to critique your email during Min 18-22, type `PAIR` in chat and swap drafts via direct message or thread."
- **Fallback:** If nobody volunteers to share screen at `18:30`, pick 2 pasted emails from the chat and do a live teardown on Emanuel's screen (strip fluff, tighten line 1, sharpen the soft ask).

### 18:35 to 18:45 (10 min) | From One-Off to System
- **What Emanuel says/shows:**
  - `18:35` **GTM engineer vs "AI SDR":** AI SDR tools promise full autopilot and usually fail on the last mile (ICP nuance, real signals, domain-specific voice, reply handling). Automate the plumbing (sourcing, waterfall enrichment, verification, CRM sync, draft staging). Keep strategy, signal selection, quality gates, and final launch human.
  - `18:39` **Free or cheap signals that beat cold lists:**
    1. Your existing LinkedIn connections and warm network
    2. People engaging with your founders' or competitors' posts
    3. Competitor followers and review commenters
    4. Anonymous website visitors (EU-friendly tools like Snitcher)
    5. Open job postings (e.g., hiring claims handlers, helpdesk techs, battery R&D)
    6. Tech stack changes (e.g., ConnectWise, Shopify, specific AI frameworks)
    7. Funding, product launches, M&A, leadership changes
    8. Event attendee lists (Luma pages, conference speaker/exhibitor rosters)
  - `18:43` **Weekly cadence:** One clean experiment per week. Preregister hypothesis, sample size, stop rule, and review date. Kill losers fast, scale winners, write down what you learned so the system compounds.
- **Audience action:** Drop one signal you can pull this week without buying a new tool.
- **Fallback:** This block is **Cut #1** if the session runs behind schedule (move the 3 key points into 60 seconds during Q&A).

### 18:45 to 18:55 (10 min) | Open Q&A and Peer Exchange
- **Format:** Open floor first, then seed peer exchange using 4 prepared questions tailored to the room's company mix (check your private participant sheet for individual names):
  1. **Practitioner peer (AI GTM engineering agency/team):** "What single workflow or signal is converting best for you right now that surprised you?"
  2. **Deep-tech / technical R&D buyers (materials / battery):** "When your buyer is a PhD or R&D director who ignores sales emails, what actually gets the first technical conversation?"
  3. **List-able mid-market vs slow enterprise (IT MSPs vs P&C insurers):** "How differently do you handle a 2,000-company listable market vs a 100-account enterprise market with 12-month cycles?"
  4. **First 30 days (early-stage / new to GTM engineering):** "If you are starting from zero tomorrow morning, what is the one bottleneck blocking your first 25 conversations?"
- **Chat closing prompt at `18:53`:** "Before we wrap, drop your one-line experiment hypothesis in the chat so everyone sees what others are testing this month."
- **Fallback:** Use `docs/QA-PREP.md` (20 pre-answered questions) if the room is quiet.

### 18:55 to 19:00 (5 min) | Value-First Close
- **What Emanuel says:**
  - Everything stays online on `fpvc.gtmadviser.com` and in the starter repo (prompts, examples, stack guide).
  - Homework: run the one experiment you just wrote down before the end of next week.
  - Open offer: "Send me your 1-line hypothesis or your first draft email and I will give you honest async feedback."
  - Soft P.S. only (no hard sell, no pitch): "If any team wants to go deeper on building out their engine, reply and we can grab 30 minutes (`https://cal.com/emanuel-morhard/30min`)."
- **David closes (1 to 2 min):** Thanks Emanuel and the portfolio, notes any follow-up channel.

---

## Cut list if running late

Apply cuts in this exact order so the hands-on sprint and Demo 1 never get squeezed:

1. **First cut (saves 10 min):** Cut the `18:35` "From one-off to system" block. Fold "GTME vs AI SDR" and "one experiment per week" into a 90-second transition at the end of the hands-on sprint.
2. **Second cut (saves 7 min):** Cut the second half of `17:45` Demo 2 (skip live script execution, show only the waterfall diagram, burner domain numbers, and the paused-campaign JSON payload in 8 minutes).
3. **Third cut (saves 5 min):** Trim the hot-seat reviews at `18:30` from 3 volunteers to 1 volunteer + 1 quick chat teardown.
4. **Never cut:** Live Demo 1 (`17:20`) and the core 25 minutes of hands-on prompting (`18:05 to 18:30`).

---

## Plan B if a live demo breaks

- **Claude Code / model latency or error:** Immediately open `examples/case-neels-ai.md` in the editor and walk through the exact pre-run research, trigger, roles, fit score, and gated messages. Say plainly: "I pre-ran the exact same prompt before the call so we don't wait on an API."
- **Web search blocked or slow:** Switch to `examples/case-inca.md` or `examples/case-polaron.md` (all claims already verified with URLs).
- **Blitz API / lemlist key missing or rate-limited in Demo 2:** Use the pre-built sample table and paused-campaign payload in `demos/DEMO-2-LIST-AND-INFRA.md`. Never debug `.env` or keys live on screen share.
- **Browser HTML mock fails:** Open `demos/mock-campaign-dashboard.html` directly from local disk (`file://...`) beforehand; if needed, fall back to the text diagram in `CLAUDE.md`.

---

## Plan B if Google Meet polls or breakout rooms are unavailable

- **No breakout rooms:** Already solved by design. The 30-minute hands-on runs in the main room with fixed 5-minute checkpoints, optional `PAIR` matching in chat, and 3 short main-room hot-seat screen shares.
- **No Meet polls (likely if Emanuel is not the Meet host):** Run instant chat voting instead. Paste:
  `Quick pulse in chat (reply with 3 letters, e.g. A-B-A):`
  `1) Outbound today? A=Running, B=Testing, C=None`
  `2) GTM owner? A=GTM hire, B=Founder-led, C=Agency`
  `3) AI tools? A=Claude Code/Codex, B=ChatGPT/Claude web, C=Neither`
- **Screen-share permissions restricted for attendees:** Ask volunteers to paste their email draft or experiment card into Meet chat, then Emanuel pastes it into a clean local Scratchpad window on Emanuel's shared screen and edits it live.

---

## One-page facilitator checklist

### T-60 minutes (16:00 CET)
- [ ] Verify `fpvc.gtmadviser.com` preview/live URL loads cleanly on desktop and mobile.
- [ ] Decide repo visibility (keep private with invite or switch to public right before 17:00) and copy the final URL.
- [ ] Fill the 2 to 3 `[REAL NUMBER: ask Emanuel]` placeholders in `docs/TALK-TRACK.md`.
- [ ] Check Luma event comments for any last-minute participant topic requests.
- [ ] Open `demos/mock-campaign-dashboard.html` in a clean browser tab.
- [ ] Open a clean terminal in `/Users/egm/Documents/4_Biz/gtm-adviser/futurepresent/fpvc-gtm-engine` with `claude` ready.
- [ ] Confirm `.env` is NOT open in any editor tab and secrets will never appear on screen.

### T-15 minutes (16:45 CET)
- [ ] Turn on Do Not Disturb (macOS Focus mode); quit Slack, Mail, WhatsApp, Telegram, and calendar popups.
- [ ] Increase terminal and editor font size (18 to 20pt) so attendees on laptops can read every prompt.
- [ ] Close all tabs containing participant names (`PARTICIPANTS.md` stays off the shared screen).
- [ ] Have these 5 files pre-opened in tabs/splits: `demos/LIVE-SCRIPT.md`, `examples/case-neels-ai.md`, `demos/DEMO-2-LIST-AND-INFRA.md`, `demos/fax-channel-mini-demo.md`, `demos/CHEATSHEET.md`.
- [ ] Copy the chat warm-up prompt and the 3-letter pulse poll into a scratch note for 1-click pasting.

### T-0 (16:50 to 17:00 CET)
- [ ] Join Google Meet 10 minutes early to sync with David (confirm he does a 2-minute intro and whether Meet polls/screen share are enabled for attendees).
- [ ] Test audio, microphone, and single-window screen share (share one window or dedicated desktop, never the full desktop with notes).
- [ ] Start on time at 17:00 CET, keep energy high, stay value-first.
