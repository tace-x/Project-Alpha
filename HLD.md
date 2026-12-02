# High-Level Design (HLD) — Project Alpha

## 1. System Architecture Overview

Project Alpha is structured as an **npm workspaces monorepo** (`client` + `server`) separating the interactive React/Vite Decision Intelligence UI from the Express/TypeScript API and Firebase persistence layer.

- **`client/` (Frontend SPA):** React 18 + TypeScript + Vite + Tailwind CSS application hosting the conversational intelligence console, 20-stage cognitive analysis pipeline, 11 modular intelligence engines, and 24/7 decision monitoring radar.
- **`server/` (Backend REST API):** Node.js + Express + TypeScript service exposing decision registry and health endpoints, backed by Firebase Admin SDK (Cloud Firestore + Cloud Storage) with an automatic **local-only graceful fallback** mode.

```mermaid
flowchart LR
    User["User / Executive"] --> SPA["Client SPA (React 18 + Vite :5173)"]
    subgraph ClientLayer ["Client Application Layer"]
        SPA --> Router["React Router v6"]
        SPA --> Contexts["AppContext & AnalysisContext"]
        SPA --> Engines["Modular Decision Engines (client/src/services)"]
        Contexts --> LocalStore["Browser localStorage (Chat Sessions & Memory)"]
    end
    SPA -- "/api/* (Vite Proxy in Dev)" --> API["Express API Server (:3001)"]
    subgraph ServerLayer ["Backend API Layer"]
        API --> Health["/api/health & /api Status"]
        API --> DecisionsRoute["/api/decisions Router"]
        DecisionsRoute --> DecisionSvc["Decisions Service (server/src/services/decisions.ts)"]
        DecisionSvc --> FirebaseCfg["Firebase Config Guard (server/src/config/firebase.ts)"]
    end
    FirebaseCfg -- "If Configured" --> Firestore[("Cloud Firestore: decisions/{id}")]
    FirebaseCfg -- "If Configured" --> Storage[("Firebase Storage: decisions/{id}/documents")]
```

---

## 2. Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Monorepo** | npm workspaces (`client`, `server`) | Unified build and dev script orchestration (`package.json`) |
| **Frontend Core** | React `^18.3.1`, TypeScript `^5.7.2`, Vite `^5.4.11` | Component rendering, strict static typing, fast HMR & proxy |
| **Routing** | `react-router-dom` `^6.28.0` | Client-side navigation across dashboard, stages, insights, monitoring |
| **Styling & UI** | Tailwind CSS `^3.4.15`, `lucide-react`, `thinking-orbs`, `border-beam` | Glassmorphic light/dark workspace UI and cognitive phase animations |
| **Backend Core** | Node.js, Express `^4.21.2`, `cors`, `dotenv`, `tsx` | REST API routing, JSON middleware, TypeScript execution |
| **Database & Storage** | `firebase-admin` `^13.2.0` (Cloud Firestore & Storage) | Persistent decision records, stage subcollections, document uploads |

---

## 3. Core Architectural Subsystems

### 3.1 Presentation & Routing Subsystem (`client/src/`)
The SPA wraps all routes in `<AppProvider>` (in `main.tsx`) and `<AnalysisProvider>` (in `App.tsx`) inside a persistent `<Layout />` shell (collapsible `Sidebar`, top header bar, `AnimatedBackground`, and `<Outlet />`):
- **Primary Views:** `Dashboard` (`/`), `NewDecision` (`/decision/new`), `Workspace` (`/workspace`, `/workspace/:id`), `Insights` (`/insights`), `Monitoring` (`/monitoring`), `History` (`/history`, `/decisions`), `Research` (`/research`), `Settings` (`/settings`).
- **Decision Pipeline Views:** `DecisionDetail` (`/decision/:id`) plus stage routes (`evidence`, `research`, `debate`, `verification`, `risks`, `verdict`, `analyze`, `outcome`).

### 3.2 State Management & Persistence (`client/src/context/` & `chatStorage.ts`)
- **`AppContext`:** Manages `activeDecisionId`, `activeDecision` (persisted under `alpha.activeDecisionId` and `alpha.activeDecision`), and continuous conversational `ChatSession[]` state (persisted under `project_alpha_chat_sessions_v1` and `project_alpha_active_session_id`).
- **`AnalysisContext`:** Drives the step-by-step analysis execution state (`thinkingIndex`, `thinkingComplete`, `metrics`, `stepTimes`, `activity`, `signals`, `runAnalysis`, `reset`).

