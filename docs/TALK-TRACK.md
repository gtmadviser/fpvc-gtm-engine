# Talk Track: futurepresent GTM Engineering Workshop

Casual, confident, operator-to-operator English. Short bullets you can glance at while speaking. No pitch, no filler.

---

## 17:00 | Welcome & warm-up (8 min)

- "Thanks David, great to be here with everyone."
- "Quick 1-line intro: I am Emanuel, I run GTM Adviser, and I build outbound and GTM engineering systems with B2B teams like Dash0 and Fonio."
- "House rules: cameras optional, chat is always open, jump in with questions anytime. Everything we show tonight stays on `fpvc.gtmadviser.com` and in the starter repo."
- "Let's start with a 60-second pulse in the chat. Drop one line: your company, who you sell to, and your current outbound channel, or just write 'none yet'."
- "I am going to steal a couple of your answers in 15 minutes for the live demo, so the more specific you are, the more useful it gets."
- Run the quick 3-question poll (outbound running? GTM hire? Claude Code / Codex daily?) and read the room split out loud: "Great, we have early founder-led teams and people already running engines. Everything tonight works both in a browser chat and in Claude Code or Codex."

---

## 17:08 | Hook, 6-stage map, metrics, channel story (12 min)

- **Hook:** "Here is the shift we are seeing across B2B right now: the outbound playbook is commoditized. Everyone has Apollo or AI Ark. Everyone has ChatGPT. If you copy the generic playbook and blast 10,000 emails, you burn your domains and get ignored."
- "The edge today is the **system you engineer**: finding a real 'why now' signal, enriching with context, using AI for relevance instead of spam, gating quality before anything goes out, and closing the feedback loop."
- **Show `demos/mock-campaign-dashboard.html`:** "This is a visual mock with sample numbers so you can see the whole machine in one view. Six stages:"
  1. **Signal:** why this account, why this week?
  2. **Enrich:** turn a raw company into roles, personas, and verified contact data.
  3. **AI relevance + message:** form a real hypothesis before writing a single word.
  4. **Sequence with quality gates:** LinkedIn-first plus email, staged paused, checked before launch.
  5. **Nurture:** non-responders stay in a loop, not one-and-done.
  6. **Feedback loop:** replies, meetings, and pipeline tell you which signals and personas actually convert.
- **Metric hierarchy:** "Most teams optimize the wrong number. Never optimize open rates; open tracking is broken and hurts deliverability. Rank every experiment in this order:"
  1. **Opportunities per 1,000 reaches** (closest to money)
  2. **Opportunities per reply** (do replies actually turn into pipeline?)
  3. **Positive reply rate** (interested humans divided by delivered)
  4. **Raw reply rate** (last; beware the reply-vanity trap where clickbait gets lots of 'no thanks' replies and zero deals)
- **Real numbers anchor:**
  - `[REAL NUMBER: ask Emanuel - insert 1 real campaign metric, e.g., LinkedIn-first vs email positive replies per 1k or acceptance rate]`
  - `[REAL NUMBER: ask Emanuel - insert 1 real campaign metric from Fonio or Dash0 or Forgent]`
  - `[REAL NUMBER: ask Emanuel - insert 1 real fax or postcard campaign result, e.g., reply multiplier on pharmacies/tax practices]`
- **Channel follows ICP story (fax):** "One rule I repeat in every workshop: channel beats copy. Before you polish a single subject line, ask where your buyer actually pays attention."
  - "Example: for medical offices, pharmacies, or traditional German tax practices, everyone blasts their inbox and gets deleted. Those offices still keep a live fax machine for official communication with authorities and partners, and almost zero startup pitches arrive by fax."
  - "We built a fax API workflow: send a clean one-page fax on Day 0, then follow up by phone, LinkedIn, and email on Day 1 referencing it. Same message on cold email gets ignored; on the channel the ICP actually looks at, it breaks the pattern."

---

## 17:20 | Live Demo 1: Signal to gated message (25 min)

