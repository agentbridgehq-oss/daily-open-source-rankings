# The Open Source

The **Top 10 open-source projects most likely to blow up**, ranked and written up fresh every day.

## ⭐ Start here

1. **Read today's Top 10** — https://daily-open-source-rankings.netlify.app — every project on the list opens its live app or its GitHub repo in one tap.
2. **Create a free account** — https://daily-open-source-rankings.netlify.app/join.html — name + email, and the Top 10 lands in your inbox every morning. Free forever, no card, unsubscribe anytime.
3. **Grab the free Starter Stack** — 12 free tools that replace paid subscriptions, on the Stan store: https://stan.store/hunter82

## Latest Top 10 — December 4, 2026

**A free tool smaller than a photo just taught your AI to build real 3D models — and it doubled overnight.** The #1 tool today is a tiny 1.2 MB download that recreates Blender — the free program artists use to build 3D models — in a form AI can drive directly, so it can shape real 3D objects instead of just describing them. It went from zero to 6,684 fans in two days, the fastest rise this year, and it's done it twice. Also on the list: a free tool that runs AI models on the laptop you already own — no fancy graphics card needed — and Microsoft's own minimal AI helper, described in about 200 words. Every one is free, open source, and explained in plain English: what it does, why you'd want it, no tech degree needed.

Read the full list free: https://daily-open-source-rankings.netlify.app — a new Top 10 lands every morning. Subscribe on the site and it comes to your inbox.

1. **forma** — rebuilds the free 3D program Blender so AI can build real 3D models for you (+3,766 today) — https://github.com/wrong-nebula/forma
2. **orca** — run all your AI coding helpers from your phone or desktop, in one place (+2,306) — https://github.com/stablyai/orca
3. **Claude-BugHunter** — 85 add-ons that help your coding helper find security holes before hackers do (+1,170) — https://github.com/elementalsouls/Claude-BugHunter
4. **rea** — point your AI helper at any app and it explains how the app works (+1,080) — https://github.com/morluto/rea
5. **WSM** — run Mac apps on your Windows PC (+1,073) — https://github.com/mxhm11cr/WSM
6. **magnitude** — runs AI models on the laptop you already own, using your whole machine, not just the graphics card (+9,600 this week) — https://github.com/magnitudedev/magnitude
7. **firecrawl** — turns whole websites into clean text your AI helper can actually read (+966) — https://github.com/firecrawl/firecrawl
8. **ARTEX** — a self-hosted security checker that keeps the receipts for every finding (+811) — https://github.com/BaaRai/ARTEX
9. **superpowers** — a step-by-step method for building software with AI helpers (+704) — https://github.com/obra/superpowers
10. **FreeHand** — Microsoft's minimal AI helper: about 200 words of instructions, one tool, nothing else (+528) — https://github.com/microsoft/FreeHand

Want the step-by-step system for using AI to make money? That's on the Stan store: https://stan.store/hunter82

**Live site:** https://daily-open-source-rankings.netlify.app — an interactive station with an animated background, a slide-out side panel with an AI assistant that searches the full archive, and video screens that rotate every couple of hours — including the host, at work in the Operator Suite office.

## What's in this repo

- `index.html` — the interactive site (fixed video background, hamburger side panel, saved AI chats, scrolling articles)
- `data.js` / `editions.json` — every edition's article and Top 10 list, powering the site and the assistant
- `editions/` — static archive pages, one per day
- `answers/` — answer pages for the questions people ask search engines and AI assistants ("What's the best free alternative to ChatGPT?")
- `join.html` — the free-account / email signup page
- `about.html`, `privacy.html`, `thanks.html`, `styles.css` — the rest of the site

Media (the background video, the video screens, and the daily banner images) is served from the live site and is not stored in this repo.

## How it works

Every morning, the newest trending open-source projects from the last 24 hours are researched, ranked by star velocity, novelty, and usefulness, and written up in plain language — what each project does, why it matters, and who it is for. This repo updates itself with the new edition every day.

## Donations — Buy Me a Coffee (Stripe)

The gold ☕ Donate button (top bar) and the "Buy me a coffee" button in the support section both point at one config spot: the `DONATE_URL` constant at the top of the inline script in `index.html`.

- **Status (Nov 14, 2026): PLACEHOLDER.** `DONATE_URL` is `https://buy.stripe.com/REPLACE-WITH-DONATION-LINK` — it goes nowhere useful until the real link exists.
- **To go live:** after the Stripe account reconnect, create a Payment Link in the Stripe Dashboard (Payments → Payment Links), paste the URL into `DONATE_URL` in `index.html`, and redeploy. Donations then land in Ken's Stripe account. Never put a Stripe secret key in this repo.

## Banner spec (for the daily edition generator)

- Every daily banner is generated at **2400×1000** — one size, every day, so the archive grid and social crops stop jumping between aspect ratios.
- Brief each banner with the #1 project's domain (a subtle browser-window motif for a web-guidance day, a container motif for a runtime day) — same navy/gold palette, no text in the image (text breaks the social crops).

## Try these — free tiers and free trials

- **Meridian** — my AI receptionist for local businesses (never miss a call again). Free 7-day pilot, no setup fee: https://meridian-open.netlify.app — start the pilot here: https://buy.stripe.com/00wbJ30gdgYl9RWbSa7ok0B
- **Railway** — where I host my backends. New accounts start with free trial credit: https://railway.com?referralCode=j5Yo2Z
- **Beehiiv** — my newsletter runs on its free tier: https://www.beehiiv.com
- **GitHub** — free tier, hosts this repo and all my code: https://github.com

## My links

- **Stan Store** — my digital products: https://stan.store/hunter82
- **The AI Advantage newsletter** — free, twice a week: https://theaiadvantagenewsletter.beehiiv.com
- **Sell on Stan yourself** — my referral link: https://join.stan.store/hunter82

By Kenny Hunter — The AI Advantage. Also posted daily to X (@Ken98001712), YouTube (@TheAIAdvantage101), and TikTok (@hunter82kh).