### 3.3 Modular Intelligence Engine Layer (`client/src/services/`)
All analytical capabilities are isolated from UI components as pure TypeScript modules:
- **Conversational Thinking Engine (`thinkingEngine.ts`):** Orchestrates the 7-phase `EXECUTIVE_THINKING_PHASES` and generates structured decision/follow-up verdicts (`GO`, `CONDITIONAL GO`, `CAUTION`, `PIVOT`).
- **Staged Pipeline Orchestrator (`engines/analysisEngine.ts`):** Executes 20 ordered stages (`ANALYSIS_STAGES`) across 5 domain engines (`analysis`, `evidence`, `risk`, `research`, `prediction`).
- **Quantitative & Executive Suite Engines (`engines/*`):**
  - `financialEngine.ts` — Multi-scenario 12m/24m/36m financial projections
  - `sensitivityEngine.ts` — Variable elasticity & what-if recalculation
  - `evidenceEngine.ts` — Source provenance, health scoring & conflict detection
  - `decisionMemoryEngine.ts` — Conviction timeline & assumption status tracking
  - `reAnalysisEngine.ts` — Attribution diffing ("Re-Run Alpha")
  - `killSwitchEngine.ts` — Threshold-based risk tripwire evaluation
  - `impactChainEngine.ts` — Real-world event cascade mapping
  - `comparisonEngine.ts` — Multi-option strategic trade-off matrix
  - `autopsyEngine.ts` — Post-mortem prediction vs. actual variance analysis
  - `briefEngine.ts` — 30-second executive brief synthesis

### 3.4 Backend API & Persistence Layer (`server/src/`)
- **Entry & Middleware (`index.ts`):** Configures CORS, JSON parsing, `/api` service metadata, `/api/health` liveness, `/api/decisions` CRUD router, and 404 fallback.
- **Firebase Configuration Layer (`config/firebase.ts`):** Reads credentials exclusively from environment variables (`FIREBASE_SERVICE_ACCOUNT` JSON or `FIREBASE_PROJECT_ID` + `FIREBASE_CLIENT_EMAIL` + `FIREBASE_PRIVATE_KEY`, plus optional `FIREBASE_STORAGE_BUCKET`). If absent, sets `isFirebaseConfigured = false` and raises `FirebaseNotConfiguredError` (mapped to HTTP `503`) only when persistence operations are invoked.
- **Firestore Data Model (`services/decisions.ts`):**
  - Top-level collection: `decisions/{decisionId}`
  - Subcollections per decision: `evidence`, `research`, `debate`, `verification`, `risks`, `verdict`, `monitoring`
  - Storage path pattern: `decisions/{decisionId}/documents/{fileName}`

---

## 4. Key Data Flows

### 4.1 Conversational Decision Analysis Flow (Client-Side)
```mermaid
sequenceDiagram
    actor User
    participant Dash as Dashboard.tsx
    participant AppCtx as AppContext
    participant Engine as thinkingEngine.ts
    participant Storage as localStorage

    User->>Dash: Enter decision prompt & submit
    Dash->>AppCtx: appendMessageToSession(user message)
    AppCtx->>Storage: Save updated ChatSession
    Dash->>Dash: Run Deep (7 phases) or Quick thinking animation
    Dash->>Engine: generateDecisionResponse(prompt) / generateFollowUpResponse()
    Engine-->>Dash: { verdict, convictionScore, content, phases }
    Dash->>AppCtx: appendMessageToSession(assistant verdict)
    AppCtx->>Storage: Persist verdict & logs
```

### 4.2 Decision Registry API Flow (Client ↔ Server ↔ Firestore)
```mermaid
sequenceDiagram
    participant Client as client/src/api/client.ts
    participant Vite as Vite Proxy (/api -> :3001)
    participant Router as routes/decisions.ts
    participant Svc as services/decisions.ts
    participant DB as Cloud Firestore

    Client->>Vite: POST /api/decisions { title, description }
    Vite->>Router: Forward request
    Router->>Svc: createDecision({ title, description })
    alt Firebase Configured
        Svc->>DB: .collection('decisions').doc(uuid).set(doc)
        DB-->>Svc: OK
        Svc-->>Router: Serialized Decision (201)
    else Local-Only Mode
        Svc-->>Router: throws FirebaseNotConfiguredError
        Router-->>Client: 503 { code: 'FIREBASE_NOT_CONFIGURED' }
    end
```

---

## 5. Deployment & Runtime Topology

- **Development Mode:**
  - Client runs on `http://localhost:5173` (`host: true`, `allowedHosts: true`) and proxies all `/api/*` requests to `http://localhost:3001` via `client/vite.config.ts`.
  - Server runs on `PORT` (default `3001`) via `tsx watch src/index.ts`.
- **Production Build:**
  - `npm run build` executes `tsc --noEmit && vite build` for `client` and `tsc -p tsconfig.json` for `server` (outputting compiled JS & source maps to `server/dist/`).
  - Client API base URL can be overridden for cross-origin deployments via `VITE_API_BASE_URL`.
- **Security & Trust Boundaries:**
  - Firebase Admin credentials remain strictly server-side (`process.env`); never exposed to the browser bundle.
  - User authentication is currently unimplemented (explicitly surfaced as a planned milestone in `Settings.tsx`).
