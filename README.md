# AI Fuel Estimator for Heavy Equipment

Estimate how much diesel a construction site's equipment fleet used over a period. The input is the active and idle hours from a GPS/telematics export.

Built from real fleet work: after running a GPS fleet platform with fuel sensors on client trucks, I wanted a quick way to estimate fuel for equipment that has **no fuel sensor**, using only the hours that the tracking system already records.

## The problem

Construction and rental companies track generators, excavators, forklifts and trucks with GPS. The tracker knows **how long** each machine worked or idled, but not **how much fuel** it burned. Fuel estimates are then done by hand in spreadsheets, which is slow and inconsistent between people.

## What it does

1. **Import a telematics export (.xlsx)**: messy column names and formats like `1 days 10:15:04` are fine. AI maps each row to a standard equipment list and converts durations to decimal hours.
2. **Or pick equipment manually**: 60+ machine types (generators by KVA, excavators, cranes, rollers, trucks…) with quantity, active hours and idle hours.
3. **Calculate fuel**: active fuel + idle fuel per unit, times quantity.
4. **Record "rounds"**: save each period or project as a round and compare them.
5. **Dashboard + AI insights**: totals across rounds, plus a short AI summary of patterns.
6. **Export reports**: Excel (.xlsx) and a printable HTML report.
7. **Activity log**: every step, including the exact AI prompt and its reasoning, is logged for transparency.

## How the AI is used (design decision)

The AI does **not** invent fuel numbers. LLMs are unreliable at arithmetic and can give different answers each time, so the work is split:

| Step | Done by | Why |
|---|---|---|
| Classify each machine into a fuel tier (LOW / MEDIUM / HIGH) | Gemini 2.5 Flash, JSON schema output, temperature 0.1 | Judging "how big is this engine" from a name is a language task |
| Fuel math: `active hours × tier rate + idle hours × idle rate` | Plain TypeScript | Same input always gives the same output, and anyone can audit it |
| Clean and map imported spreadsheet rows | Gemini, strict 1-to-1 row rule | Column names differ between GPS platforms |

Tier rates (L/h) are fixed, conservative values in `services/geminiService.ts`: LOW 2.5, MEDIUM 8, HIGH 15, idle 1.5. They can be tuned to a company's own measured data.

## Tech

React 19 · TypeScript · Vite · Google Gemini API (`@google/genai`) with structured JSON output · SheetJS for Excel import/export

## Run locally

Needs [Node.js](https://nodejs.org) and a Gemini API key.

```sh
npm install
echo "GEMINI_API_KEY=your_key_here" > .env.local
npm run dev
```

## Limits

- This is a **prototype**: the API key is bundled into the browser app, so don't deploy it publicly as-is. Production would call the AI from a small backend.
- Estimates are tier-based, not measured. For billing or theft investigations, use real fuel-sensor data.
- Data lives in the browser session only. There is no database.

## Author

**Momen Rashad**, AI Automation & Solutions Specialist (Dubai). [LinkedIn](https://linkedin.com/in/momenrashad)
