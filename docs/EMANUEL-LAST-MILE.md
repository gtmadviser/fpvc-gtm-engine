# Emanuel's Last-Mile Checklist (Before 17:00 CET / 11:00 EST)

Everything below requires your decision, credentials, or live browser action. Nothing has been published, sent, or launched.

---

## 1. Web page (`fpvc.gtmadviser.com`) - 10 minutes
- [ ] Open Lovable project **FPVC GTM Adviser** (`666537ff-6498-4d21-9be2-a706d6bcaec8`, backed by `elnumae/revenue-engine-advisory`).
- [ ] Paste the full prompt from [`page/LOVABLE-PROMPT.md`](../page/LOVABLE-PROMPT.md) into Lovable chat.
- [ ] Replace `[MEET LINK FROM LUMA]` with the live Google Meet link (or keep "via your Luma calendar invite" if you prefer not to publish the Meet URL on the public web page).
- [ ] Review the preview on both desktop and mobile:
  - Confirm `"Tonight's agenda"` is in the sticky nav and shows CET + EST times.
  - Test the Copy buttons on all 4 Track A prompts and Track B commands.
  - Check `/`, `/slides`, `/tools`, and `/stack` to confirm zero UVC leftovers, zero participant names, and the referral disclosure banner at the top of `/stack`.
- [ ] Publish to `https://fpvc.gtmadviser.com` (domain already resolves `200`).

---

## 2. Repo visibility decision (`gtmadviser/fpvc-gtm-engine`) - 2 minutes
- [ ] Decide before 17:00 whether `https://github.com/gtmadviser/fpvc-gtm-engine` stays **private** (share access with attendees or rely on `fpvc.gtmadviser.com` for Track A) or switches to **public** right before the call so Track B participants can run `git clone https://github.com/gtmadviser/fpvc-gtm-engine.git`.
- [ ] Note: `internal/PARTICIPANTS.md` is gitignored and NOT in Git history, and no `.env` or CSV exists in the repo. Verify `git status` is clean before switching visibility if you decide to make it public.

---

## 3. Fill the 4 placeholders before 17:00 - 5 minutes
- [ ] **`[REAL NUMBER: ask Emanuel]`** in [`docs/TALK-TRACK.md`](TALK-TRACK.md) (and [`docs/RUN-OF-SHOW.md`](RUN-OF-SHOW.md) at 17:16): insert 2 to 3 real, verifiable campaign numbers from your own runs (e.g., LinkedIn-first vs email positive reply rate, Fonio/Dash0/Forgent result, or fax/postcard reply lift).
- [ ] **`[MEET LINK]`** in [`demos/CHEATSHEET.md`](../demos/CHEATSHEET.md) and (if desired) on `fpvc.gtmadviser.com`.
- [ ] **Luma comments:** check the Luma event page for any participant topic wishes posted today and note 1 to 2 to weave into Q&A.
- [ ] **Final repo URL decision:** confirm `https://github.com/gtmadviser/fpvc-gtm-engine` is accessible to Track B attendees (or hide Track B clone button until unlocked).

---

## 4. Optional local API key test (only if you want live sourcing in Demo 2) - 3 minutes
- [ ] Note: `/Users/egm/Documents/4_Biz/gtm-adviser/uvc/gtm-engine-starter/.env` did not exist locally, so Demo 2 is already fully self-contained with public-data examples and a dry-run paused payload in [`demos/DEMO-2-LIST-AND-INFRA.md`](../demos/DEMO-2-LIST-AND-INFRA.md).
- [ ] If you want to run `python3 scripts/source_leads.py --limit 25 --dry-run` live, copy `.env.example` to `.env` locally and paste your own `BLITZAPI_API_KEY` (never open `.env` on screen share). Never run `push_to_lemlist.py` against a live campaign during the session.

---

## 5. Screen-share & room setup (16:45 to 16:50 CET)
- [ ] Turn on macOS Focus / Do Not Disturb; quit Slack, Mail, WhatsApp, Telegram, and calendar alerts.
- [ ] Increase terminal + IDE font size to **18 to 20pt** so laptop viewers can read prompts cleanly.
- [ ] Keep `internal/PARTICIPANTS.md` closed on your shared screen (put it on a second screen or phone only).
- [ ] Open in clean tabs/windows:
  1. `demos/mock-campaign-dashboard.html` in a clean browser window
  2. `https://fpvc.gtmadviser.com` in a second tab
  3. Terminal in `/Users/egm/Documents/4_Biz/gtm-adviser/futurepresent/fpvc-gtm-engine` with `claude` launched
  4. Editor tabs: `demos/LIVE-SCRIPT.md`, `examples/case-neels-ai.md`, `demos/DEMO-2-LIST-AND-INFRA.md`, `demos/CHEATSHEET.md`
- [ ] Join Google Meet at **16:50 CET** (10 minutes early) to sync with David (confirm his 2-minute intro, whether Meet polls and attendee screen-share are enabled, and remember: never suggest cold outbound for VC LP fundraising).

---

## 6. URL verification notes (checked 10 Dec 2026)
- `https://github.com/gtmadviser/fpvc-gtm-engine`: returns `404` unauthenticated (expected while **private**).
- `https://fpvc.gtmadviser.com`, `https://uvc.gtmadviser.com`, `https://cal.com/emanuel-morhard/30min`, `https://gtmadviser.com`, `https://gtmskills.cc`: all `200 OK`.
- Referral links in `participant/STACK.md`: all verified `200 OK` on HEAD/GET except `https://try.gamma.app/lfcapblrlpt1`, which redirects properly to `https://gamma.app/?utm_source=ps...` where Cloudflare returns `403` to bare `curl` (loads normally in browser). Note: `https://get.lemlist.com/xq34wgkvqchh` returns `404` to `HEAD` (`-I`) and `200 OK` to `GET` (redirects cleanly to `app.lemlist.com/create-account?...`).
- Cited company URLs across `examples/case-*.md`: all verified `200 OK`.
