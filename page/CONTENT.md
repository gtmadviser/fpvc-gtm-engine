# Web Page Content for fpvc.gtmadviser.com

Final section-by-section English copy for the futurepresent portfolio GTM engineering workshop page. Ready to render on `https://fpvc.gtmadviser.com`.

---

## 1. Hero

- **Badge:** `futurepresent portfolio · GTM engineering · Thu 10 Dec, 17:00 CET`
- **Headline:** `Build your GTM engine`
- **Subtext (2 lines):**
  The outbound playbook is commoditized. The edge is the system you engineer around real signals, quality gates, and fast iteration.
  Two interactive hours for technical and B2B teams: live system walkthrough, hands-on sprint on your own company, and open peer exchange.
- **Primary CTA:** `Start the hands-on` (scrolls to `#handson`)
- **Secondary CTA:** `Open the repo` (`https://github.com/gtmadviser/fpvc-gtm-engine`, note: update if visibility changes)

---

## 2. Tonight (Agenda, Prep, and How to Join)

- **Section label:** `Tonight's agenda`
- **Heading:** `Two hours, live on Google Meet`
- **How to join:** Join via the Google Meet link inside your Luma calendar invite (`[MEET LINK: paste from Luma event]`). Cameras optional, chat open throughout.

### Agenda table (CET and EST)

| CET | EST | Block | What happens |
|---|---|---|---|
| 17:00 | 11:00 | Welcome & warm-up (8 min) | Host intro, quick pulse poll, and 1-line company intros in chat |
| 17:08 | 11:08 | The 6-stage engine & metrics (12 min) | Signal-to-feedback map, KPI hierarchy closest to money, channel-follows-ICP story |
| 17:20 | 11:20 | Live Demo 1: Signal to message (25 min) | Account research, "why now" trigger, relevance hypothesis, gated copy live in Claude Code |
| 17:45 | 11:45 | Demo 2: List & infrastructure (15 min) | 25 to 50 decision-makers, contact/persona waterfalls, verification, burner domains, paused staging |
| 18:00 | 12:00 | Break & pick your track (5 min) | Grab water; choose Track A (browser chat) or Track B (Claude Code / Codex) |
| 18:05 | 12:05 | Hands-on sprint (30 min) | Run 4 prompts on your own company with 5-minute checkpoints and 3 short hot-seat reviews |
| 18:35 | 12:35 | From one-off to system (10 min) | GTM engineer vs AI SDR, free and cheap signals, one-experiment-per-week cadence |
| 18:45 | 12:45 | Open Q&A & peer exchange (10 min) | Practitioner exchange on technical buyers, enterprise cycles, and first 30 days |
| 18:55 | 12:55 | Wrap-up & next steps (5 min) | One 14-day experiment as homework and async feedback offer |

### Before we start (3 minutes)
- Open **Claude** or **ChatGPT** in a browser tab (Track A), or have **Claude Code / Codex** ready in your terminal (Track B).
- Pick **one real target account** you want to close this quarter.
- Have one line ready for chat: `Company | Who you sell to | Current outbound channel`.

---

## 3. The Six-Stage Map

- **Section label:** `The system`
- **Heading:** `Six stages from signal to pipeline`
- **Subtext:** Optimize closest to money: **Opportunities per 1,000 reaches > Opportunities per reply > Positive reply rate > Raw reply rate**. Ignore open rates.

1. **Signal:** Start from an observable "why now" event (hiring, M&A, tech stack, launches, post engagers, events), not a static bought list.
2. **Enrich:** Turn a company name into verified contacts and context using persona and email waterfalls (verify 100% before sending).
3. **AI relevance + message:** Write a 2-sentence relevance hypothesis first, then draft scenario-first copy passing strict quality gates.
4. **Sequence with quality gates:** LinkedIn-first plus burner-domain email, always staged **paused** until a human reviews every variable.
5. **Nurture:** Non-responders re-enter when a new signal appears, never via repetitive "just checking in" bumps.
6. **Feedback loop:** Replies, meetings, and pipeline flow back into ICP and signal scoring. Run one clean experiment per week.

