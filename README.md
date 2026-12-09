# CyberShield AI: Frontend (Member 1)

React + TypeScript + Vite + Tailwind. One website that talks to the Flask API. Owns `/frontend` only.

## Pages
| Route | Purpose |
|---|---|
| `/` | Start page linking to the tools |
| `/url` | Check a link |
| `/message` | Check a phishing message |
| `/digital-arrest` | Check a digital arrest scam call or message |
| `/apk` | Upload an APK for static analysis (never installed or run) |
| `/awareness` | Static safety guidance and the 1930 / cybercrime.gov.in helpline |

## Setup
```bash
cd frontend
cp .env.example .env      # adjust if Flask is not on localhost:5000
npm install
npm run dev               # http://localhost:5173, /api is proxied to Flask
```

## Scripts
`npm run dev` · `npm run build` · `npm run typecheck` · `npm test`

## Environment variables
See `.env.example`. No secrets belong in the frontend: every `VITE_*` value is visible in the browser.

## How it integrates
- Backend: see `API_EXPECTATIONS.md`. All calls live in `src/lib/api.ts`; response shapes in `src/types/api.ts`.
- ML and security results arrive through the backend as `AnalysisResult`; the frontend never calls them directly.
- Production: build with `npm run build` and serve `dist/` behind the same origin as `/api`, or enable CORS on Flask.

## Result labels
`safe_looking`, `suspicious`, `malicious`, `inconclusive` are shown distinctly. "Safe-looking" always carries a not-a-guarantee note, and inconclusive is never styled as safe. If the API fails or returns an unexpected shape, the UI shows an error, not a verdict.

## Tests
Vitest + Testing Library cover validation, the API client (including bad-shape and network errors, APK polling) and the result and form components.
