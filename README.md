# 55-Hour AI Marathon — Live Schedule Site

Single-page schedule site for the Black Friday / Cyber Monday marathon weekend
(Sat 28 Nov – Mon 30 Nov 2026), for **live.sifuyik.com**.

## What it does
- Full 20-session schedule (AI Money Farm, AI Mastery, AI Avatar Mastery,
  Facebook Monetization F.A.R.M., 4-Day Wealth Training Camp bonus)
- **Auto timezone:** detects each visitor's timezone from their device and
  converts every start time; a picker at the top lets them switch manually
  (choice is remembered). Sessions regroup under the viewer's local day.
- **LIVE NOW card:** countdown before the start, the live session with a
  progress bar while it runs, "up next" during the short gaps between
  streams, and an "ended" state after Monday 9:43 PM SGT. The live/next
  session is highlighted in the schedule and auto-scrolled into view.
- Watch buttons: OneStream website, Facebook, YouTube.
- Upgrade section: 50% off Annual Plan + Seeker Plan $391, ends Mon 30 Nov,
  CTA to yikchan.si.
- Theme colours taken from the OneStream hosted page
  (dark teal #14524E / #062A28 / #042624, gold #C89B6D, crimson #E81E4C, white text).

## Files
- `index.html` — the whole site (no build step, no backend)
- `CNAME` — live.sifuyik.com (GitHub Pages custom domain)

## Deploy (same as ig.sifuyik.com)
1. Create a GitHub repo (e.g. `yncacademy/marathon-live`) and push these files to `main`.
2. Repo Settings → Pages → deploy from `main` branch, root folder.
3. DNS for sifuyik.com: add CNAME record `live` → `<user>.github.io` (same as `ig`).
4. Wait for the HTTPS certificate, then open https://live.sifuyik.com

## Notes
- All session start/end times are hardcoded in Singapore Time (UTC+8) in the
  `SESSIONS` array at the top of the script in `index.html`. If a stream is
  rescheduled, edit that session's start/end there and re-push.
- Times were verified against the OneStream schedule built on 2026-11-27.