- **Honest framing:** "Before I touch the keyboard, let's be honest about what this repo does and does not do. Live right now, Claude Code will run **Signal -> Account Research -> Relevance Hypothesis -> Gated Copy**. Enrichment waterfalls, CRM sync, nurture, and feedback loops live in Clay and your CRM. A boring production system with quality gates beats a flashy 'AI runs all of sales on autopilot' demo."
- **Hero moment (2 min):** "Let's take 3 or 4 of your chat one-liners and map them live." Run `demos/room-map-prompt.md` so attendees see how fast an agent turns a 1-line description into ICP + trigger + channel.
- **Pick volunteer (default Neels AI):** "Who wants to be our live guinea pig for the next 15 minutes? Otherwise I will run it on an IT MSP AI service-desk example."
- **Walk through the 4 live steps (`demos/LIVE-SCRIPT.md`):**
  - **Account research:** "Notice the rule in `CLAUDE.md`: cite a public URL for every factual claim, and mark unknowns as unknown. No hallucinated stats."
  - **Why now trigger:** "Look for an observable event: open service-desk roles, a recent acquisition, PSA tool stack, or expansion news. Without a 'why now', you are just interrupting."
  - **Relevance hypothesis:** "Before writing copy, force the agent to state in two lines why this buyer cares this week."
  - **Gated copy:** "Now watch the quality gates. Check every line with me:"
    - Scenario first, not "Hi, we are an AI platform..."
    - First line un-reusable: could you send this exact sentence to 10,000 companies? If yes, kill it.
    - 50 to 70 words max.
    - Zero em-dashes. People spot AI copy in half a second.
    - Zero invented stats.
    - One soft ask, zero calendar links in touch 1.
    - Respectful close: never "then I'll leave you alone" guilt trips. If you want a soft opt-out, put it in a P.S.
- **Cross-ICP check (3 min):** "That was a clean mid-market listable ICP. What if you sell to 100 P&C insurers in Germany, or battery R&D directors? Same six stages, different motion." Briefly flash `examples/case-inca.md` (formal Sie, small TAM, LinkedIn + warm intros + deep research) and `examples/case-polaron.md` (technical proof, publication/patent/R&D trigger, zero marketing fluff).

---

## 17:45 | Demo 2: List sourcing, waterfall enrichment, email infra (15 min)

- "Okay, doing one account manually is cool. How do you turn that into 25 to 50 real accounts without burning your brand?"
- **Small batch first:** "Always start with 25 to 50 contacts per hypothesis. Never buy 10,000 leads before your message gets positive replies."
- **Sourcing:** Show `data/icp.example.json` and `scripts/source_leads.py` (or the sample list in `demos/DEMO-2-LIST-AND-INFRA.md`). "Your agent writes the JSON filter; a deterministic Python script pulls the list. No prompt-guessing for API calls."
- **Waterfall enrichment:**
  - "No single data provider covers everyone, especially in Europe. So you run a waterfall: query Provider A, verify the email, if missing or invalid fall back to Provider B, then Provider C."
  - "Same idea for personas: look for Head of Claims or VP Service Delivery first; if the company is smaller and doesn't have that title, fall back to COO or Managing Director."
- **Verification:** "Verify 100% of every email list before sending. Unverified lists bounce at 7 to 25 percent and destroy domains in a week. My hard stop rule: if a campaign bounces above 2 percent, pause immediately."
- **Deliverability and burner domains:**
  - "Rule number one: never send cold email from your primary company domain. Protect your main domain for customers, investors, and team emails."
  - "Buy lookalike secondary `.com` domains (`getcompany.com`, `trycompany.com`), redirect them to your main site, set up SPF, DKIM, DMARC, and verify them directly."
  - "Keep 2 to 3 mailboxes per domain (2 is safest), warm them up for 2 to 3 weeks, and cap sending at 20 to 30 emails per mailbox per day."
  - "And if your total market is only 150 enterprise accounts, do not build a 50-mailbox farm. Go LinkedIn-first from founder accounts, combine with warm intros, and send ultra-targeted emails."
- **Paused staging:** Show the dry-run lemlist payload in `demos/DEMO-2-LIST-AND-INFRA.md`. "Notice the guardrail: scripts only push into a **paused** campaign. A human reviews the leads and copy before anything ever goes live."

