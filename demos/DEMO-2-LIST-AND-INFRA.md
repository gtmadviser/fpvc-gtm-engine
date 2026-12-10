# Demo 2: List Sourcing, Waterfall Enrichment, Email Infra, and Paused Staging (15 min)

- **Time slot:** 17:45 to 18:00 CET (11:45 to 12:00 EST)
- **Goal:** Show how a team moves from one researched account to 25 to 50 verified decision-makers and a safe, **paused** multichannel campaign without burning domains or spamming.
- **Safety note:** Nothing is created, pushed, or launched during this demo. All payloads below are dry-run examples using public company data only.

---

## Part 1: Sourcing 25 to 50 Real Decision-Makers (17:45 to 17:49, 4 min)

Show `data/icp.example.json` and `scripts/source_leads.py` side by side.

**Key point:** Your agent writes the structured ICP filter (`output/icp.json`), and a deterministic Python script queries the sourcing API (e.g., Blitz API or AI Ark). Always start with **25 to 50 contacts per hypothesis**, never 10,000.

**Example ICP config for European M&A-driven IT MSPs (`output/icp.json`):**

```json
{
  "label": "UK and EU Mid-Market IT MSPs (50-1000 staff)",
  "country_code": "GB",
  "industries": ["IT Services and IT Consulting"],
  "keywords": ["managed service provider", "MSP", "service desk", "HaloPSA", "ConnectWise"],
  "employee_range": ["51-200", "201-500", "501-1000"],
  "exclude_type": ["Nonprofit"],
  "job_title_include": [
    "Service Director",
    "Head of Service Desk",
    "VP Service Delivery",
    "Operations Director",
    "COO",
    "Managing Director"
  ],
  "job_title_exclude": ["Assistant", "Intern", "Recruiter", "Sales"],
  "job_level": ["C-Team", "VP", "Director"],
  "max_results": 30
}
```

**Illustrative public-data sample list (European IT MSPs with verified public service-desk signals):**

| Company | Country | Verified public signal | Target persona (role) | Source URL |
|---|---|---|---|---|
| FluidOne | UK | Hiring Level 1 Helpdesk + Camberley Service Desk Pod Manager on Halo ITSM; 9 acquisitions | Service Director - South / CEO (Paul Kahn) | `https://www.fluidone.com/careers/service-desk-pod-manager-camberley` |
| Ekco | Ireland / UK / NL | Hiring Service Desk Team Lead and 24/7 2nd Line ServiceDesk Engineer on ConnectWise | Head of Service Delivery / Service Desk Manager | `https://careers.ek.co/jobs/8705470-service-desk-team-lead` |
| Node4 | UK | Recruited Service Desk Manager leading ~55 staff across Derby and Stafford with AI/ITSM automation mandate | Head of Service Desk / COO | `https://www.linkedin.com/posts/chelseahart95_service-desk-manager-node4-activity-7394711486285193217-NEqD` |
| Littlefish | UK | Active M&A growth (Storm Technology 2024, Olt Consulting 2026) and service-desk operations | Service Delivery Director / Operations Director | `https://www.fluidone.com/careers` (note: Littlefish M&A per public search synthesis; confirm individual URL before outreach) |

*(In a live run with `BLITZAPI_API_KEY` in `.env`, running `python3 scripts/source_leads.py --limit 30 --dry-run` checks filter counts on page 1 before spending credits on email enrichment.)*

---

## Part 2: Waterfall Enrichment and Email Verification (17:49 to 17:53, 4 min)

Explain both waterfalls clearly:

### A. Contact & Email Waterfall (maximizes EU/US coverage)
```text
Target person (name + company domain + LinkedIn URL)
  -> Step 1: Query Provider A (e.g., AI Ark or BlitzAPI)
       -> Validated email? YES -> Keep & Stop
       -> Missing / invalid? -> Step 2: Query Provider B (e.g., BetterContact or FullEnrich)
            -> Validated email? YES -> Keep & Stop
            -> Catch-all domain? -> Step 3: Verify via BounceBan (or Kitt / ZeroBounce)
                 -> Deliverable? YES -> Stage for email + LinkedIn
                 -> Risky / unknown? -> Route to LinkedIn-only sequence (do NOT email)
```

