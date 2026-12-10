# Walkthrough: How a Modern B2B GTM Engine Fits Together

A practical overview of how an agentic GTM workspace runs end to end for niche, technical, and enterprise B2B startups.

**Honest framing:** this repository runs **Signal -> Account Research -> Relevance Hypothesis -> Gated Copy -> Paused Staging** directly on your machine. Waterfall enrichment at scale, CRM hygiene, multi-quarter nurture, and reporting sit in Clay, Supabase, and your CRM. A clean, quality-gated system beats a flashy "sales runs itself on autopilot" claim every time.

## The six stages

1. **Signal:** why this account, why this week? Open roles, M&A, funding, tech stack, post engagers, website visitors, event attendee lists.
2. **Enrich:** turn a raw company into roles, personas, and 100% verified contact data using contact and persona waterfalls.
3. **AI relevance + message:** form a 2-sentence relevance hypothesis first, then draft short, scenario-first copy passing strict quality gates.
4. **Sequence with quality gates:** LinkedIn-first + burner-domain email, always staged **paused** for human review before launch.
5. **Nurture:** non-responders re-enter when a fresh signal appears, not via endless "just checking in" pings.
6. **Feedback loop:** measure closest to money (opportunities per 1,000 reaches > opportunities per reply > positive reply rate > raw reply rate) and run one clean experiment per week.

## Full live scripts

- Demo 1 (25 min, Signal to Gated Copy): [`demos/LIVE-SCRIPT.md`](demos/LIVE-SCRIPT.md)
- Demo 2 (15 min, List Sourcing, Waterfalls, Infra, Paused Staging): [`demos/DEMO-2-LIST-AND-INFRA.md`](demos/DEMO-2-LIST-AND-INFRA.md)
- Channel-follows-ICP mini-demo: [`demos/fax-channel-mini-demo.md`](demos/fax-channel-mini-demo.md)
- Pre-run illustrative cases: [`examples/case-neels-ai.md`](examples/case-neels-ai.md), [`examples/case-inca.md`](examples/case-inca.md), [`examples/case-polaron.md`](examples/case-polaron.md), [`examples/case-seltz.md`](examples/case-seltz.md)
