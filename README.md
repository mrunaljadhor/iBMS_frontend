# iBMS Frontend — Intelligent EV Battery Management Dashboard

Real-time EV battery telemetry, route feasibility, and AI-powered fleet diagnostics built with Next.js 14.

**Live Production Demo:** https://ibmsdashboard.vercel.app

---

## Key Features

- **Live Telemetry & Overview Analytics** — Real-time SOC, SOH, RUL, voltage, current, and temperature monitoring with Recharts visualizations and multi-vehicle profiles (`Trinity EV`, `Urban Commuter EV`, `Touring SUV EV`).
- **Route Planner & AMSA Feasibility** — Interactive Google Maps route distance/elevation calculation with Automated Mode Switching Algorithm (`ECO` / `SPORT`) DTE and safety margin checks.
- **Advanced Intelligence Suite** — 7-day physics-based **Digital Twin** degradation simulator, **Federated Learning** fleet round metrics, and **SHAP-style XAI** feature attributions.
- **Battery Whisperer (AI/RAG Assistant)** — Natural-language fleet diagnostics powered by Google Gemini (`gemini-2.5-flash`), grounded in live dashboard telemetry and fleet records derived from `trinity_ev_dataset.csv` with source citations.

## Architecture

```text
+-------------------------------------------------------------------+
|  Next.js 14 App Router (Frontend UI + /api/* Route Handlers)      |
|  - ProfessionalDashboard, OverviewAnalytics, RightMapPanel        |
|  - AdvancedIntelligenceSuite (Digital Twin, Federated, XAI, Chat) |
+---------------------------------+---------------------------------+
                                  |
          +-----------------------+-----------------------+
          |                                               |
          v                                               v
+-----------------------------------+   +-----------------------------------+
|  Telemetry & Route APIs           |   |  Battery Whisperer AI/RAG         |
|  (/api/predict/*, /feasibility)   |   |  (/api/intelligence/whisperer)    |
|  - Proxies to Node/Express or     |   |  - Google Gemini (gemini-2.5-flash|
|    Python/Flask backend if        |   |  - Grounded on liveContext +      |
|    BACKEND_API_URL is set         |   |    trinity_ev_dataset fleet data  |
|  - Falls back to local physics    |   |  - Returns answer + citations     |
|    models in app/api/_lib/ibms.js |   +-----------------------------------+
+-----------------------------------+
```

## Tech Stack

- **Framework:** Next.js 14 (`^14.2.3`), React 18
- **Styling:** Tailwind CSS 3, custom dark glassmorphic theme (`app/globals.css`)
- **Charts & Maps:** Recharts, `@react-google-maps/api`
- **AI & Networking:** `@google/genai`, `openai`, `axios`
- **Deployment / Process:** Vercel, PM2 (`ecosystem.config.cjs`)

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Create `.env.local` in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
NEXT_PUBLIC_GOOGLE_MAPS_KEY=your_google_maps_api_key
# Optional: connect to an external Node/Express or Python/Flask backend
# BACKEND_API_URL=http://localhost:5001
# NEXT_PUBLIC_API_URL=http://localhost:5001
```

### 3. Run Development Server

```bash
npm run dev
# Open http://localhost:3000
```

### Common Scripts

- `npm run build` — Create production build
- `npm run start` — Start production server on port `3001`
- `npm run lint` — Run Next.js ESLint checks
- `npm run persist:setup` — Build and run via PM2 (`ecosystem.config.cjs`)

## Google Maps & Deployment Notes

- **Google Maps Setup:** In Google Cloud Console, enable **Maps JavaScript API**, **Directions API**, and **Distance Matrix API**, then add the key to `NEXT_PUBLIC_GOOGLE_MAPS_KEY` (restrict by HTTP referrer in production).
- **Standalone Vercel Mode:** If `BACKEND_API_URL` / `NEXT_PUBLIC_API_URL` is omitted, `app/api/_lib/ibms.js` automatically uses built-in physics-based DTE, route, and feasibility models.
- **Troubleshooting:** If Maps renders blank, verify `NEXT_PUBLIC_GOOGLE_MAPS_KEY` and enabled APIs; if Battery Whisperer returns a config error, verify `GEMINI_API_KEY` in `.env.local` or Vercel Environment Variables.
