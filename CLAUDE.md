# CLAUDE.md — `iBMS_frontend`

## Project Overview
`iBMS_frontend` (`ibms-frontend` in `package.json`) is a Next.js 14 dashboard for an EV Intelligent Battery Management System (iBMS). It provides real-time battery telemetry (SOC, SOH, RUL, voltage, temperature), Google Maps route planning with AMSA drive-mode feasibility, and an AI intelligence suite (Digital Twin, Federated Learning, SHAP-style XAI, and the **Battery Whisperer** RAG assistant).

## Tech Stack
- **Framework**: Next.js `^14.2.3` (App Router, `reactStrictMode: true`, `swcMinify: true`, `images.unoptimized: true`)
- **UI & Styling**: React `^18.2.0`, Tailwind CSS `^3.3.6` (custom `slate` 950/900/800 palette + `slide-up`, `fade-in`, `pulse-glow` animations in `tailwind.config.js`), global dark glassmorphic styles in `app/globals.css`
- **Charts & Maps**: Recharts `^2.10.3`, `@react-google-maps/api` `^2.19.2`
- **AI & HTTP**: `@google/genai` `^2.27.0` (`gemini-2.5-flash`), `openai` `^7.28.0`, `axios` `^1.6.2`
- **Process Management**: PM2 `^5.4.3` (`ecosystem.config.cjs`, app name `trinity-dashboard` on port `3001`)

## Directory & File Structure
```text
frontend/
├── app/
│   ├── layout.js                 # Root layout & metadata
│   ├── page.js                   # 7s animated intro splash -> ProfessionalDashboard
│   ├── globals.css               # Tailwind directives + dark theme & .card styles
│   ├── api/
│   │   ├── _lib/ibms.js          # Proxy helper (respondViaProxyOrLocal) + physics/DTE/route fallbacks
│   │   ├── elevation/route.js    # Route elevation endpoint
│   │   ├── feasibility/route.js  # AMSA route feasibility (proxy or localFeasibility)
│   │   ├── predict/
│   │   │   ├── dte/route.js      # Distance-to-Empty prediction
│   │   │   └── sample/route.js   # Sample telemetry endpoint
│   │   ├── route/
│   │   │   ├── distance/route.js # Route distance & leg calculation
│   │   │   └── geometry/route.js # Route geometry/polyline endpoint
│   │   └── intelligence/
│   │       ├── whisperer/route.js    # Battery Whisperer AI/RAG (Gemini 2.5 Flash)
│   │       ├── digital-twin/route.js # 7-day degradation & RUL simulation
│   │       ├── federated/route.js    # Federated learning round simulation
│   │       └── xai/route.js          # SHAP-style feature attributions + AI summary
│   ├── components/
│   │   ├── ProfessionalDashboard.js    # Main orchestrator (vehicle profiles, state, layout)
│   │   ├── LeftPanel.js                # Telemetry controls, SOC slider, drive mode
│   │   ├── OverviewAnalyticsPanel.js   # KPI cards & Recharts visualizations
│   │   ├── AdvancedIntelligenceSuite.js# Digital Twin, Federated, XAI & Battery Whisperer UI
│   │   ├── RightMapPanel.js            # Google Maps route planner & feasibility view
│   │   ├── ExplainButton.js            # Contextual metric/chart explanation modal
│   │   └── (Dashboard.js, BatteryStatus.js, MapPlanner.js, FeasibilityChecker.js, Navbar.js, StatCard.js, ChartComponent.js)
│   └── utils/                    # Physics & domain helpers: batteryHealth.js, trinityDatasetProfile.js,
│                                 # datasetProfile.js, xaiAttributions.js, explanations.js, graphExplanations.js
├── scripts/
│   └── register-startup-task.ps1 # Windows Task Scheduler setup for PM2 resurrect
├── next.config.js
├── tailwind.config.js
└── ecosystem.config.cjs
```
*(Note: `LeftPanel.new.js` and `RightMapPanel_backup.js` exist in `app/components/` as legacy/backup variants.)*

## Common Commands
- `npm run dev` — Start Next.js dev server on port `3000` (`npm run dev:3001` for port `3001`)
- `npm run build` — Production build
- `npm run start` / `npm run start:prod` — Start production server on port `3001`
- `npm run lint` — Run ESLint (`next lint`)
- `npm run persist:setup` — Build and start PM2 daemon (`ecosystem.config.cjs`), then `pm2 save`
- `npm run persist:status | persist:logs | persist:restart | persist:stop | persist:delete` — Manage PM2 process

## Coding Conventions & Patterns
- **Routing**: Next.js App Router (`app/`), JavaScript/JSX (`.js`), API handlers in `app/api/**/route.js`. AI routes set `export const dynamic = 'force-dynamic'`.
- **Client Components**: Interactive UI files begin with `'use client'`.
- **Styling**: Tailwind utility classes combined with `.card` / dark gradient tokens from `app/globals.css` and inline style objects in `ProfessionalDashboard.js` and `AdvancedIntelligenceSuite.js`.
- **State & Data Fetching**: React `useState`/`useEffect` in `ProfessionalDashboard.js` and `AdvancedIntelligenceSuite.js` fetch relative `/api/*` endpoints (no hardcoded external hosts in components).
- **Naming**: PascalCase for React components (`RightMapPanel.js`), camelCase for utilities (`batteryHealth.js`).

## Integration & Environment Variables
- **Backend Proxy + Local Fallback**: `app/api/_lib/ibms.js` reads `BACKEND_API_URL` (or `NEXT_PUBLIC_API_URL`). When set and reachable, `respondViaProxyOrLocal` forwards `POST` requests to the Node/Express or Python/Flask backend; otherwise it transparently runs the local road-load physics, DTE, and feasibility models so Vercel deployments work standalone.
- **Battery Whisperer AI/RAG**: `POST /api/intelligence/whisperer` uses `@google/genai` (`gemini-2.5-flash`, `thinkingBudget: 0`) grounded on live dashboard telemetry (`liveContext`) and `FLEET_DATA` derived from `trinity_ev_dataset.csv`, returning `{ answer, citations }`. `digital-twin`, `federated`, and `xai` routes also use `GEMINI_API_KEY` when present, falling back to deterministic summaries if unset.
- **Required / Optional Env Vars** (set in `.env.local` or Vercel Project Settings; never commit secrets):
  - `GEMINI_API_KEY` — Required for Battery Whisperer and AI-generated insights
  - `NEXT_PUBLIC_GOOGLE_MAPS_KEY` — Required for Google Maps route planner & directions
  - `BACKEND_API_URL` / `NEXT_PUBLIC_API_URL` — Optional external backend URL (enables proxy mode)
  - `NEXT_PUBLIC_TOMTOM_API_KEY` — Optional TomTom routing key
