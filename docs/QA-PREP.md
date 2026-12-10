# Q&A Prep: 20 Likely Questions and Sharp Answers

Grounded in GTM Adviser workshop materials (`uvc/DEMO.md`, `RECOMMENDED-STACK.md`, `medialift-gtm-engine`, `agentic-gtm` skill references, and the START GTM workshop). Any point not directly sourced from those files is explicitly flagged.

---

### 1. What is the leanest, lowest-cost MVP stack to start tomorrow?
HubSpot (free CRM) + lemlist (email + LinkedIn in one sequencer) + one data provider (AI Ark or Prospeo, or BlitzAPI for larger pulls) + Kitt for email verification + Zapmail (or Dynadot + Google Workspace) for 3 to 5 burner domains. You do not need Clay on day one if you are comfortable running Claude Code or simple scripts. *(Source: START GTM workshop, `RECOMMENDED-STACK.md`)*

### 2. How much does a minimal outbound stack cost per month?
For a lean early-stage setup (5 secondary domains at ~$10 to $15/year each, 10 to 15 mailboxes, one sequencer like lemlist or Instantly, one data source, and email verification), expect roughly $250 to $500 per month before any Clay subscription. Scaling volume or adding Clay and multiple enrichment tools pushes it to $800 to $2,000+ per month. *(Note: exact current vendor pricing tiers change frequently; `[Unverified current vendor pricing - confirm before citing exact monthly totals]`)*

### 3. Should we use Clay or build a repo with Claude Code / Codex?
Use a repo + Claude Code/Codex when you want fast iteration, versioned prompts, zero-seat-cost workflows, and deterministic scripts connected to APIs (or Supabase as your warehouse). Use Clay when a non-technical operator needs a visual spreadsheet UI with 50+ built-in waterfall enrichments out of the box. Many strong teams use both: repo for strategy, copy gates, and custom scraping; Clay for visual enrichment waterfalls. *(Source: START GTM workshop, `uvc/DEMO.md`, `agentic-gtm`)*

### 4. What are the real email deliverability rules in 2026?
Never send cold email from your primary domain. Buy lookalike `.com` secondary domains redirecting to your main site, verify SPF, DKIM, and DMARC authoritatively, put 2 mailboxes per domain (3 max), warm them for 2 to 3 weeks (minimum 14 days, score 90+), and send 20 to 30 emails per mailbox per day with an 8 to 12 minute gap. Verify 100% of every list before sending, and pause any campaign whose bounce rate crosses 2%. *(Source: `agentic-gtm/skills/audit-deliverability/SKILL.md`, START GTM workshop)*

### 5. What if a burner domain gets burned? Can I recover it?
Usually it is not worth trying to recover a burned domain because you keep paying monthly mailbox fees while it sits idle. Judge burn at the domain level only after at least 80 sends and cross-check live replies so you do not retire a healthy domain on a short-window false positive; if truly burned, retire it and spin up a fresh domain (around $10 to $15/year) and warm new mailboxes. *(Source: START GTM workshop, `agentic-gtm/skills/audit-deliverability/SKILL.md`)*

### 6. Is cold email legal in Germany and the EU vs the US?
*(Operating note, not legal advice: always confirm with counsel per market.)* In the US, B2B cold email under CAN-SPAM is broadly permitted if you identify yourself accurately and honor opt-outs. In Germany, unsolicited commercial email is restricted by section 7 UWG with a narrow B2B exception, and recipients or competitors can send costly cease-and-desist letters (legal and medical verticals are especially litigious); GDPR also requires documenting legitimate interest, using business contact data only, maintaining a suppression list, and honoring opt-outs immediately. LinkedIn does not carry the same statutory email ban, which is why LinkedIn-first sequences are strongly favored in DACH. *(Source: `agentic-gtm/skills/write-outreach/references/dach-pack.md`; US CAN-SPAM summary `[General legal background - not legal advice]`)*

### 7. Are "AI SDR" tools worth buying right now?
Be skeptical of fully autonomous end-to-end AI SDR tools. Plumbing tasks (sourcing, waterfall enrichment, email verification, CRM updates, first-pass drafts) automate cleanly, but the last mile (sharpening the ICP, picking non-obvious triggers, writing copy that passes buyer skepticism, and handling nuanced replies) still requires an internal GTM engineer, a sharp founder, or a specialized operator. *(Source: START GTM workshop)*

### 8. How risky is LinkedIn automation, and how do you stay safe?
LinkedIn enforces platform limits (typically around 20 to 30 connection requests per day per account, depending on account age and activity) and can restrict aggressive accounts. Use safer cloud sequencers like HeyReach or lemlist, keep daily caps conservative, lead from real founder profiles (which typically see 20 to 40% acceptance rates in B2B), withdraw unaccepted invites after 7 days, and prioritize high-signal targets over bulk blasting. *(Source: START GTM workshop, `agentic-gtm/skills/write-outreach/references/copy-rules.md`, `RECOMMENDED-STACK.md`)*

### 9. Should LinkedIn connection requests include a note or be blank?
Default to a bare invite with no note when building a high-value ICP network, because blank founder invites often achieve higher acceptance rates; then send a short, specific DM (under 40 words) after they accept. Treat a messaged invite (under 300 characters, no pitch) as a challenger variant to A/B test, especially when you have a strong shared anchor like an event. *(Source: START GTM workshop, `agentic-gtm/skills/write-outreach/references/copy-rules.md`)*

