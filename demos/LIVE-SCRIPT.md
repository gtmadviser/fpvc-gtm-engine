# Live Demo 1 Script: Signal to Gated Message (25 min)

- **Time slot:** 17:20 to 17:45 CET (11:20 to 11:45 EST)
- **Tool:** Claude Code (or Codex) opened inside `/Users/egm/Documents/4_Biz/gtm-adviser/futurepresent/fpvc-gtm-engine`
- **Default volunteer company:** Neels AI (AI service desk for M&A-driven IT MSPs) -> target account **FluidOne** (UK MSP)
- **If a volunteer from chat raises their hand:** swap the bracketed company/product lines below and run the exact same 4 steps live.

---

## Honest framing (17:20 to 17:22, 2 min)

Say this out loud before typing:
> "This repo runs **Signal -> Account Research -> Relevance Hypothesis -> Gated Copy** live. Waterfall enrichment, CRM sync, nurture, and feedback loops sit in Clay and your CRM, and I will talk through those honestly. No 'AI runs all of sales on autopilot' hype."

---

## Step 0: Interactive Room-Map Hero Moment (17:22 to 17:25, 3 min)

Open `demos/room-map-prompt.md`, copy 3 to 5 one-liners from the Google Meet chat warm-up, and paste into Claude Code to show a live ICP + trigger + channel table in under 2 minutes.

Pick one volunteer (or default to Neels AI -> FluidOne).

---

## Step 1: Account Research + "Why Now" Trigger (17:25 to 17:31, 6 min)

**Paste into Claude Code:**

```text
Read CLAUDE.md and prompts/account-research.md.
Our illustrative sender is Neels AI (AI service desk and operating system for large, M&A-driven IT MSPs; automates L1 ticket triage and approved fixes inside HaloPSA, ConnectWise, Autotask, NinjaOne, Datto).
Research FluidOne (UK IT MSP) from public sources only.
Output to output/live-demo-account.md:
1. Short account briefing (scale, PE/M&A history, PSA/RMM tech stack, hiring).
2. Cite a public URL for every factual claim.
3. Explicitly list unknowns as "Unknown".
4. Identify the sharpest "why now" trigger.
5. List 2 to 3 relevant roles (named person ONLY if publicly verified; otherwise title only).
6. Score ICP fit 1 to 5 with reasoning.
No em-dashes anywhere.
```

- **What to narrate while it runs:** Point out the guardrails in `CLAUDE.md` (URL per claim, mark unknowns, no invented stats). Highlight why a job posting that names the exact ITSM tool (`Halo`) + M&A growth beats a generic "I saw you are growing" opener.
- **Fallback if slow or web search fails:** Open `examples/case-neels-ai.md` (Sections 1 to 4) and walk through the pre-run research directly.

---

## Step 2: Relevance Hypothesis (17:31 to 17:35, 4 min)

**Paste into Claude Code:**

```text
Based ONLY on output/live-demo-account.md, write a 2-sentence relevance hypothesis answering:
1) Why this exact account?
2) Why this exact operational pain right now?
3) Why our product maps cleanly without forcing a stack migration?
Do not invent any metric. No em-dashes.
```

- **What to narrate:** "Notice we force the agent to articulate the hypothesis BEFORE writing copy. If the hypothesis sounds weak or generic, the email will be weak too. Fix the hypothesis first."
- **Fallback:** Show `examples/case-neels-ai.md` (Section 5).

---

## Step 3: Gated Outreach Copy + Live Quality-Gate Audit (17:35 to 17:42, 7 min)

**Paste into Claude Code:**

```text
Read prompts/copy.md and CLAUDE.md copy quality gates.
Using output/live-demo-account.md and the relevance hypothesis, draft:
1. LinkedIn connection note (under 300 characters, no pitch)
2. LinkedIn DM 1 (under 40 words, scenario + soft ask)
3. Email Step 1 (50 to 70 words, scenario first, un-reusable line 1, one soft ask, no calendar link, end with {{accountSignature}}, optional soft opt-out ONLY in P.S.)
4. Email Step 2 (Day 4, same thread, empty subject, different angle, 50 to 70 words)

Then print a Pass/Fail checklist auditing every single quality gate:
- Scenario first?
- Line 1 un-reusable?
- Word count strictly 50 to 70 words?
- Zero em-dashes?
- Zero invented stats?
- One soft ask, zero guilt framing?

Save to output/live-demo-copy.md.
```

- **Audience interaction (2 min):** Read Line 1 out loud and ask the chat: "Could this exact sentence be sent to 10,000 companies? Yes or no?" Ask the room to spot one word to cut so it reads like a human message.
- **Fallback:** Open `examples/case-neels-ai.md` (Sections 6 and 7).

---

## Step 4: Cross-ICP Contrast (17:42 to 17:45, 3 min)

Briefly open two pre-run files for 60 seconds each so enterprise and deep-tech founders in the room see how the exact same system adapts:

1. **Slow enterprise / German insurance (`examples/case-inca.md`):** BarmeniaGothaer AG. Point out formal German `Sie`, post-merger IT consolidation trigger, small TAM -> LinkedIn-first + warm intros, zero mass email.
2. **Deep-tech / technical R&D (`examples/case-polaron.md`):** Umicore Battery Materials (Kokkola AI modelling R&D role closing 13 Dec 2026). Point out zero marketing adjectives, scientific peer tone, soft ask = blind test on a sample micrograph.
3. *(Optional 20-second flash)* **Developer / AI-builder (`examples/case-seltz.md`):** Dust Series B -> lead with free API credits or a 50-query latency diff, not a discovery call.

---

## Timing & fallback summary

| Step | Target min | Cumulative | Fallback file |
|---|---:|---:|---|
| 0. Honest framing + Room map | 5 | 5 | `demos/room-map-prompt.md` |
| 1. Account research + trigger | 6 | 11 | `examples/case-neels-ai.md` (Secs 1-4) |
| 2. Relevance hypothesis | 4 | 15 | `examples/case-neels-ai.md` (Sec 5) |
| 3. Gated copy + audit | 7 | 22 | `examples/case-neels-ai.md` (Secs 6-7) |
| 4. Cross-ICP contrast | 3 | 25 | `examples/case-inca.md`, `examples/case-polaron.md` |