---

## 4. Hands-On (Two Tracks, Zero API Keys Required)

- **Section label:** `Hands-on`
- **Heading:** `Build on your own company in 30 minutes`
- **Subtext:** Both tracks run the exact same four prompts and require zero paid tools or API keys.

### Track A: Browser Only (ChatGPT or Claude)
Copy and paste these four prompts in order. Replace the bracketed placeholders with your own company and one real target account.

1. **Prompt 1: ICP + Trigger in 3 Lines (Min 0 to 5)**
   > Act as a sharp B2B GTM engineer. Here is my company: [COMPANY NAME + URL]. We sell: [1 SENTENCE ON WHAT YOU DO AND THE PAIN YOU SOLVE]. Best-fit customers so far: [1 TO 3 EXAMPLES]. Worst-fit or stalled deals: [1 TO 2 EXAMPLES OR "NONE YET"]. Write our ICP and trigger in EXACTLY 3 concise lines: Line 1 (Who + Pain: vertical, size, buyer vs user, acute pain in their words), Line 2 (Why Now Trigger: one observable public signal and where to detect it), Line 3 (Channel + Motion: best channel for this buyer and account-based <300 accounts vs segment test 25-50/batch). Short sentences, no em-dashes, no invented statistics. Cite sources and mark unknowns.

2. **Prompt 2: Research One Named Target Account (Min 5 to 12)**
   > Using our 3-line ICP from Prompt 1, research this real target account from public sources only: [TARGET COMPANY + WEBSITE]. Return: 1) What they do (2 lines max), 2) "Why Now" trigger from the last 12 months with URLs, 3) 2 to 3 target roles (name a person only if publicly verified, otherwise title only), 4) ICP-fit score (1 to 5) with reasoning and disqualifiers, 5) 2-sentence relevance hypothesis. Short sentences, no em-dashes, no invented stats. Cite sources and mark unknowns.

3. **Prompt 3: Gated LinkedIn Note + 2-Step Email (Min 12 to 20)**
   > Using ONLY the verified research from Prompt 2, draft for the primary persona: 1) LinkedIn connection note (under 300 chars, no pitch), 2) LinkedIn DM 1 (under 40 words, observation + soft question), 3) Email Step 1 (subject <= 5 words, body strictly 50 to 70 words, scenario first, un-reusable line 1, one soft ask, no calendar link, end with {{accountSignature}}, optional soft opt-out only in P.S., never guilt framing), 4) Email Step 2 (Day 4, same thread, empty subject, new angle, 40 to 65 words). Then run a Pass/Fail check on word count, zero em-dashes, zero invented stats, un-reusable line 1, and rewrite any failing line. Cite sources and mark unknowns.

4. **Prompt 4: One 14-Day Experiment Card (Min 20 to 25)**
   > Turn Prompts 1 to 3 into one 14-day outbound experiment card with: Hypothesis (1 sentence), Audience & sample size (25-50 contacts or 10-20 named ABM accounts), Primary channel & sequence length, Metric closest to money (opportunities/1k, opportunities/reply, or positive reply rate; never opens), Safeguard stop rule (pause email if bounce > 2%), Owner, Review date (14 days out), Decision rule (scale / iterate / kill), plus 3 concrete actions for tomorrow morning. Short sentences, no em-dashes. Cite sources and mark unknowns.

### Track B: Claude Code or Codex (Terminal)
1. **Clone the starter repo:**
   ```bash
   git clone https://github.com/gtmadviser/fpvc-gtm-engine.git && cd fpvc-gtm-engine
   ```
2. **Keys are optional (only needed later for live sourcing and paused staging):**
   ```bash
   cp .env.example .env
   ```
