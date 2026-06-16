# Trial Terms

Negotiation prep for clinical data and R&D deals. A free, browser-based tool that helps you get ready for vendor, CRO, data, and offer conversations. It runs entirely in your browser, and nothing you type leaves the page.

**Live demo:** add your GitHub Pages URL here after you deploy, for example `https://cfl322py.github.io/trial-terms/`

## What it does

You name what you are negotiating, list the issues, and score how much each one matters to you and to the other side. The tool plots every issue on a strategic map: what to push on, what to trade away, where the core trades sit, and what is low stakes. It surfaces the interest behind each position, helps you plan for the moment the other side anchors high, and writes a short prep brief you can paste into your notes.

## Two modes

- **Guided mode (default).** Fully rule-based. No AI, no key, nothing leaves the page. Anyone who opens the link can use it.
- **AI mode (optional).** Paste your own Anthropic API key for a deeper read. The key stays in memory for the session and is never saved. Any key typed into a public web page is visible in that browser, so use a key with a low spending cap or stay in guided mode. The hosted demo is meant to run in guided mode.

## What it is built on

- **Getting to YES**, 2nd edition (Fisher, Ury, and Patton): interests over positions, options for mutual gain, objective criteria, and your best alternative.
- **The Shadow Negotiation** (Kolb and Williams): the parallel contest over positioning, and how to answer power moves rather than absorb them.
- **A negotiation workshop at the Harvard Ed Portal** (Areen Shahbari, MBA): negotiate from choice, handle the anchor, take your time, say no kindly.

## Responsible AI

The Governance tab shows how the tool's own AI is governed. Estimates are labeled as estimates, a fairness lens keeps the absent party in view, nothing is sent without your action, and guided mode runs with no model at all so the reasoning stays inspectable. These choices are mapped to the principles in current FDA guidance on AI.

## Honest limits

This is a proof of concept. The scores for the other side are educated guesses, not facts. It is a preparation aid, not advice, and not a substitute for your own judgment or your legal and procurement teams.

## Run it locally

Open `index.html` in any browser. Or, from the folder, run `python3 -m http.server` and visit `http://localhost:8000`.

## Author and license

Designed and built by Caroline Flessa, MPH, 2026.

© 2026 Caroline Flessa. All rights reserved. See LICENSE.
