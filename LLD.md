# Low-Level Design (LLD) — Project Alpha

## 1. Repository & Module Structure

```text
Project-Alpha/
├── package.json                  # npm workspaces root (client, server)
├── client/                       # React 18 + TypeScript + Vite SPA
│   ├── vite.config.ts            # Dev server (:5173) & /api proxy -> :3001
│   └── src/
│       ├── main.tsx              # BrowserRouter + AppProvider mount
│       ├── App.tsx               # AnalysisProvider + Route table
│       ├── types.ts              # Shared Decision & StageKey types
│       ├── api/client.ts         # Typed fetch wrapper + ApiError
│       ├── context/
│       │   ├── AppContext.tsx     # Active decision & ChatSession state
│       │   └── AnalysisContext.tsx# Staged analysis runner & metrics state
│       ├── data/
│       │   ├── analysisStages.ts # 20 ANALYSIS_STAGES & TRACE_NODES
│       │   ├── mock.ts           # STAGES, ANALYSIS_STEPS, INITIAL_METRICS
│       │   └── monitoredDecisions.ts # INITIAL_MONITORED_DECISIONS dataset
│       ├── services/
│       │   ├── chatStorage.ts    # localStorage CRUD for ChatSession[]
│       │   ├── thinkingEngine.ts # 7-phase cognitive flow & verdict synthesis
│       │   └── engines/          # Modular pure-TS decision intelligence engines
│       ├── components/           # Layout, Sidebar, Panels & engines/* cards
│       └── pages/                # Route-level page components
└── server/                       # Express + TypeScript REST API
    └── src/
        ├── index.ts              # Express app, CORS, JSON, route mounting (:3001)
        ├── config/firebase.ts    # Env-based Firebase Admin init & local-only guard
        ├── routes/
        │   ├── health.ts         # GET /api/health
        │   └── decisions.ts      # CRUD routes under /api/decisions
        ├── services/decisions.ts # Firestore & Firebase Storage data access
        └── types/index.ts        # Decision & DecisionStatus types
```

---

## 2. Backend Low-Level Design (`server/src/`)

### 2.1 Configuration & Firebase Initialization (`server/src/config/firebase.ts`)
- **Credential Resolution:**
  - Option A: `FIREBASE_SERVICE_ACCOUNT` (JSON string parsed via `JSON.parse` -> `cert(...)`).
  - Option B: `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` (with `\\n` replaced by `\n`).
  - Optional: `FIREBASE_STORAGE_BUCKET`.
- **Exports:**
  - `isFirebaseConfigured: boolean`
  - `FirebaseNotConfiguredError extends Error`
  - `getDb(): Firestore` — throws `FirebaseNotConfiguredError` if unconfigured.
  - `getStorageBucket(): Storage` — throws `FirebaseNotConfiguredError` if unconfigured.

### 2.2 API Endpoints & Contracts

| Method & Path | Handler | Request / Query | Response | Error Codes |
| :--- | :--- | :--- | :--- | :--- |
| `GET /api` | `server/src/index.ts` | — | `200 { service: 'project-alpha', version: '0.1.0', status: 'online', firebase: { configured: boolean } }` | — |
| `GET /api/health` | `routes/health.ts` | — | `200 { status: 'ok', service: 'project-alpha' }` | — |
| `GET /api/decisions` | `routes/decisions.ts` | — | `200 { decisions: Decision[], count: number }` | `503` (Firebase unconfigured), `500` |
| `POST /api/decisions` | `routes/decisions.ts` | `{ title: string, description?: string }` | `201 { decision: Decision }` | `400` (empty/invalid title), `503`, `500` |
| `GET /api/decisions/:id` | `routes/decisions.ts` | `params.id` | `200 { decision: Decision }` | `404`, `503`, `500` |
| `PATCH /api/decisions/:id` | `routes/decisions.ts` | `{ title?: string, description?: string \| null, status?: string }` | `200 { decision: Decision }` | `404` (`DecisionNotFoundError`), `503`, `500` |