3. **Start your agent and point it at your company:**
   ```bash
   claude
   # or: codex
   # Then prompt: Read CLAUDE.md and run the 4-step sprint from participant/PROMPTS.md for [company, product, buyer].
   ```

---

## 5. The Playbook Accordion (9 Items, Plain English)

- **Section label:** `The playbook`
- **Heading:** `The whole machine, in plain English`
- **Subtext:** A field reference for technical, niche, and enterprise B2B teams.

1. **1. Build a small, real list first**
   Your market is a concrete list of organizations that can buy. Start with 25 to 50 real accounts from directories, LinkedIn, job boards, or an enrichment API. Small and verified beats 10,000 unverified rows every time.
2. **2. Sharpen the ICP from best-fit vs worst-fit**
   Compare your 3 best customers or conversations against 3 that looked right and stalled. Name the vertical, size, economic buyer, day-to-day user, and potential blocker (IT, security, legal). The gap between best and worst is your real ICP.
3. **3. Signal: reach out when something says "now"**
   Stage 1. Look for an observable event from the last few months: specific open roles, M&A, new funding, leadership changes, tech stack adoption, post engagers, website visitors, or event attendee lists. Your first line comes straight from that signal.
4. **4. Enrich with contact and persona waterfalls**
   Stage 2. No single database covers every buyer, especially in Europe. Query Provider A, verify the email, fall back to Provider B, and verify 100% before sending. Run a persona waterfall too (exact operational owner -> COO -> Managing Director) so accounts never drop out empty.
5. **5. AI relevance, not AI spam**
   Stage 3. Force the model to write a 2-sentence relevance hypothesis before drafting copy: why this account, why this pain, why this week. Cite a source URL for every claim and mark unknowns so hallucinated facts never reach a prospect.
6. **6. Channel follows ICP (and protect your primary domain)**
   Stage 4. Match channel to buyer: LinkedIn-first and warm intros for small enterprise or technical ICPs; verified email plus LinkedIn for listable mid-market; GitHub/X and free API credits for developers; offline channels where buyers live. Never send cold email from your main domain: use lookalike `.com` secondary domains, 2 mailboxes per domain, 20 to 30 sends per mailbox per day, 2 to 3 weeks warm-up, verified SPF/DKIM/DMARC, and pause immediately above 2% bounce.
7. **7. Write gated copy that reads human**
   Keep emails to 50 to 70 words in 3 short paragraphs max. Open with their scenario, never a product pitch. Make line 1 impossible to send to 10,000 other companies. Zero em-dashes, zero invented stats, one soft ask, no calendar link in touch 1, and put any soft opt-out only in a P.S.
8. **8. Nurture as a loop, not one-and-done**
   Stage 5. No reply usually means bad timing, not a permanent no. Cap each burst at 4 to 7 touches, stop repeating features, and re-engage only when a fresh signal or genuinely useful technical proof appears.
9. **9. Close the feedback loop on metrics closest to money**
   Stage 6. Rank experiments by opportunities per 1,000 reaches, then opportunities per reply, then positive reply rate, and raw reply rate last. Never optimize opens. Wait for 200+ sends per arm before judging, beware the reply-vanity trap, kill losers fast, and run one clean experiment per week.

---

## 6. Illustrative Example Cases & Channel Story

- **Section label:** `Worked examples`
- **Heading:** `Same 6-stage engine, four very different B2B motions`
- **Disclaimer:** All cases below are **illustrative examples built from public information only**. Nothing was sent or staged in any live campaign.

1. **Listable Mid-Market (AI Service Desk -> UK IT MSP)**
   - **Target:** FluidOne (PE-backed UK MSP, 9 acquisitions, hiring L1 helpdesk and a Camberley Service Desk Pod Manager explicitly running Halo ITSM).
   - **Motion:** Segment test (25 to 50 contacts/batch), LinkedIn-first + verified email.
   - **Why now:** Active Halo queue scaling under a newly appointed CEO without linear L1 headcount growth.
   - **Full worked file:** `examples/case-neels-ai.md` in the starter repo.

