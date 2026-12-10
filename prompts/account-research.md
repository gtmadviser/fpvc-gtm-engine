# Account and Deal Research

Goal: turn one named B2B target company into a **decision-ready briefing** with cited public sources, a concrete "why now" trigger, target roles, an honest ICP-fit score (1 to 5), and a 2-sentence relevance hypothesis.

Use public sources only (company site, newsroom, careers page, annual reports, press, GitHub, public LinkedIn pages). Cite a URL for every factual claim. Never invent statistics, quotes, or person names. Mark anything unverified as `Unknown`.

## Steps

1. **Confirm the entity.** Official website, HQ, geography, ownership/stage, and exact business unit (avoid mixing up subsidiaries or same-name companies).
2. **Firmographics (2 lines max).** What they do, who they sell to, rough size, and key markets.
3. **Find the "why now" trigger (last 12 months).** Look for concrete, dated signals:
   - Open job postings revealing operational pain or exact tech stack (e.g., PSA/RMM tools, claims handlers, computational R&D scientists)
   - M&A activity, post-merger integration, new funding, or facility expansion
   - Leadership changes (new CEO, COO, VP R&D, Head of Claims)
   - Annual report risk factors, product launches, or GitHub/technical releases
4. **Target roles (2 to 3 personas).** Identify the likely Champion, Economic Buyer, and Operational User. Include a named individual **only** if publicly verified with a URL; otherwise list the exact job title and note `Unknown (lookup needed)`.
5. **ICP-fit score (1 to 5).** Score honestly (5 = textbook ICP with live dated trigger; 1 = disqualified) with 2 lines of reasoning and clear disqualifiers or unknowns.
6. **Relevance hypothesis (2 sentences).** State why this exact account feels this exact pain right now and how your product fits without forcing unnecessary friction.

## Output (write to `output/account-<slug>.md`)

Include:
1. Account briefing (with URL per factual claim)
2. Unknowns (explicit bullet list)
3. "Why now" trigger (dated, sourced)
4. Target roles table (Priority, Role, Named person or Unknown, Why they care)
5. ICP-fit score (1 to 5) + reasoning
6. Relevance hypothesis (2 sentences)

Rules: short sentences, no em-dashes, no invented stats. Cite sources and mark unknowns.