### 2.3 Firestore & Storage Schema (`server/src/services/decisions.ts` & `server/src/types/index.ts`)
- **Type `DecisionStatus`:**
  `'draft' | 'ingesting' | 'evidence' | 'research' | 'debate' | 'verification' | 'risk' | 'scenario' | 'scored' | 'verdict' | 'monitoring' | 'archived'`
- **Firestore Document (`decisions/{decisionId}`):**
  - Stored fields (`DecisionDoc`): `{ title: string, description: string | null, status: string, createdAt: string, updatedAt: string }` (ID generated via `node:crypto` `randomUUID()`).
  - Serialized API shape (`Decision`): `{ id, title, description, status, created_at, updated_at }`.
  - `listDecisions(limit = 100)` queries `orderBy('createdAt', 'desc').limit(limit)`.
- **Stage Subcollections (`decisions/{decisionId}/{stage}/{docId}`):**
  Each stage helper (`storeEvidence`, `storeResearch`, `storeDebate`, `storeVerification`, `storeRisk`, `storeVerdict`, `storeMonitoringConfig`) delegates to `addStage(decisionId, stage, data)` writing `{ ...data, createdAt: ISO8601 }` into subcollections: `evidence`, `research`, `debate`, `verification`, `risks`, `verdict`, `monitoring`.
- **Cloud Storage (`uploadDocument`):**
  Uploads `Buffer` to `decisions/${decisionId}/documents/${fileName}` and returns `{ path, url }` with a 7-day signed read URL.

---

## 3. Frontend Low-Level Design (`client/src/`)

### 3.1 Client Routing Table (`client/src/App.tsx`)

| Route Pattern | Page Component | Purpose |
| :--- | :--- | :--- |
| `/` and `/dashboard` | `Dashboard` | Conversational decision intelligence console & presets |
| `/decision/new` | `NewDecision` | Renders `MonitoredDecisionCards` decision entry/cards |
| `/decision/:id` | `DecisionDetail` | Fetches decision via `api.getDecision(id)` and renders pipeline links |
| `/decision/:id/evidence` | `DecisionEvidence` | Evidence stage view |
| `/decision/:id/research` | `DecisionResearch` | Research stage view |
| `/decision/:id/debate` | `DecisionDebate` | Adversarial debate stage view |
| `/decision/:id/verification` | `DecisionVerification` | Verification stage view |
| `/decision/:id/risks` | `DecisionRisks` | Risks stage view |
| `/decision/:id/verdict` | `DecisionVerdict` | Verdict stage view |
| `/decision/:id/analyze` | `AnalysisWorkspace` | 20-stage cognitive stream & 8-node `DecisionTrace` |
| `/decision/:id/outcome` | `OutcomePlaceholder` | Outcome placeholder view |
| `/workspace` & `/workspace/:id` | `Workspace` | 3-column Intelligence Workspace (`DecisionContextPanel`, `AnalysisConsole`/`OutcomeView`, `IntelligencePanel`) |
| `/decisions` & `/history` | `History` | Tabbed Chat Sessions (`localStorage`) + Database Registry (`/api/decisions`) |
| `/monitoring` | `Monitoring` | Sub-views: `radar` (`MonitoredDecisionCards`), `impactchain` (`ImpactChainCard`), `killswitches` (`KillSwitchCard`) |
| `/research` | `Research` | External Research Engine placeholder (`researchStatus`) |
| `/insights` | `Insights` | 11-tab Executive Decision Intelligence Suite |
| `/settings` | `Settings` | Backend status (`/api`) & Firebase readiness check |
| `*` | `Dashboard` | Catch-all fallback |

