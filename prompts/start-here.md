# Start Here: Company Brief

Goal: capture your company's context once in `output/brief.md` so every other skill writes directly for your product, buyer, and sales motion without re-asking the same questions.

Run this when `output/brief.md` does not exist yet.

## Short 3-round interview (5 minutes)

Ask one round at a time and wait for answers. If a URL is provided, read it first instead of asking basic questions. Never guess missing facts; mark them `Unknown`.

**Round 1: Product and stage**
1. What does your product do in one plain sentence a buyer would use?
2. Which specific operational pain does it solve?
3. Current commercial stage (paying customers, pilots, pipeline, or pre-revenue)?

**Round 2: Buyer and deal shape**
4. Name 2 to 3 best-fit customers or active conversations, and 1 to 2 that looked good on paper but stalled.
5. In a real deal: who uses it, who signs the budget, and who can block it (IT, security, legal, procurement)?
6. Roughly how many target accounts exist in your initial geography (under 300, 300 to 3,000, or 3,000+)?

**Round 3: Trigger, channel, and bottleneck**
7. What observable event tells you an account cares *this quarter* (hiring, M&A, tech stack, launch, compliance)?
8. Where do conversations currently stall (getting replies, reaching the right persona, converting replies to demos, long cycles)?
9. What is the lowest-friction first yes you can offer (blind technical test, 10-minute walkthrough, free API credits, bounded pilot)?

## Match the motion

| Market shape | Typical examples | Recommended first motion |
|---|---|---|
| **Small enterprise / deep-tech TAM (< 300 accounts)** | P&C insurers, battery/materials R&D, large enterprise | Account-based: deep research, warm intros, events, bespoke LinkedIn-first |
| **Listable mid-market B2B (300 to 5,000 accounts)** | IT MSPs, agencies, mid-market SaaS, logistics | Signal-triggered segment tests (25 to 50 contacts/batch), LinkedIn + verified email |
| **Developer / AI-builder ICP** | Search APIs, infra, dev tools | Signal-led (GitHub, launches, hiring), instant self-serve credits or benchmark diff |

## Write the files

1. `output/brief.md` (single source of truth for your company)
2. `output/icp.md` (3-line ICP + trigger card)
3. `output/icp.json` (filter config for optional sourcing scripts)

Summarize what you wrote in 5 bullets and ask: "What is wrong or missing?" Fix immediately, then move straight into `prompts/account-research.md` on one real target account.
