# Ready-to-Paste Lovable Prompt (Project `666537ff-6498-4d21-9be2-a706d6bcaec8` / `fpvc.gtmadviser.com`)

Paste the entire block below directly into the Lovable chat for project **FPVC GTM Adviser** (`666537ff-6498-4d21-9be2-a706d6bcaec8`, backed by `elnumae/revenue-engine-advisory`).

---

```text
Update this existing workshop web app for the futurepresent portfolio GTM engineering workshop (Thu 10 Dec 2026, 17:00-19:00 CET / 11:00-13:00 EST). Keep the exact existing dark design system, typography, Tailwind tokens, cards, and component structure. Do NOT add any backend, database, forms, or authentication. Make sure everything is mobile-first and responsive. Do not publish; I will review the preview first.

GLOBAL RULES (apply across every route: /, /tools, /slides, /stack, plus index.html, public/sitemap.xml, public/robots.txt):
1. Remove any leftover UVC-specific text if any remains anywhere ("Wed 1 July", "17:15", "Tanso", "uvc-gtm-engine", "uvc.gtmadviser.com"). Set all canonical URLs, OG URLs, sitemap.xml, and robots.txt references to https://fpvc.gtmadviser.com.
2. Never include any individual workshop participant names or personal details anywhere on any route. Use company-level, clearly labelled illustrative examples only.
3. No em-dashes anywhere in visible UI copy or page titles (including src/pages/Tools.tsx document.title: change "Modern GTM Tools — Your GTM Adviser" to "Modern GTM Tools | GTM Adviser").
4. Keep referral links strictly on the /stack route (StackPage.tsx) with a clear top disclosure banner ("Disclosure: These are Emanuel Morhard / GTM Adviser referral links. Some provide free credits or discounts and support free workshop resources. Use what fits or skip them."). Do not place referral links on the home page /.
5. Point all "Open the repo" buttons to https://github.com/gtmadviser/fpvc-gtm-engine (use a single REPO_URL constant so it is easy to swap if needed).

NAVIGATION (Navbar.tsx):
- Make sure the sticky header includes a prominent "Tonight's agenda" nav link pointing to #session, alongside "Hands-on" (#handson), "Playbook" (#learn), "Examples" (#examples), "Stack" (/stack), "Slides" (/slides), and "After tonight" (#connect). Keep mobile Sheet nav synced.

HOME PAGE (src/pages/Index.tsx) SECTION-BY-SECTION COPY UPDATES:

1. HERO (Hero.tsx):
- Badge: "futurepresent portfolio · GTM engineering · Thu 10 Dec, 17:00 CET"
- Headline: "Build your GTM engine" (keep the rotated lime "e" accent)
- Subtext (2 concise lines): "The outbound playbook is commoditized. The edge is the system you engineer around real signals, quality gates, and fast iteration. Two interactive hours for technical and B2B teams: live walkthrough, hands-on sprint on your own company, and peer exchange."
- Primary CTA: "Start the hands-on" (smooth scrolls to #handson)
- Secondary CTA: "Open the repo" (opens REPO_URL in a new tab)

2. CLIENT LOGOS STRIP (LogosStrip.tsx):
- Keep the existing approved client logos already in public/lovable-uploads/ (Dash0, Fonio, Emidat, Comstruct, and optionally Forgent, Productlane).

3. TONIGHT'S AGENDA (#session, ServicesGrid.tsx):
- Badge: "Tonight's agenda · Thu 10 Dec"
- Heading: "Two hours, live on Google Meet"
- Subtext: "Join via the Google Meet link inside your Luma invite (placeholder: [MEET LINK FROM LUMA]). Cameras optional, chat open throughout."
- Replace the 3-card summary with a clean, scannable agenda table showing BOTH CET and EST columns:
  * 17:00 CET | 11:00 EST | Welcome & warm-up (8m) | Host intro, quick pulse poll, 1-line company intros in chat
  * 17:08 CET | 11:08 EST | 6-stage engine & metrics (12m) | Signal-to-feedback map, KPI hierarchy closest to money, channel-follows-ICP story
  * 17:20 CET | 11:20 EST | Live Demo 1: Signal to message (25m) | Account research, "why now" trigger, relevance hypothesis, gated copy live in Claude Code
  * 17:45 CET | 11:45 EST | Demo 2: List & infra (15m) | 25 to 50 decision-makers, waterfalls, 100% verification, burner domains, paused staging
  * 18:00 CET | 12:00 EST | Break & pick track (5m) | Choose Track A (browser chat) or Track B (Claude Code / Codex)
  * 18:05 CET | 12:05 EST | Hands-on sprint (30m) | Run 4 prompts on your own company with 5-minute checkpoints and 3 short hot seats
  * 18:35 CET | 12:35 EST | From one-off to system (10m) | GTM engineer vs AI SDR, free and cheap signals, one experiment per week
  * 18:45 CET | 12:45 EST | Open Q&A & peer exchange (10m) | Practitioner exchange on technical buyers, enterprise cycles, and first 30 days
  * 18:55 CET | 12:55 EST | Wrap-up & next steps (5m) | One 14-day experiment as homework and async feedback offer
- Keep the "Before we start" checklist card underneath:
  * Open Claude or ChatGPT in a browser tab (Track A), or Claude Code / Codex in your terminal (Track B).
  * Pick one real target account you want to win this quarter.
  * Have one line ready for chat: Company | Who you sell to | Current outbound channel.

4. SIX-STAGE SYSTEM MAP (add compact 6-card grid between #session and #handson):
- Badge: "The system"
- Heading: "Six stages from signal to pipeline"
- Subtext: "Rank every experiment closest to money: Opportunities per 1,000 reaches > Opportunities per reply > Positive reply rate > Raw reply rate. Never optimize open rates."
- 6 compact cards:
  1) Signal: Start from an observable "why now" event (hiring, M&A, tech stack, launches, post engagers, events), not a static bought list.
  2) Enrich: Run persona and email waterfalls and verify 100% of contacts before sending.
  3) AI relevance + message: Form a 2-sentence relevance hypothesis first, then draft scenario-first copy through quality gates.
  4) Sequence with quality gates: LinkedIn-first plus burner-domain email, always staged paused until human review.
  5) Nurture: Non-responders re-enter on a fresh signal, never via repetitive "just checking in" bumps.
  6) Feedback loop: Feed replies, meetings, and pipeline back into ICP and signal scoring. Run one clean experiment per week.

5. HANDS-ON (#handson, HandsOn.tsx):
- Keep working Copy-to-Clipboard buttons (with "Copied" state) on every prompt card and every Track B terminal command.
- Track A (Browser only: ChatGPT or Claude) - update the 4 prompts verbatim:
  Prompt 1 - "ICP + Trigger in 3 Lines (Min 0-5)":
  "Act as a sharp B2B GTM engineer. Here is my company: [COMPANY NAME + URL]. We sell: [1 SENTENCE ON WHAT YOU DO AND THE PAIN YOU SOLVE]. Best-fit customers so far: [1 TO 3 EXAMPLES]. Worst-fit or stalled deals: [1 TO 2 EXAMPLES OR 'NONE YET']. Write our ICP and trigger in EXACTLY 3 concise lines: Line 1 (Who + Pain: vertical, size, buyer vs user, acute pain in their words), Line 2 (Why Now Trigger: one observable public signal and where to detect it), Line 3 (Channel + Motion: best channel for this buyer and account-based <300 accounts vs segment test 25-50/batch). Short sentences, no em-dashes, no invented statistics. Cite sources and mark unknowns."
  Prompt 2 - "Research One Named Target Account (Min 5-12)":
  "Using our 3-line ICP from Prompt 1, research this real target account from public sources only: [TARGET COMPANY + WEBSITE]. Return: 1) What they do (2 lines max), 2) 'Why Now' trigger from the last 12 months with URLs, 3) 2 to 3 target roles (name a person only if publicly verified, otherwise title only), 4) ICP-fit score (1 to 5) with reasoning and disqualifiers, 5) 2-sentence relevance hypothesis. Short sentences, no em-dashes, no invented stats. Cite sources and mark unknowns."
  Prompt 3 - "Gated LinkedIn Note + 2-Step Email (Min 12-20)":
  "Using ONLY the verified research from Prompt 2, draft for the primary persona: 1) LinkedIn connection note (under 300 chars, no pitch), 2) LinkedIn DM 1 (under 40 words, observation + soft question), 3) Email Step 1 (subject <= 5 words, body strictly 50 to 70 words, scenario first, un-reusable line 1, one soft ask, no calendar link, end with {{accountSignature}}, optional soft opt-out only in P.S., never guilt framing), 4) Email Step 2 (Day 4, same thread, empty subject, new angle, 40 to 65 words). Then run a Pass/Fail check on word count, zero em-dashes, zero invented stats, un-reusable line 1, and rewrite any failing line. Cite sources and mark unknowns."
  Prompt 4 - "One 14-Day Experiment Card (Min 20-25)":
  "Turn Prompts 1 to 3 into one 14-day outbound experiment card with: Hypothesis (1 sentence), Audience & sample size (25-50 contacts or 10-20 named ABM accounts), Primary channel & sequence length, Metric closest to money (opportunities/1k, opportunities/reply, or positive reply rate; never opens), Safeguard stop rule (pause email if bounce > 2%), Owner, Review date (14 days out), Decision rule (scale / iterate / kill), plus 3 concrete actions for tomorrow morning. Short sentences, no em-dashes. Cite sources and mark unknowns."
- Track B (Claude Code or Codex):
  1) Clone the repo: `git clone https://github.com/gtmadviser/fpvc-gtm-engine.git && cd fpvc-gtm-engine`
  2) Add keys (optional, not needed for tonight's sprint): `cp .env.example .env`
  3) Start the agent and run the sprint: `claude` / `Read CLAUDE.md and run the 4-step sprint from participant/PROMPTS.md for [company, product, buyer].`