### 3.2 HTTP Client (`client/src/api/client.ts`)
- Base URL: `import.meta.env.VITE_API_BASE_URL ?? ''` (relies on Vite proxy `/api -> http://localhost:3001` in development).
- `request<T>(path, options)`: attaches `Content-Type: application/json`, parses JSON error bodies, throws `ApiError(message, status)` when `!res.ok`.
- Exported methods: `api.getHealth()`, `api.getStatus()`, `api.listDecisions()`, `api.getDecision(id)`, `api.createDecision(payload)`.

### 3.3 Contexts & Local Persistence
- **`AppContext.tsx`:**
  - Keys: `alpha.activeDecisionId`, `alpha.activeDecision` in `localStorage`.
  - Wraps `chatStorage.ts` (`project_alpha_chat_sessions_v1`, `project_alpha_active_session_id`) with `switchToSession`, `startNewSession`, `deleteSession`, and `appendMessageToSession` (reads fresh sessions from storage before appending to prevent stale closure overwrites).
- **`AnalysisContext.tsx`:**
  - Runs `ANALYSIS_STEPS` sequentially at `STEP_MS = 750` ms using a monotonic `runId` ref (`runId.current`) to cancel superseded runs cleanly.
  - Updates `thinkingIndex`, `thinkingComplete`, `metrics` (`THINKING_METRIC_UPDATES`), `stepTimes`, `activity` (capped at last 14 entries), and derived compatibility flags (`stageIndex`, `isRunning`, `isComplete`, `researchStatus`).

---

## 4. Decision Intelligence Engines (`client/src/services/`)

### 4.1 Conversational Thinking Engine (`thinkingEngine.ts`)
- **`EXECUTIVE_THINKING_PHASES: ThinkingPhase[]`** — 7 phases (`evidence`, `attack`, `simulation`, `probability`, `predict`, `risks`, `synthesis`), each containing `OrbState` (`searching`, `weaving`, `solving`, `connecting`, `shaping`, `composing`), `microCode`, `terminalCommands`, and `terminalLogs`.
- **`generateDecisionResponse(prompt: string): DecisionAnalysisResult`** — Classifies prompt intent (risk/hedge/single-supplier, build-vs-buy, launch/product, market/expand/EU, invest/opportunity/capital, or general strategic fallback) and returns `{ verdict, convictionScore, content, phases }`.
- **`generateFollowUpResponse(followUpPrompt: string, sessionTitle?: string)`** — Generates targeted follow-ups for risk/kill-switch, runway/capital, pricing/margin, timeline, or general executive directives.

### 4.2 20-Stage Analysis Orchestrator (`engines/analysisEngine.ts`)
- **`STAGE_DELAY_MS = 450`**, **`STAGE_COUNT = ANALYSIS_STAGES.length` (20)**.
- **`runAnalysis(opts: RunOptions): Promise<void>`** iterates `ANALYSIS_STAGES`, invokes `computeStage(index)` across `evidenceEngine`, `riskEngine`, `researchEngine`, `predictionEngine` (years `2026`–`2030` + `probability`), `debateEngine`, and `verificationEngine`, emitting `onStage(index, outcome)` and `onElapsed(ms)` while honoring `isCancelled?.()`.

### 4.3 Domain Engine Modules & Data Models (`engines/types.ts` & `engines/*.ts`)