---

## 18:00 | Break (5 min)

- "Take 5 minutes for water or coffee. I just dropped `https://fpvc.gtmadviser.com` in the chat."
- "When we come back at 18:05, pick your track: **Track A** if you want to run the 4 prompts in ChatGPT or Claude in the browser, or **Track B** if you want to clone the repo into Claude Code or Codex. Both tracks produce the exact same 4 outputs on your own company, with zero API keys needed."

---

## 18:05 | Remote hands-on sprint (30 min)

- **Kickoff (`18:05`):** "30 minutes, no breakout rooms, everyone runs the same 4 prompts on their own company. Follow the 5-minute checkpoints I will drop in chat. If you get stuck, paste your question in chat and I will help live."
- **Checkpoint 1 (`18:05`):** "Prompt 1 (5 min): write your ICP + 'why now' trigger in 3 lines. Paste it in chat when done."
- **Checkpoint 2 (`18:10`):** "Prompt 2 (7 min): pick one real target company you actually want to close this quarter. Run the account research prompt. Make sure every claim has a URL and unknowns are marked."
- **Checkpoint 3 (`18:17`):** "Prompt 3 (8 min): turn that research into a LinkedIn note plus a 2-step email. Audit it against the quality gates: 50 to 70 words, no em-dashes, un-reusable line 1, one soft ask. Paste your Touch 1 into chat. Bonus: type `PAIR` if you want another founder to tear down your draft."
- **Checkpoint 4 (`18:25`):** "Prompt 4 (5 min): lock in one concrete experiment for the next 2 weeks. Hypothesis, metric closest to money, sample size, owner, review date."
- **Hot seats (`18:30`):** "Who wants 90 seconds of live feedback on their Touch 1? Share your screen or let me pull your draft from the chat." Give sharp, constructive rewrites focusing on cutting line 1 fluff, removing product jargon, and making the CTA frictionless.

---

## 18:35 | From one-off to system (10 min)

- **GTM engineer vs AI SDR:** "People ask me every week: can I just buy an AI SDR and forget about outbound? In my experience, no. Standard plumbing can be automated cleanly: list pulls, waterfalls, verification, CRM syncing, first drafts. The last mile (picking the right signal, knowing what a real buyer in your vertical cares about, passing quality gates, handling nuanced replies) still needs a sharp human or GTM engineer."
- **Free or cheap signals:** "Before you spend thousands on intent data, mine the signals sitting right in front of you: your team's existing LinkedIn connections, people liking or commenting on founder and competitor posts, competitor followers, website visitors, open job postings, tech stack changes, funding or M&A news, and event attendee lists like Luma."
- **Weekly rhythm:** "Treat outbound like engineering, not like a one-off campaign. Run one clean experiment per week. Write down the hypothesis and stop rule before you send. Review every Friday against opportunities and positive replies, kill what fails, scale what works."

---

## 18:45 | Open Q&A and peer exchange (10 min)

- "Let's open the floor. Questions on tools, deliverability, Germany/EU rules, technical buyers, or what is actually working in your own teams?"
- If needed, seed with the 4 room questions from `docs/RUN-OF-SHOW.md` so peers learn from each other (practitioner GTM workflow, deep-tech R&D buyers, listable mid-market vs enterprise insurance, first 30 days from zero).
- At `18:53`: "Last thing in chat before we wrap: drop your one-line experiment hypothesis so we can all see what is getting tested next week."

---

## 18:55 | Value-first close (5 min)

- "Everything from tonight stays live on `fpvc.gtmadviser.com` and in the repo: the prompts, the worked examples, the stack guide."
- "Your homework is tiny: run that one experiment you just wrote down."
- "If you want a second pair of eyes, email or DM me your hypothesis or your first email sequence and I will send you honest feedback."
- "And just as a quick P.S.: if any team wants to go deeper and build out their full engine together, reply and we can grab 30 minutes (`cal.com/emanuel-morhard/30min`). No pressure at all."
- "Thanks everyone, over to David to wrap up."
