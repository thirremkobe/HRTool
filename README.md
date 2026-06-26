# AI Candidate Assessment Platform

> A Next.js web platform built for an HR company — recruiters upload a candidate's resume PDF, paste the job requirements, and the system automatically produces two polished PDF reports: a detailed confidential candidate assessment and a one-page executive dashboard.

---

## What It Does

This platform replaces the manual CV review and formatting process. A recruiter fills in a short intake form, uploads the resume, and within 1–3 minutes receives two professionally designed PDF documents ready to share with hiring managers — with no manual formatting, no subjective gut-calls, and a consistent structured output every time.

---

## How It Works

```
Recruiter fills intake form
        ↓
  Candidate name · Target company · Role title
  Job requirements (pasted text) · Resume PDF upload
  Candidate intake signals (DOB, birth time, birth place)
        ↓
Resume PDF parsed → text extracted
        ↓
GPT-4o (Full Report — Prompt A)
  → Extracts 5 key requirements from the job requirements text
  → Scores candidate against each requirement (Strong / Medium / Weak fit)
  → Generates leadership profile, career highlights, skill summary,
     behavioral forecast, culture fit, growth vector, blind spots,
     public profile risk assessment, and final recommendation
  → Translates intake signals into workplace temperament insights
     (DISC, MBTI, Enneagram, culture index, management tips)
        ↓
GPT-4o-mini (Executive Dashboard — Prompt B)
  → Compresses the full report into strict character limits
  → Produces a clean 1-page summary with the same fields, shorter
        ↓
Puppeteer renders both outputs to pixel-perfect PDFs
  → Full Report (multi-page, cover page + detailed analysis)
  → Executive Dashboard (1-page, at-a-glance for hiring managers)
        ↓
Both PDFs bundled into a .zip and downloaded instantly
Resume stored in Firebase Storage · Record saved to Firestore
```

---

## Report Contents

Each generated report contains 50+ structured fields across:

| Section | What's Inside |
|---|---|
| **Fit Assessment** | Overall success level (High Potential / Strong / Moderate / Mixed / Low Fit), alignment summary |
| **Requirements Match** | 5 requirements extracted from the job description, each scored Strong / Medium / Weak with evidence from the resume |
| **Success Factors** | 3 role-specific strengths the candidate brings |
| **Development Areas** | 2 areas where the candidate will need support from the manager/team |
| **Leadership Profile** | Leadership archetype, style sentence, expected impact, distinction |
| **Career Highlights** | 5 key career milestones extracted from the resume |
| **Skills & Values** | Top 5 skills, 4 core values, 3 work environment preferences |
| **Behavioral Forecast** | 5 predicted workplace behaviors |
| **Workplace Temperament** | DISC, MBTI, Enneagram guess with reasoning; culture talk, blind spots, management tips |
| **Growth Profile** | Growth vector (where this person is heading), motivators, StrengthsFinder prediction |
| **Culture & Mission Fit** | How the candidate aligns to mission, vision, values, and company pillars |
| **Public Profile Risk** | Reputation, tone, content, and background risk assessment |
| **Final Recommendation** | Grounded hiring recommendation for the team |

---

## Intake Signals → Workplace Insights

The intake form includes birth date, birth time, and birth place as private "intake signals." These are passed to the AI, which uses them to enrich workplace temperament and behavioral forecasts — DISC type, MBTI type, Enneagram, leadership tendency, stress response, communication style — using strictly corporate language. The method is never mentioned in the output.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router), TypeScript |
| AI — Full Report | OpenAI GPT-4o (`json_object` response format) |
| AI — Dashboard Compression | OpenAI GPT-4o-mini |
| PDF Generation | Puppeteer (headless Chromium) |
| PDF Parsing | Server-side text extraction from uploaded resume |
| Auth | Firebase Authentication |
| Database | Firebase Firestore |
| File Storage | Firebase Storage (resume PDFs) |
| Form Validation | react-hook-form + Zod |
| Styling | Tailwind CSS |
| Deployment | Vercel |
| BYOK | Users can supply their own OpenAI API key |

---

## Features

- **Two-prompt AI chain** — GPT-4o generates the full report; GPT-4o-mini compresses it into strict character limits for the dashboard
- **Puppeteer PDF rendering** — both documents are rendered from HTML templates to pixel-perfect A4 PDFs with proper page breaks
- **Draft saving** — intake form state is saved to localStorage and can be reloaded from history
- **Admin panel** — usage stats and data management
- **BYOK support** — recruiters can plug in their own OpenAI API key per submission
- **Firestore persistence** — every submission is saved with resume URL, report data, and timestamp
- **Instant ZIP download** — full report + dashboard bundled into a single download

---

## Status

Built and delivered. Deployed on Vercel. Codebase is private (client project).

---

*Built by [Dion Balaj](https://linkedin.com/in/dion-balaj-81522b256)*