| Engine File | Key Exported Functions / Constants | Core Types (`engines/types.ts`) |
| :--- | :--- | :--- |
| `financialEngine.ts` | `buildFinancialViabilityModel(params: FinancialInputParams)`, `formatFinancialValue(val, currency)` | `FinancialViabilityModel`, `FinancialScenarioProjection`, `FinancialHorizonMonth`, `FinancialScenarioType` |
| `sensitivityEngine.ts` | `DEFAULT_DECISION_VARIABLES`, `calculateSensitivityModel(variables)` | `DecisionVariable`, `SensitivityImpactResult`, `SensitivityAnalysisModel` |
| `evidenceEngine.ts` | `evidenceEngine`, `SAMPLE_EVIDENCE_REPOSITORY`, `SAMPLE_EVIDENCE_CONFLICTS`, `calculateEvidenceHealth(items)` | `EvidenceItem`, `EvidenceStatus`, `EvidenceConflict` |
| `decisionMemoryEngine.ts` | `DEFAULT_TIMELINE_EVENTS`, `DEFAULT_DECISION_MEMORY`, `getStoredDecisionMemory()`, `saveDecisionMemory(record)`, `appendTimelineEvent(...)` | `DecisionMemoryRecord`, `TimelineEvent`, `TimelineEventType` |
| `reAnalysisEngine.ts` | `SAMPLE_RE_ANALYSIS_DIFF`, `executeReRunAlpha(customFactors?)` | `ReAnalysisDiff` |
| `killSwitchEngine.ts` | `SAMPLE_KILL_SWITCH_RULES`, `evaluateKillSwitches(rules)` | `KillSwitchRule`, `KillSwitchSeverity`, `KillSwitchTrigger` |
| `impactChainEngine.ts` | `SAMPLE_IMPACT_CHAINS` | `EventImpactChain`, `ImpactChainStep` |
| `comparisonEngine.ts` | `SAMPLE_MULTI_OPTION_COMPARISON` | `MultiOptionComparison`, `ComparisonOption` |
| `autopsyEngine.ts` | `SAMPLE_DECISION_AUTOPSY` | `DecisionAutopsyRecord`, `AssumptionPostMortem` |
| `briefEngine.ts` | `SAMPLE_EXECUTIVE_BRIEF`, `buildExecutiveAlphaBrief(custom?)` | `ExecutiveAlphaBriefData` |
| `debateEngine.ts` | `debateEngine.construct()` | — |
| `predictionEngine.ts` | `predictionEngine.future(year)`, `predictionEngine.probability()` | — |
| `researchEngine.ts` | `researchEngine.market()`, `researchEngine.competitive()` | — |
| `riskEngine.ts` | `riskEngine.initialize()`, `riskEngine.identify()` | — |
| `verificationEngine.ts` | `verificationEngine.crossCheck()`, `verificationEngine.reEvaluate()`, `verificationEngine.final()` | — |

### 4.4 Financial Engine Mathematical Logic (`engines/financialEngine.ts`)
For each scenario (`conservative`, `expected`, `optimistic`), `calculateMonthlyTrajectory` computes `m = 1..horizonMonths` (`12m`, `24m`, `36m`):
- $\text{units}_m = \text{round}(\text{initialUnits} \times (1 + \text{growthRate})^{m-1})$
- $\text{revenue}_m = \text{round}(\text{units}_m \times \text{unitPrice})$
- $\text{operatingCost}_m = \text{round}(\text{monthlyFixedCost} + \text{units}_m \times \text{unitVariableCost})$
- $\text{grossProfit}_m = \text{netCashFlow}_m = \text{revenue}_m - \text{operatingCost}_m$
- $\text{cumulativeCash}_m$ starts at $\text{cashReserves} - \text{setupCost}$ and accumulates $\text{netCashFlow}_m$.
- `breakEvenMonth` is the first month $m$ where $\text{grossProfit}_m \ge 0$; `paybackMonth` is the first month $m$ where cumulative gross profit $\ge \text{setupCost}$.

---

## 5. Error Handling & Edge-Case Behavior

- **Unconfigured Firebase:** `server/src/routes/decisions.ts` catches `FirebaseNotConfiguredError` and responds `503 { error, code: 'FIREBASE_NOT_CONFIGURED' }`.
- **Missing Decision:** `getDecision` / `updateDecision` return `404 { error: 'Decision not found.' }`.
- **Client Storage Resilience:** `chatStorage.ts` and `AppContext.tsx` wrap all `localStorage` reads/writes in `try/catch`, falling back to `DEFAULT_SESSIONS` or `null` if storage is disabled or corrupt.
- **Session Deletion Guard:** `AppContext.deleteSession` automatically provisions a fresh session via `createNewSession()` if the last remaining session is deleted.