2. **Small-TAM Enterprise (AI Claims TPA -> German P&C Insurer)**
   - **Target:** BarmeniaGothaer AG (post-merger Komposit growth +9.2%, service-unit consolidation in Jan 2026, active hiring for Sachbearbeiter Sachschaden mentioning peak "Kumulzeiten").
   - **Motion:** Account-based (<200 accounts), formal German (`Sie`), warm intros + conferences + LinkedIn-first.
   - **Why now:** Expected 2026 nat-cat claims rebound while core IT is tied up in post-merger integration.
   - **Full worked file:** `examples/case-inca.md` in the starter repo.

3. **Deep-Tech R&D (Materials Science AI -> European Battery Materials)**
   - **Target:** Umicore Battery Materials, Kokkola R&D site (active Senior Scientist posting for scientific computing, modelling, and AI-assisted battery materials R&D).
   - **Motion:** Technical ABM, scientific peer tone, zero marketing adjectives, soft ask = blind test on a sample micrograph.
   - **Why now:** Public December 2026 hiring mandate to shift battery R&D toward AI-assisted, model-driven approaches.
   - **Full worked file:** `examples/case-polaron.md` in the starter repo.

4. **Channel-Follows-ICP Story: Fax to Tax Advisors (Fictional Example)**
   - **Concept:** Traditional German tax advisory practices and medical offices still run live fax machines for official workflows, while almost zero software pitches arrive by fax.
   - **Sequence:** Day 0 clean one-page fax via API referencing open hiring -> Day 1 phone call while the page is on the desk -> Day 1 LinkedIn connect -> Day 3 short formal email.
   - **Takeaway:** Before polishing subject lines, ask which uncrowded channel your specific buyer actually notices.

---

## 7. The Stack (Neutral Overview + Disclosure)

- **Section label:** `The stack`
- **Heading:** `Lean tools per stage (do not buy everything on day one)`
- **Body:** Start with a CRM (HubSpot), one sequencer (lemlist or Instantly), one list source (AI Ark or BlitzAPI), 100% email verification (Kitt), and 3 to 5 secondary domains. Add Clay, Trigify, or scraping once your first message converts.
- **CTA:** `View full stack & referral links` -> links to `/stack`
- **Note on `/stack` route:** Referral links live exclusively on `/stack` (and in `participant/STACK.md`), with a prominent top disclosure: *"Heads up: these are Emanuel Morhard / GTM Adviser referral links. Some include free credits or discounts and support free workshop resources. Use what fits or skip them."*

---

## 8. After Tonight (Value-First Close)

- **Heading:** `After tonight`
- **Body:**
  Everything on this page and in the starter repo stays available after the call.
  Pick one 14-day experiment from tonight's worksheet and run it next week. Send me your one-line hypothesis or your Touch 1 draft and I will give you honest async feedback.
  P.S. If your team wants to go deeper on building out your GTM engine, reply or grab 30 minutes below.
- **CTAs:**
  - `Book 30 minutes` -> `https://cal.com/emanuel-morhard/30min`
  - `Connect on LinkedIn` -> `https://www.linkedin.com/in/emanuel-morhard/`
  - `Email Emanuel` -> `mailto:hi@gtmadviser.com`

---

## 9. About & Client Logos

- **Section label:** `Facilitator`
- **Heading:** `Emanuel Morhard, GTM Adviser`
- **One paragraph:**
  GTM engineer and advisor helping B2B startups turn outbound into a repeatable engineering system instead of manual guesswork. Worked on GTM engines with teams including Dash0, Fonio, Emidat, Comstruct, Forgent, and Productlane, and co-hosts the GTMengineer.dev community.
- **Client logos strip (approved existing assets in repo):** Dash0, Fonio, Emidat, Comstruct (plus existing assets Productlane, Metodic, Forgent, Volulink already present in `public/lovable-uploads/`).