### 10. Should we hire an internal GTM engineer or work with an agency?
If you have not proven a repeatable pitch on 5 to 10 real conversations yet, neither an agency nor a full-time hire will fix positioning; stay founder-led first. Once you have a clear ICP and offer, an experienced advisor or AI-native agency can build and validate the system faster in the first 60 to 90 days, while an internal GTM engineer makes sense once you have steady volume, CRM hygiene, and weekly experiments that need a dedicated owner. *(Source: `medialift-gtm-engine/CLAUDE.md`, David call transcript)*

### 11. How should we measure outbound performance? What are good benchmarks?
Rank experiments by opportunities per 1,000 reaches, then opportunities per reply, then positive reply rate, and raw reply rate last; never optimize open rates. Wait for at least 200 sends per arm before calling anything more than "too early" (500+ sends per variant for A/B comparisons). For cold email, 1% positive reply rate is good, 2%+ is great, and under 0.5% at 500+ sends means your list or angle is wrong, not your subject line. *(Source: `agentic-gtm/skills/review-outreach/SKILL.md`)*

### 12. What is the "reply-vanity trap"?
It happens when a high raw reply rate (say 5%+) hides zero positive replies or zero real pipeline, usually because curiosity-bait or awkward follow-ups provoke "not interested" or "remove me" responses, or because the sequencer counts out-of-office auto-replies as replies. Strip OOO and bounces from the denominator, classify replies into positive vs negative, and kill any campaign that harvests replies without buying intent. *(Source: `agentic-gtm/skills/review-outreach/SKILL.md`)*

### 13. Our total addressable market is tiny (100 to 300 enterprise accounts). Does GTM engineering still apply?
Yes, but the motion flips completely. Skip high-volume email farms; work account by account with deep research, map buyer vs user vs blocker, mine your team's LinkedIn connections for warm intro paths, monitor custom triggers (job postings, leadership moves, regulatory filings, events), and use the agent to prepare bespoke briefs and low-volume LinkedIn-first outreach. *(Source: `medialift-gtm-engine/CLAUDE.md`, `agentic-gtm`)*

### 14. How do you run outbound for slow, conservative enterprise buyers like P&C insurers?
Lead with formal tone (in DACH, always `Sie` with verified `Herr`/`Frau` salutations), zero hype, and peer-level proof (same vertical, same region, compliance readiness like GDPR and ISO27001). Anchor outreach to operational bottlenecks they feel right now (claims-handler hiring, new MGA program launches, profitability pressure) and ask for a low-friction first step rather than a 30-minute sales pitch in touch 1. *(Source: `agentic-gtm/skills/write-outreach/references/dach-pack.md`, `copy-rules.md`)*

### 15. How do you reach technical buyers like developers, AI builders, or R&D PhDs who hate cold email?
Do not send marketing emails with superlatives or generic pain questions. Lead with observable technical signals (GitHub repos, framework adoption, publications, patents, specific engineering job posts, product launches), offer self-verifiable proof (a benchmark, a live API credit, a technical walkthrough, or a specific observation from their stack), and meet them on LinkedIn, GitHub, X, or niche events rather than high-volume email. *(Source: `copy-rules.md`, START GTM workshop; developer-community channel emphasis `[General GTM practice - confirm with founder]`)*

### 16. How do we handle catch-all email addresses without wrecking bounce rates?
Run every list through a standard verifier like Kitt or ZeroBounce first, then route catch-all domains through a specialized catch-all verifier like BounceBan (or exclude unverified catch-alls altogether on new domains). Never guess emails or send unverified catch-alls from fresh mailboxes. *(Source: START GTM workshop, `RECOMMENDED-STACK.md`, `audit-deliverability`)*

### 17. Should we dump all scraped leads into HubSpot?
No. For larger markets, keep HubSpot clean as your pipeline source of truth and use Supabase (or local CSVs early on) as your intermediate data warehouse for scraped TAM, enrichment, and scoring. Push accounts and contacts into HubSpot only when they show intent, reply positively, or enter active sales qualification. *(Source: START GTM workshop, `agentic-gtm/README.md`)*

### 18. Should outbound come from the founder's name or an SDR?
At pre-seed and seed, founder-sent LinkedIn and email outperform SDRs dramatically because buyers actually accept founder invites and reply to peer-level notes. Once you have AEs or SDRs, let the GTM engineer run sourcing, enrichment, and burner infrastructure centrally, route only positive replies to sales reps, and switch to the rep's primary mailbox only after a meeting is booked. *(Source: START GTM workshop)*

### 19. How do we avoid sounding like AI-generated cold email?
Enforce a strict quality gate before anything is staged: open with a concrete, verifiable scenario instead of a product pitch; make line 1 impossible to reuse on 10,000 other companies; stay within 50 to 70 words; ban em-dashes, superlatives ("leading", "innovative", "seamless"), and cliché openers ("I hope this finds you well"); and apply the chat test: if you would not send that sentence to an acquaintance in a message, rewrite it. *(Source: `agentic-gtm/skills/write-outreach/references/copy-rules.md`)*

### 20. Can we use cold outbound to raise a VC fund from LPs (or for investor fundraising)?
For VC LP fundraising, cold outbound almost never works; LP decisions rely on curated warm intros and social trust, so spend your engineering effort on mapping your team's existing network and intro paths instead of cold sequences. For startup fundraising or investor updates, warm intros and signal-timed updates beat cold blasts for the exact same reason. *(Source: 20 Oct 2026 call with David Meiborg)*
