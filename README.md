# Safarnama

Safarnama is a utility-first travel management, collaborative itinerary planning, and AI-powered expense settlement application. Built on React 19, Firebase, and Netlify Functions, it pairs a calm, intent-driven interface with a multimodal receipt-scanning pipeline and deterministic debt simplification.

## Core Capabilities

- **Snap-to-Expense (Multimodal AI Receipt Scanner):** Serverless receipt parsing powered by Google Gemini via Netlify Functions (`netlify/functions/scan-receipt.js`). Includes client-side Canvas image downscaling, structured JSON extraction, handwritten total/override detection, and a multi-model fallback ladder for resilience against rate limits or transient 404/503 responses.
- **Smart Settlements & Debt Simplification:** Real-time expense tracking supporting exact splits, multi-currency conversion, minimum-transfer debt simplification, and integrated UPI payment flows.
- **Trip Modes & Access Control:** Supports Solo trips, collaborative Group trips, Kaptan-managed trips, and public read-only share links enforced by Firestore Security Rules.
- **Interactive Itinerary & Democracy Voting:** Map-backed itinerary builder (`maplibre-gl`) with a group suggestion board and democratic voting workflow.
- **Progressive Web App & Android TWA:** Installable offline-ready PWA with a hard-reset cache reload prompt, Firebase Cloud Messaging (FCM) notifications, and Trusted Web Activity (TWA) packaging via `bubblewrap-cli`.
- **Test-Gated CI/CD:** Automated Vitest suite and Vite production build checks in GitHub Actions gating deployments to Netlify.

## Tech Stack

- **Frontend:** React 19, Vite 8, React Router 7
- **Styling & UI:** Tailwind CSS v4, Base UI, shadcn/ui, Lucide React, Sonner
- **Maps:** MapLibre GL
- **AI & Serverless:** Netlify Functions, `@google/generative-ai` (Gemini Flash series)
- **Backend & Data:** Firebase (Authentication, Cloud Firestore, Cloud Messaging)
- **Testing & Hosting:** Vitest, ESLint, GitHub Actions, Netlify

## Repository Structure

```text
Safarnama/
├── .github/             # Test-gated CI/CD workflows
├── client/              # React 19 frontend, Vitest suite, and PWA/TWA assets
├── netlify/
│   └── functions/       # Serverless endpoints (scan-receipt.js)
├── firestore.rules      # Firestore authorization and schema rules
└── netlify.toml         # Netlify build and functions configuration
```

## Getting Started

### Prerequisites

- Node.js v22 or higher
- A Firebase project with Authentication, Firestore, and Cloud Messaging enabled
- A Google Gemini API key for the Snap-to-Expense serverless function

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/uvic19/Safarnama.git
   cd Safarnama/client
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   If you are running the Snap-to-Expense Netlify Function locally, install root/function dependencies as well:
   ```bash
   cd ../netlify/functions && npm install
   ```

3. **Configure environment variables:**
   - In `client/.env`, add your Firebase client configuration keys.
   - Set `GEMINI_API_KEY` in your local environment (or Netlify dashboard) for `netlify/functions/scan-receipt.js`.

4. **Run development, tests, and production build:**
   ```bash
   cd client
   npm run dev      # Start Vite dev server (with local Netlify function middleware)
   npm test         # Run Vitest unit/integration tests
   npm run build    # Build production bundle
   ```

## Android (TWA) Build

Safarnama uses Google's `bubblewrap-cli` to wrap the live PWA as a lightweight Android APK. Because TWA loads the hosted web application dynamically, frontend and serverless updates deploy immediately without rebuilding the APK unless `twa-manifest.json` metadata (app name, icon, or theme colors) changes.

## Design System

Safarnama uses a monochrome dark theme built for low visual noise:

- **Surface Palette:** Deep Zinc (`#09090B`) surfaces with hairline translucent borders (`white/[0.06]`).
- **Typography:** Geist Variable (`@fontsource-variable/geist`) for clean numeric alignment in expense ledgers and itineraries.

## License

This project is open-source and available under the MIT License.
