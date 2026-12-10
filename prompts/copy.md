# Gated Outreach Copy (LinkedIn + 2-Step Email)

Goal: turn a verified account briefing and relevance hypothesis into a short, human, quality-gated multichannel sequence.

## Non-negotiable quality gates

Every message must pass all checks before you show it to the user:

1. **Scenario first, not product first.** Open with the prospect's concrete situation, never "Hi, we are the leading AI platform for..."
2. **Un-reusable line 1.** Line 1 must reference a verified, account-specific detail that could not be sent to 10,000 other companies.
3. **Length.** Email body strictly **50 to 70 words**, maximum 3 short paragraphs.
4. **Zero em-dashes.** Never use em-dashes in copy. Use periods, commas, colons, or parentheses.
5. **Zero invented stats or hype adjectives.** Ban "leading", "innovative", "seamless", "revolutionary", "10x", and any percentage without a cited source URL.
6. **One soft ask.** Answerable in a word or a short reply. No calendar links in Touch 1.
7. **Respectful close.** Never use guilt or "leave you alone" framing. If you include a soft opt-out, put it **only** in a `P.S.` below the signature.
8. **Signature placeholder.** Always end emails with `{{accountSignature}}`.
9. **Tone matches vertical.** Use formal `Sie` with verified `Herr`/`Frau` salutations for DACH insurance, tax, legal, and conservative enterprise; peer-level technical tone for R&D and developer buyers.

## Sequence deliverables

1. **LinkedIn connection note (optional challenger; default is a bare invite):** under 300 characters, tied to the verified trigger, zero pitch.
2. **LinkedIn DM 1 (after accept):** under 40 words, concrete observation + one soft question.
3. **Email Step 1:**
   - Subject line: 5 words max, lowercase, plain, no clickbait.
   - Body: 50 to 70 words (Hook -> What it is in one plain verb-first sentence -> Soft ask -> `{{accountSignature}}` -> optional `P.S.` opt-out).
4. **Email Step 2 (Day 4 or 5, same thread, empty subject):** 40 to 65 words, a **different angle** (never "just checking in" or repeating Step 1), one soft ask, `{{accountSignature}}`.

## Output (write to `output/campaign.md`)

Print the sequence followed by a Pass/Fail table checking every quality gate above. If any check fails, rewrite immediately before saving.