6. THE PLAYBOOK ACCORDION (#learn, Learn.tsx):
- Keep the 9-item accordion style with this tightened copy:
  1. "1. Build a small, real list first" -> "Your market is a concrete list of organizations that can buy. Start with 25 to 50 real accounts from directories, LinkedIn, job boards, or an enrichment API. Small and verified beats 10,000 unverified rows every time."
  2. "2. Sharpen the ICP from best-fit vs worst-fit" -> "Compare your 3 best customers or conversations against 3 that looked right and stalled. Name the vertical, size, economic buyer, day-to-day user, and potential blocker (IT, security, legal). The gap between best and worst is your real ICP."
  3. "3. Signal: reach out when something says 'now'" -> "Stage 1. Look for an observable event from the last few months: specific open roles, M&A, new funding, leadership changes, tech stack adoption, post engagers, website visitors, or event attendee lists. Your first line comes straight from that signal."
  4. "4. Enrich with contact and persona waterfalls" -> "Stage 2. No single database covers every buyer, especially in Europe. Query Provider A, verify the email, fall back to Provider B, and verify 100% before sending. Run a persona waterfall too (exact operational owner -> COO -> Managing Director) so accounts never drop out empty."
  5. "5. AI relevance, not AI spam" -> "Stage 3. Force the model to write a 2-sentence relevance hypothesis before drafting copy: why this account, why this pain, why this week. Cite a source URL for every claim and mark unknowns so hallucinated facts never reach a prospect."
  6. "6. Channel follows ICP (and protect your primary domain)" -> "Stage 4. Match channel to buyer: LinkedIn-first and warm intros for small enterprise or technical ICPs; verified email plus LinkedIn for listable mid-market; GitHub/X and free API credits for developers; offline channels where buyers live. Never send cold email from your main domain: use lookalike .com secondary domains, 2 mailboxes per domain, 20 to 30 sends per mailbox per day, 2 to 3 weeks warm-up, verified SPF/DKIM/DMARC, and pause immediately above 2% bounce."
  7. "7. Write gated copy that reads human" -> "Keep emails to 50 to 70 words in 3 short paragraphs max. Open with their scenario, never a product pitch. Make line 1 impossible to send to 10,000 other companies. Zero em-dashes, zero invented stats, one soft ask, no calendar link in touch 1, and put any soft opt-out only in a P.S."
  8. "8. Nurture as a loop, not one-and-done" -> "Stage 5. No reply usually means bad timing, not a permanent no. Cap each burst at 4 to 7 touches, stop repeating features, and re-engage only when a fresh signal or genuinely useful technical proof appears."
  9. "9. Close the feedback loop on metrics closest to money" -> "Stage 6. Rank experiments by opportunities per 1,000 reaches, then opportunities per reply, then positive reply rate, and raw reply rate last. Never optimize opens. Wait for 200+ sends per arm before judging, beware the reply-vanity trap, kill losers fast, and run one clean experiment per week."

7. ILLUSTRATIVE EXAMPLE CASES & CHANNEL STORY (#examples, update NewChannels.tsx or add alongside it):
- Badge: "Worked examples · illustrative, public info only"
- Heading: "Same 6-stage engine, four different B2B motions"
- Small disclaimer banner: "Illustrative examples built from public company information only. Nothing has been sent or staged."
- 4 crisp cards:
  1) "Listable Mid-Market: AI Service Desk -> UK IT MSP (FluidOne)" -> "Signal: 9 acquisitions plus open L1 helpdesk and Service Desk Pod Manager roles explicitly running Halo ITSM. Motion: 25 to 50 contact segment test, LinkedIn-first + verified email."
  2) "Small-TAM Enterprise: AI Claims TPA -> German P&C Insurer (BarmeniaGothaer)" -> "Signal: +9.2% Komposit growth, post-merger service consolidation, and active Sachschaden hiring for peak events. Motion: Account-based (<200 accounts), formal German Sie, warm intros + LinkedIn."
  3) "Deep-Tech R&D: Materials AI -> European Battery R&D (Umicore Kokkola)" -> "Signal: Active Senior Scientist hiring for scientific computing, modelling, and AI-assisted battery materials R&D. Motion: Technical ABM, scientific peer tone, soft ask = blind test on sample microscopy data."
  4) "Channel Follows ICP: Fax to Tax Advisors (Fictional Example)" -> "Traditional German tax practices and pharmacies still run live fax machines while receiving almost zero pitches by fax. Sequence: Day 0 clean 1-page fax via API -> Day 1 phone call -> Day 1 LinkedIn -> Day 3 short email."

