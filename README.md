# Xgo Top 5 AI Breakthroughs of December — Something New to Learn

**A$20/month subscription — v1.3.2**

**What's new in v1.3.2 (Dec 2026):** Google Gemini (hosted) documented in a new `GEMINI.md` and in `config.example.json` — the correct `generateContent` API, `gemini-3.8-flash`, base `https://generativelanguage.googleapis.com/v1beta`, with an empty placeholder key only. Gemini 3 update: default model `gemini-3.8-flash`, pro option `gemini-3-pro`. This guide itself still runs fully offline and connects to nothing; Gemini is for buyers who want to try a frontier model themselves with their own key from Google AI Studio.

A single-file HTML learning app that explains, in plain words, the five biggest AI breakthroughs of the last two weeks before 1 December 2026, counted down from #5 to #1, as reported in the video *Top 5 AI Breakthroughs of December*.

## What is in it

- `top5-ai-breakthroughs.html` — the app: 9 separate pages (Home, #5, #4, #3, #2, #1, Almost made it, Quiz, Help), top menu + bottom navigation, Back to Home on every page.
- `README.md` — this file.
- `GEMINI.md` — Google Gemini (hosted) for buyers who want to try a frontier model themselves with their own key — endpoint, model, and honest limits.
- `config.example.json` — example settings only. No real data, no accounts, no keys.

## The countdown

- **#5 — AI chose its own science.** AI picking what to study, not just doing the studying.
- **#4 — AI designs the molecules of medicine.** AI designing new drug molecules.
- **#3 — AI is building AI.** AI systems helping to build the next AI systems.
- **#2 — The crack in the lock.** A reported weakness in the security that protects our data.
- **#1 — The Riemann Hypothesis, solved with an AI.** The most famous unsolved problem in mathematics, reported as solved with the help of AI.

Each page has the same shape: what happened in plain words, why it matters, what to learn next, and a "What to verify" note.

Also covered, in "Almost made it": SpaceX data centers in space, Neuralink, AI designs computer chips, two AIs whispering on one server, CellGemma (a virtual human cell), and Genie 4.

The Quiz page has 5 questions, one per breakthrough. Nothing is saved and nothing is sent anywhere.

## How to use it

Open `top5-ai-breakthroughs.html` in any web browser. No account, no internet connection, no installation. Works offline. Start at #5 and work down to #1.

## Google Gemini — try a frontier model yourself (v1.3.2)

Google Gemini is a hosted frontier model. This guide does not run
it — it is a static learning guide that works offline. But several
breakthroughs here come from Google's world (Google DeepMind's
CellGemma, in "Almost made it"), so `GEMINI.md` documents how a buyer
can try Gemini themselves with **their own** key from Google AI
Studio, through the `generateContent` endpoint at
`https://generativelanguage.googleapis.com/v1beta`
(`gemini-3.8-flash`).

What Gemini can do: multimodal text and image understanding, long
context, and fast replies. Default model `gemini-3.8-flash`, pro
option `gemini-3-pro`. What this guide does with it: nothing
directly — it points you to the right API and the honest limits, so
you can experiment yourself.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

Honest limits: this guide does **not** beat Gemini on raw capability,
model size, or scale. It is a learning guide, not a model. Xgo
wins on being a clear, simple, subscription guide you can learn from, with
the checking notes included. Live Gemini answers cost whatever Google
charges under your account, and they need the internet.

## Why Xgo

One file, works offline, no account, A$20/month subscription. Simple, readable, yours to keep. It does not beat big news or course platforms on scale or speed — it wins on being a clear, honest guide you can learn from, with the checking notes included.

## Honest limits — read this

- **This is a learning guide, not a news report and not proof.** It explains what the video reports. It does not confirm any of the claims.
- **#1, the Riemann Hypothesis, is the big one to check.** It is an extraordinary claim. It only counts as solved when independent mathematicians have checked every step of the proof and it has survived peer review. Until then, treat it as "reported, not yet confirmed." The video names Terence Tao and Scott Aaronson among its sources — watch what independent experts say, not just the announcement.
- The same caution applies to the other breakthroughs: check the original sources the video cites (Anthropic, OpenAI, Google DeepMind, the Financial Times, SpaceX / FCC filings, Neuralink, Terence Tao, Scott Aaronson, and the researchers' own posts and papers) before repeating any claim as fact.
- Original summaries, inspired by the video *Top 5 AI Breakthroughs of December* — this guide does not copy the video's script or text.
- No guarantee, and no claim to beat any big news or course platform on capability, scale, or speed. Dates are the last two weeks before 1 December 2026, as reported by the video.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Files (21 top-level entries)

`.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `API.md` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODE_OF_CONDUCT.md` · `CODEOWNERS` · `config.example.json` · `CONTRIBUTING.md` · `GEMINI.md` · `index.html` · `LICENSE` · `PRIVACY.md` · `README.md` · `SECURITY.md` · `SUPPORT.md` · `test.js` · `top5-ai-breakthroughs.html`

The app/demo files are the starting point; the support, privacy, security, licence, changelog and GitHub permission files explain the honest demo/starter limits and how to get help. Ask first / pull request only / only moelzy merges; never send passwords, card details or one-time codes. Where a subscription is shown, pay only through the official Stripe checkout link in this README (PayPal only once the owner confirms it is live).

## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Top 5 AI Breakthroughs uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: GEMINI.md — Google Gemini (hosted) for buyers who want to try a frontier model themselves with their own….
