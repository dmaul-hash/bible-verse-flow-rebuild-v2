# Growth Audit — #Bible (Verse of the Day) · v2

**Live:** https://dmaul-hash.github.io/bible-verse-flow-rebuild-v2/
**Prototype (opens straight to the phone):** https://dmaul-hash.github.io/bible-verse-flow-rebuild-v2/?open=proto

A Growth Audit for [#Bible — Verse of the Day](https://apps.apple.com/us/app/bible-verse-of-the-day/id1255711035) (Godward LLC): an overview with five ranked ideas, plus a clickable prototype of its onboarding and paywall rebuilt in the app's own design.

**This version is built from a December 2026 screen recording of the live app** — the current flow, which differs substantially from older third-party captures. It has no long quiz: splash → tracking prompt → welcome → four feature screens → notification time → three trial explainers → the "Choose your trial experience" paywall, about 27 seconds end to end.

## The five ideas

| # | Idea | Potential outcome |
| :-- | :-- | :-- |
| 1 | Give the close button a second ask — the $3.99 first month, shown on the X | ARPU +10–15% |
| 2 | Ask one question, then name the answer in the paywall headline | CR +15–20% |
| 3 | Move the reminder promise and the Godward app grid onto the paywall itself | CR +10–15% |
| 4 | Stop hiding the plan behind the "View All Plans" link | ARPU +10–15% |
| 5 | Ask for tracking after the first verse, not a second and a half after launch | CR +10–15% |

*Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps — not measured lift for #Bible.*

## Grounding

Everything in the prototype comes from the app's own screens or its App Store listing:

- **Paywall** (recorded): "Choose your trial experience", Free 7 Day Trial / $3.99 1 Month Trial, "Remind me before my trial ends", "View All Plans", 2M+ Users, 4.9 Star Rating, "No Payment Now", "Redeem 7 Days for $0.00", "7 days free, then $59.99/yr ($5/mo). Cancel anytime."
- **Apple purchase sheet** (recorded): Godward+, "#Bible - Verse of the Day Family Subscription", 1-week free trial starting today, $59.99 per year starting Dec 17 2026.
- **Trial explainers** (recorded, verbatim): "We offer 7 days free so everyone can enjoy #Bible, Bedtime Bible, and Godward Focus"; "You'll get a reminder 2 days before your trial ends."; "You'll get full access to every Godward app" with the six app tiles.
- **Feature screens** (recorded, verbatim): Today's Verse, Spread the Word, Bedtime Bible, Godward Focus, with their own artwork cropped from the recording.
- **App Store listing** (live, Dec 2026): 4.8★ from 14,000 ratings, no Editors' Choice badge. Note this differs from the 4.9★ the app claims in-app; both are reported rather than reconciled.
- Dark mode is a faithful approximation — the recording is light-mode only.

## Run locally

No build step. From this folder:

```bash
npx serve .
```