8. STACK SECTION ON HOME PAGE (Stack.tsx):
- Keep it neutral with zero referral links on /. Copy: "Start lean: CRM (HubSpot), one sequencer (lemlist or Instantly), one list source (AI Ark or BlitzAPI), 100% verification (Kitt), and 3 to 5 secondary domains. See the full tool list (with referral disclosures) on /stack."
- Button links to `/stack`.
- On `/stack` (StackPage.tsx): verify every referral link is intact and add a prominent top disclosure notice stating they are Emanuel Morhard / GTM Adviser referral links.

9. AFTER TONIGHT & ABOUT (Connect.tsx + add short Facilitator card above or inside):
- Facilitator card: "Emanuel Morhard, GTM Adviser" with 1 paragraph: "GTM engineer and advisor helping B2B startups turn outbound into a repeatable engineering system instead of manual guesswork. Built GTM engines with teams including Dash0, Fonio, Emidat, Comstruct, Forgent, and Productlane, and co-hosts GTMengineer.dev."
- Connect section:
  * Heading: "After tonight"
  * Body: "Everything on this page and in the starter repo stays live. Run one 14-day experiment next week, send me your one-line hypothesis, and I will give you honest async feedback. P.S. If you want to go deeper on your engine, reply or grab 30 minutes below."
  * Buttons: "Book 30 minutes" (https://cal.com/emanuel-morhard/30min), "LinkedIn" (https://www.linkedin.com/in/emanuel-morhard/), "Email me" (mailto:hi@gtmadviser.com).

Do not publish; I will review the preview first.
```