### B. Persona Waterfall (avoids empty accounts)
```text
Target account
  -> Priority 1: Exact operational owner (e.g., "VP Service Delivery" / "Head of Service Desk")
  -> Fallback 2 (if company < 150 staff): "COO" or "Operations Director"
  -> Fallback 3 (if company < 50 staff): "Managing Director" or "Founder"
```

**Non-negotiable verification rules:**
- Verify **100% of every email list** before sending. Unverified lists bounce at 7% to 29% and burn domains quickly.
- **Hard stop rule:** if campaign bounce rate exceeds **2%** overall (or **5%** on any single mailbox), pause immediately and re-verify.

---

## Part 3: Email Infrastructure vs LinkedIn-First (17:53 to 17:57, 4 min)

| Parameter | Recommended standard | Why |
|---|---|---|
| Sending domain | Secondary lookalike `.com` domains (`getcompany.com`, `trycompany.com`), redirecting to main site | **Never** send cold email from your primary domain; protect customer, investor, and team email |
| DNS authentication | SPF, DKIM, DMARC + custom tracking domain, verified authoritatively | Missing or misconfigured DNS routes mail straight to spam |
| Mailboxes per domain | **2 mailboxes per domain** (3 max) | Keeps per-domain sending reputation clean |
| Daily sending cap | **20 to 30 emails per mailbox per day** (size fleet at 20), 8 to 12 min gap | Mimics normal human volume and avoids ESP throttling |
| Warm-up period | **2 to 3 weeks** before first cold send (minimum 14 days, warm-up score 90+) | Cold fresh mailboxes land in spam immediately |
| Small niche ICP (< 300 accounts) | **LinkedIn-first + warm intros** (founder accounts), low-volume tailored email | You do not need 20 burner domains to reach 150 insurers or battery R&D teams |

**Quick sizing example for a lean seed team:**
- 5 burner domains x 2 mailboxes = 10 mailboxes x 20 sends/day = **200 safe cold emails/day** (~1,000/week), which is plenty to run 2 clean 500-contact A/B experiments per week.

---

## Part 4: Paused Campaign Staging Dry Run (17:57 to 18:00, 3 min)

Show `scripts/push_to_lemlist.py` and the exact dry-run JSON payload (`output/sequence.example.json`) that would be staged into a **PAUSED** campaign. Never click launch in the demo.

```json
[
  {
    "type": "linkedinInvite",
    "delay": 0,
    "message": ""
  },
  {
    "type": "linkedinSend",
    "delay": 1,
    "message": "Thanks for connecting, {{firstName}}. Noticed you are hiring a Camberley Pod Manager and L1 engineers to keep Halo queues ahead of SLA. Are you looking at automating L1 triage inside Halo, or solving it with headcount right now?"
  },
  {
    "type": "email",
    "delay": 3,
    "subject": "Halo queues at Camberley",
    "message": "Hi {{firstName}},\n\nSaw FluidOne is hiring a Service Desk Pod Manager in Camberley alongside L1 helpdesk roles to keep Halo ticket queues inside SLA after nine acquisitions.\n\nWe build an AI service desk that runs inside Halo to triage tickets and execute technician-approved L1 fixes across acquired client environments, without changing your PSA stack.\n\nWorth a quick look at how it handles a sample Halo queue?\n\n{{accountSignature}}\n\nP.S. If service-desk automation is not on your radar this quarter, a quick \"no\" is totally fine."
  },
  {
    "type": "email",
    "delay": 4,
    "subject": "",
    "message": "Hi {{firstName}},\n\nDifferent angle on FluidOne's post-M&A setup: when you roll up regional MSPs like Orca IT, half the L1 drag comes from undocumented client quirks across Entra ID and M365.\n\nNeels learns straight from past Halo tickets and SOPs so technicians only approve the fix plan instead of digging for context.\n\nOpen to a 10 minute walkthrough on Halo?\n\n{{accountSignature}}"
  }
]
```

**Command (shown, NOT executed live without operator go):**
```bash
# Dry-run review first; only push to a PAUSED campaign after human sign-off
python3 scripts/push_to_lemlist.py --campaign cam_PAUSED_ID --steps output/sequence.json
```

**Closing punchline before the 18:00 break:**
> "Notice the guardrail: the agent drafts, the script stages into a paused campaign, and a human inspects every single variable and quality gate before anything is ever sent."
