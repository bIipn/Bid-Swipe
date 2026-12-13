# ⚡ BidSwipe

**Public bids that fit your trade, one swipe at a time.**

Every morning BidSwipe pulls open bids from county, state, local-agency and federal boards, scores each one
for a contractor (trade, distance, job size, days left to bid), emails the good ones and serves a
phone-first swipe app. Every card links straight to the agency's own bid page.

The first version is tuned for an electrical contractor in Gardnerville, Nevada.

**Live demo:** https://bidswipe-tau.vercel.app

## Features

- **Bid sources:** county, state, city open-data and federal bid boards, normalized into one feed
- **Scoring:** each bid is scored per contractor by scope, distance, size and deadline
- **Swipe or scroll:** save or pass on bids from a phone, with search, filters and a saved list
- **Local jobs:** anyone signed in can post a job and take sealed bids, lowest bid wins at closing
- **Market tape:** monthly material price indexes and area wages across the top of the app
- **Daily email digest** of the best new matches

## Stack

TypeScript · Node.js · PostgreSQL · PWA front end · Vercel · Vitest

```
sources ──► normalize + locate ──► score per contractor ──► Postgres ──► API ──► swipe app (PWA)
                                                                     └──► daily email digest
```

## Run it locally

You need Node.js 22. The app code lives on the development branch (see Status below).

```bash
git clone -b claude/affectionate-hypatia-57wdiv https://github.com/bIipn/Bid-Swipe.git
cd Bid-Swipe
npm install
npm run scan -- --fixtures   # load real bids saved from the boards, no internet needed
npm run dev                  # open http://localhost:8787
```

The local database is embedded and allows one process at a time, so run the scan before `npm run dev`
(or stop the dev server first).

Checks:

```bash
npm run typecheck
npm test
```

## Status

Active development happens on the `claude/affectionate-hypatia-57wdiv` branch, which holds the full app,
tests and docs.
