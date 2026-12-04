# NYCPlanit: an AI guide to what to do in New York

**Live at [nycplanit.com](https://nycplanit.com).** NYCPlanit recommends events, places and full itineraries in New York City, tailored to who you are with, when, and what you like. I designed and built it. The design carries over to other cities.

The source code is private because NYCPlanit is a commercial product. This page describes what it is and how it is built. I am happy to walk through the code in an interview.

![NYCPlanit home](screenshots/home.png)

## The problem it solves

A language model asked "what is on in New York this weekend?" will confidently describe events that ended last year and venues that have closed. NYCPlanit is built around not letting that reach the user.

## How a recommendation gets to the screen

```mermaid
flowchart LR
    Q[Quiz, search or chat] --> P[Server-side AI proxy]
    P --> M[Model with live web-search grounding]
    M --> N[Normalise: clean text, safe URLs, scores]
    N --> V[Validate: schema, dates, boroughs, links]
    V --> R[Filter, de-duplicate, rank]
    R --> H[Server-side link check]
    H --> S[Shown to the user]
    V -. counts only .-> T[Quality telemetry]
```

- **Grounded on the live web.** Requests that need current information go to the model with web-search grounding, so answers come from today's listings.
- **Nothing is trusted because the model said so.** Output passes a deterministic pipeline: schema and date checks, borough validation, URL safety, removal of past events, de-duplication and ranking.
- **"Verified" is computed, not claimed.** The badge comes from observable facts (a valid link, an address, grounding sources, freshness). A model that marks its own answer as verified gets nothing for it.
- **Dead links are removed.** The server probes recommendation links before they are shown, with protection against server-side request forgery, and drops confirmed dead ones.

## Engineering I would point a reviewer to

**Cost and abuse controls on the AI endpoint.** The API key stays server-side. The proxy enforces an allow-listed request shape, an output cap, per-user and per-IP rate limits, a separate limit for the more expensive grounded calls, global daily and monthly budgets with a hard cutoff, and a kill switch that works without a redeploy. Counters live in a shared store so limits hold across instances.

**AI quality is a release gate.** A written rubric defines pass and fail thresholds for recommendation quality, an evaluation script scores it, and a release does not ship below the bar. Scheduled jobs check live recall, link health and a daily quality scorecard in production.

**Rules that tests enforce.** User-facing copy lives in one file, and a test bans unearned words such as "verified" and "guarantee". Every environment variable read in code must be documented. The content-security policy must be identical across deployment targets. A build step fails if a secret appears in the client bundle.

**One codebase, three surfaces.** React web app, installable PWA, and iOS and Android apps through Capacitor, with the same serverless API on Vercel and Supabase for accounts and saved plans under row-level security.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, Tailwind, some TypeScript; PWA; Capacitor for iOS and Android |
| API | Vercel serverless functions; durable counters in Redis |
| Data and auth | Supabase (Postgres with row-level security) |
| AI | Google Gemini with search grounding, or any OpenAI-compatible model, behind one proxy |
| Quality | Vitest, Playwright, Lighthouse CI, AI quality rubric and evals |

## Scale of the work

| | |
|---|---|
| Commits on main | 323 (June to December 2026) |
| Test files | 285, plus 75 end-to-end specs |
| CI and scheduled workflows | 12 |
| Database migrations | 18 |

---

Built by [Adar Leibovitch](https://github.com/119adarl). Copyright (c) 2026 Adar Leibovitch. All rights reserved.
