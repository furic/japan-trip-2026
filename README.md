# 🇯🇵 Japan Trip 2026 — An AI-Planned Itinerary

[![Live Site](https://img.shields.io/github/deployments/furic/japan-trip-2026/github-pages?label=Live%20Site&logo=github&color=success)](https://furic.github.io/japan-trip-2026)
[![Made with Claude](https://img.shields.io/badge/Made%20with-Claude%20Sonnet-8A2BE2?logo=anthropic&logoColor=white)](https://claude.ai)
[![Assisted by Muse](https://img.shields.io/badge/Assisted_by-Muse-7C3AED?logo=meta&logoColor=white)](https://muse.ai)
[![Trip Completed](https://img.shields.io/badge/Trip-Completed_Dec_2026-2E7D55)](https://furic.github.io/japan-trip-2026)
[![Japan Trip](https://img.shields.io/badge/Japan-Oct%E2%80%93Dec%202026-DC143C)](https://furic.github.io/japan-trip-2026)
[![HTML](https://img.shields.io/badge/HTML-100%25-E34F26?logo=html5&logoColor=white)](https://github.com/furic/japan-trip-2026)


> **An experiment in AI-assisted personal travel planning**
> *Planned by Claude, travelled with Muse — from first search to confirmed bookings*

**Live itinerary →** [furic.github.io/japan-trip-2026](https://furic.github.io/japan-trip-2026)

---

## About This Project

This repository documents a real 40-day trip itinerary (Oct–Dec 2026) that was planned end-to-end in a single extended session with **Claude Sonnet** (Anthropic). No separate browser tabs. No manual research. No copy-pasting between apps.

During the trip itself (Nov 23 – Dec 7), the live assistance switched to **Muse** (Meta) — a deliberate choice, because I wanted a more proactive planner: Claude tended to wait for instructions, while Muse volunteered checks, options and next steps.

It was an experiment to answer one question:

> *Can an AI assistant handle the full complexity of personal logistics — research, comparison, booking assistance, communication, and documentation — without the human needing to context-switch?*

The trip is now complete (Nov 23 – Dec 7, 2026) — the verdict is in the [Post-Trip Verdict](#post-trip-verdict--what-worked-what-didnt-dec-2026) section below: the itinerary held up, and the failures were almost all stale live information rather than bad planning.

---

## What Claude Did

### 🔍 Research & Decision Making
- Researched ski season opening dates for Shiga Kogen, Madarao, and Hokkaido resorts
- Compared Shibu Onsen ryokans across platforms (じゃらん, Rakuten Travel, Booking.com, Agoda)
- Cross-referenced flight prices across Qantas, Cathay Pacific, HK Airlines, and HK Express
- Verified snow conditions with historical data and recent news

### ✈️ Booking Assistance
- Guided flight selection across 4 legs (MEL↔HKG, HKG↔HND/NRT)
- Navigated じゃらん (Japanese booking platform) including form-filling in Japanese
- Caught a critical issue mid-booking: the selected plan was a breast cancer survivor special — applicable surcharges would apply to a non-qualifying guest
- Helped complete Recruit ID registration (including handling Japanese-only character set errors)

### 📅 Calendar & Reminders
- Set 3 Google Calendar reminders via MCP integration:
  - Book Tokyo hotel (Sep 15)
  - Buy Shiga Kogen 5-day lift pass (Nov 1)
  - Book Shibu Onsen ryokan (Aug 1) ← nearly missed a Rakuten 20% coupon deadline

### 💬 Communication
- Sent the trip itinerary to a friend via Slack (MCP integration)
- Drafted WhatsApp-formatted messages for sharing

### 🗺️ Documentation
- Generated this HTML travel document with embedded Google Maps, verified place IDs, distance diagrams, and a full day-by-day itinerary
- Deployed to GitHub Pages

---

## Tech Stack (Claude's Toolbox)

| Tool | Used For |
|------|----------|
| Web Search | Flight prices, hotel reviews, ski resort schedules |
| Google Calendar MCP | Setting reminders |
| Slack MCP | Sending itinerary to contacts |
| Claude in Chrome MCP | Navigating じゃらん, filling Japanese forms |
| Google Places API | Verified map pins with real place IDs |
| GitHub | Hosting this page |

---

## The Itinerary

```
Oct 29  MEL → HKG  (QF29)
        ├── Macau home stay (~2.5 weeks)
Nov 23  HKG → Tokyo HND  (UO622)
        ├── Nov 24: Akihabara
        ├── Nov 25: Tokyo → Shibu Onsen (小石屋旅館)
        ├── Nov 26-30: Shiga Kogen skiing ⛷
        ├── Nov 28: Snow Monkey Park 🐒
        ├── Nov 29: → Yumoto Ryokan (湯本旅館)
        ├── Dec 1: 九湯めぐり (9 Onsen Bath Tour) ♨️
        ├── Dec 2: → Nagano City, Zenkoji Temple ⛩
        ├── Dec 3-4: → Tokyo
Dec 6   Tokyo NRT → HKG  (UO857)
Dec 7   HKG → MEL  (QF30, arrives 08:16)
```

---

## Reflections

This session validated a few things about using Claude as a personal assistant:

**What worked exceptionally well:**
- Maintaining full trip context across hundreds of messages without losing track
- Proactively catching issues (wrong booking plan, expired coupons, room type mismatches)
- Navigating foreign-language platforms natively
- Producing structured, reusable output (this HTML document)

**Current limitations:**
- Cannot handle final payment steps (by design — security boundary)
- MCP tool authentication sometimes requires manual setup
- Cannot upload files from the server environment to third-party hosts directly

**Overall verdict:** For trip planning specifically, Claude functions as a capable co-pilot that handles research, logistics, and coordination — reducing what would typically be 6–8 hours of planning to a single focused session.

## Post-Trip Verdict — What Worked, What Didn't (Dec 2026)

The trip ran Nov 23 – Dec 7, 2026: Melbourne → Hong Kong → Tokyo → Shibu Onsen / Shiga Kogen → Nagano → Tokyo → Hong Kong → Melbourne. Final cost ≈ AUD $7,509, tracked to the yen on the live site. This section covers only the AI assistant's part: planning the itinerary and changing it on the fly during the trip. The broad verdict: the AI-planned itinerary held up. The failures were almost all the same kind — the AI trusted information from days earlier instead of re-checking live state on the day.

Note on attribution: the itinerary was planned with Claude; the live assistance during the trip — including the failures listed below — was Muse.

### What worked

- **The overall structure survived contact with reality.** Flights, hotels, trains and the day-by-day plan ran on schedule, and the budget tracking (AUD $7,509 final) matched actual spending.
- **Skiing.** Four days at Kumanoyu, from first turns to carving an edge and landing a small jump; the resort choice and timing were right.
- **Shibu Onsen, Togakushi, Zenkoji, Matsumoto and teamLab** all went ahead as planned.
- **Tax refunds.** All four refund operators paid out (¥16,105 of ¥17,325 tax recovered), including the JPrefund refund that failed three times on cards and WeChat Pay before succeeding via Wise bank transfer. The fee comparison — Global Blue 2.2%, Smaregi 1.8%, JPrefund 1.4%, J-TaxRefund 0% of purchase amount — is on the live site.
- **Live help during the trip** — bookings, e-tickets, Japanese forms, translations and Xiaohongshu blog drafts — worked well, and the live itinerary site stayed current throughout.

### What didn't

- **Stale shop information.** A week-old plan sent me to Super Sports Xebio Shibuya Koen-dori for a Mizuno shoe deal — the branch had closed and become a W Concept store. I walked there for nothing. Lesson: verify a specific branch still exists and is open on the day; never trust a plan from days ago.
- **No cheaper transport options offered.** When time was ample, the AI defaulted to the fastest route. Matsumoto → Nagano: the slower option saved ¥1,200 for ~30 minutes extra, and I had to ask for it. Lesson: when time is ample and a slower option saves money, offer the choice instead of defaulting to fastest.
- **Ski resort status not checked.** Yokoteyama was closed for strong wind on Nov 29; the AI never checked lift status before I set out, so I walked there and found it closed. Lesson: check daily operating status before setting out, not after arrival.
- **Restaurant hours not checked.** Madume in Ochanomizu was recommended for ~15:15 and was closed for its afternoon break. Same root cause: no live hours check for an off-peak visit.
- **Shinkansen ticketing not explained in advance.** JR local ticket machines don't sell Shinkansen tickets; I went to the wrong machine at Nagano and missed the 09:30 Asama. Lesson: warn about separate machines and entrances before the traveller is standing in front of the wrong one.
- **Unverifiable walk-in.** A Nagano massage shop (BISEN) had no street sign, a keypad door and no intercom; I couldn't get in and gave up. Lesson: don't send someone to a walk-in without a confirmed reservation or entry code.
- **No advance warning about Yodobashi's different process.** Yodobashi's tax-free registration is done on an in-store machine, unlike the other operators which are handled by email/app — and the AI never flagged the difference in advance or told me to verify the registration had actually gone through. The ¥543 refund never entered Global Blue's system. The failure itself wasn't the AI's fault, but a heads-up beforehand would have been better.

### The pattern

Most failures above are the same failure: the AI planned from memory instead of verifying live state — open or closed, operating or not, still the same shop. The itinerary was right; the ground truth had moved. The Yodobashi point adds the other half: when a process differs from the usual one, flag it in advance so the traveller knows to be careful. For the next trip: re-check hours, status and existence on the day, offer the cheaper option when time allows, and flag anything that can't be verified — or that works differently from the norm — before sending someone there.

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Full interactive trip itinerary with maps, timeline, and budget |
| `README.md` | This file |

---

*Planned with [Claude](https://claude.ai) · Aug 2026 · Live trip assistance with Muse · Trip completed Dec 7, 2026 · Post-trip verdict added Dec 9, 2026*


