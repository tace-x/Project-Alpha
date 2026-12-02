# Product Requirements Document (PRD) — Project Alpha (Alpha V1)

> **"ChatGPT answers. Claude reasons. Project Alpha challenges."**
>
> *Don't just make the decision. Make it survive the future.*

---

## 1. Product Overview

**Project Alpha** is an AI-powered **High-Stakes Decision Intelligence Platform** built for decisions where **being wrong is expensive**. Unlike general-purpose chatbots that follow a linear `Question → Answer` pattern, Project Alpha implements an adversarial, multi-stage intelligence lifecycle:

`Decision → Analyze → Challenge → Simulate → Verdict → Monitor`

Alpha ingests a decision, extracts underlying assumptions and evidence, runs adversarial stress-tests and multi-horizon simulations, quantifies financial viability and sensitivity, delivers a structured verdict with explicit kill-switch conditions, and continuously monitors confirmed decisions against changing real-world conditions.

---

## 2. Vision & Objectives

- **Primary Goal:** Replace unchallenged gut-feel or single-pass LLM answers with an adversarial intelligence layer that exposes blind spots, quantifies downside risk, and keeps decisions under live observation.
- **Core Value Propositions:**
  1. **Adversarial Challenge:** Actively attacks confirmation bias, single-point dependencies, and fragile assumptions before capital or reputation is committed.
  2. **Quantitative Rigor:** Models financial viability (CapEx, OpEx, break-even, runway, ROI), sensitivity/what-if elasticity, and probabilistic trajectories.
  3. **Traceable Evidence & Memory:** Tracks evidence provenance, detects conflicting claims, and maintains an immutable timeline of conviction drift and post-decision autopsies.
  4. **Continuous 24/7 Monitoring & Kill-Switches:** Watches confirmed decisions for external shifts, maps real-world events to financial/decision impact chains, and triggers predefined kill-switch tripwires.

---

## 3. Target Users & Personas

| Persona | Primary Use Case | Key Pain Point Addressed |
| :--- | :--- | :--- |
| **Founders & Executives** | Go-to-market launches, build-vs-buy M&A, capital allocation | Runway burn from unvalidated assumptions & confirmation bias |
| **Investors** | Evaluating capital deployment, asymmetric payoff & downside risk | Lack of structured adversarial stress-testing and kill-switch criteria |
| **Businesses / Operators** | Supply-chain hedging, market expansion (e.g., EU AI Act compliance) | Hidden operational bottlenecks and delayed regulatory impact awareness |
| **Professionals & Students** | High-stakes career, strategic, or research decisions | Over-reliance on generic AI responses without structured verification |

---

## 4. Core Functional Requirements

### FR-1: Conversational Decision Intelligence Console (`Dashboard`)
- **Prompt & Preset Entry:** Users can submit freeform high-stakes decisions or choose curated presets (Product Launch, New Market Entry, Capital Investment, Build vs. Buy, Risk Reduction) with optional file attachments and voice input support.
- **Thinking Modes:** Support **Deep Analysis** (7-phase cognitive pipeline with live terminal logs & `thinking-orbs` states: Finding Evidences, Attacking Decisions, Creating a Simulation World, Checking Probability, Predicting the Future, Finding Risks & Traps, Executive Verdict Synthesis) and **Quick** mode.
- **Continuous Sessions:** Multi-turn follow-up questioning (risk mitigation, runway/capital, pricing/margin, timeline) persisted in browser `localStorage` (`project_alpha_chat_sessions_v1`).
- **Structured Verdict Output:** Produces a verdict badge (`GO`, `CONDITIONAL GO`, `CAUTION`, or `PIVOT`), Conviction Score (`0–100%`), Historical Precedent, Stress-Test Reality Check, Probabilistic Trajectory (Bull Case / Bear Trap), and Immediate Action & Kill-Switch steps.

### FR-2: Decision Registry & Lifecycle Pipeline
- **Decision CRUD & Persistence:** Decisions can be created, listed, fetched, and updated via the Express REST API (`/api/decisions`) backed by Cloud Firestore (`decisions/{decisionId}`) and Firebase Storage (`decisions/{decisionId}/documents/{fileName}`).
- **Local-Only Graceful Degradation:** When Firebase credentials are not configured, the API server boots cleanly in local-only mode and returns structured `503 FIREBASE_NOT_CONFIGURED` responses rather than crashing.
- **Pipeline Stage Views:** Dedicated views for each stage of a decision's lifecycle:
  - Evidence (`/decision/:id/evidence`)
  - Research (`/decision/:id/research`)
  - Debate (`/decision/:id/debate`)
  - Verification (`/decision/:id/verification`)
  - Risks (`/decision/:id/risks`)
  - Verdict (`/decision/:id/verdict`)
  - Outcome (`/decision/:id/outcome`)

### FR-3: 20-Stage Analysis Workspace & Intelligence Console
- **Staged Execution Engine:** Runs a 20-stage cognitive pipeline across 5 domain engines (`analysis`, `evidence`, `risk`, `research`, `prediction`) covering 2026–2030 future relevance horizons, adversarial debate, claim cross-checking, and probability calculation.
- **Decision Trace Visualization:** Live trace across 8 nodes (`Decision` → `Assumptions` → `Evidence` → `Risks` → `Scenarios` → `Debate` → `Verification` → `Outcome`) paired with live metrics (`confidence`, `evidence`, `assumptions`, `risks`, `scenarios`, `yearsAnalyzed`, `researchStatus`).

### FR-4: Executive Decision Intelligence Suite (`/insights`)
Eleven modular analytical views powered by dedicated client-side engines:
1. **Executive Brief (`briefEngine`):** 30-second briefing summarizing verdict, conviction score, primary opportunity/weakness, critical dependency, financial outlook, breaking point, and 48-hour next action.
2. **Visual Report (`DecisionVisualReport`):** Past, present, and future trajectory curves.
3. **Financial Viability (`financialEngine`):** 12m/24m/36m monthly cash-flow trajectories across `conservative`, `expected`, and `optimistic` scenarios computing break-even month, payback period, runway, and ROI.
4. **Sensitivity & What-If (`sensitivityEngine`):** Interactive sliders for decision variables (`price`, `cac`, `demand`, `churn`, `opex`, etc.) recalculating elasticity, revenue/margin impact, risk score, conviction score, and identifying the most sensitive variable.
5. **Evidence Provenance & Conflicts (`evidenceEngine`):** Tracks claims classified as `VERIFIED`, `AI-DERIVED`, `USER-PROVIDED`, `UNVERIFIED`, or `CONTRADICTED`, flags source conflicts, and applies uncertainty penalties.
6. **Decision Memory & Timeline (`decisionMemoryEngine`):** Persists original vs. current conviction scores, assumption statuses (`HELD`, `FAILED`, `TESTING`), and timestamped lifecycle events.
7. **Re-Analysis ("RE-RUN ALPHA") (`reAnalysisEngine`):** Re-evaluates a decision against new evidence, market shifts, or weakened assumptions, producing an attributed score diff.
8. **Kill-Switches (`killSwitchEngine`):** Evaluates quantitative tripwires (`CRITICAL`, `HIGH`, `MODERATE`) with trigger actions (`RE-EVALUATION`, `PAUSE EXPANSION`, `IMMEDIATE LIQUIDATION`, `HEDGE RISK`).
9. **Impact Chain Cascade (`impactChainEngine`):** Traces a real-world event through `REAL_WORLD_EVENT → AFFECTED_VARIABLE → MODEL_IMPACT → FINANCIAL_IMPACT → DECISION_IMPACT → RECOMMENDED_ACTION`.
10. **Multi-Option Comparison (`comparisonEngine`):** Side-by-side comparison of strategic options (setup cost, revenue potential, break-even, risk/conviction scores, Monte Carlo P10/P50/P90 outcomes).
11. **Decision Autopsy (`autopsyEngine`):** Post-mortem evaluation comparing predicted vs. actual outcomes, variance category, first warning signal detection, and retrospective lessons.

### FR-5: 24/7 Autonomous Decision Radar & Monitoring (`/monitoring`)
- Displays monitored decisions (`Active 24/7`, `Alert Triggered`, `Verifying`) with live confidence deltas, success/downside/neutral probabilities, risk signals, monitored external sources (`regulatory`, `market`, `financial`, `competitive`, `tech`), recommended improvements, and sub-views for **24/7 Radar Stream**, **Impact Chain Cascade**, and **Kill-Switch Tripwires**.

### FR-6: History & Workspace Settings
- **History (`/history`, `/decisions`):** Dual-tab interface browsing local **Chat Sessions** (resume/delete/start new) and **Database Registry** records from `/api/decisions`.
- **Settings (`/settings`):** Displays live backend `/api` status, Firebase configuration state, and authentication readiness.

---

## 5. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Responsiveness & UX** | Responsive desktop sidebar (collapsible) and mobile drawer layout; smooth staged analysis animations (~450ms/stage in `analysisEngine`, ~750ms/step in `AnalysisContext`). |
| **Modularity & Extensibility** | Domain engines (`client/src/services/engines/*`) are pure and UI-agnostic, enabling deterministic demo engines to be swapped for live LLM/search APIs without UI changes. |
| **Resilience** | Backend operates in local-only fallback mode when Firebase env vars are absent; client chat sessions and decision memory gracefully fall back to defaults if `localStorage` is unavailable. |
| **Type Safety** | End-to-end TypeScript across both `client` (`tsc --noEmit`) and `server` (`tsc -p tsconfig.json`). |
| **Security & Config** | All cloud credentials (`FIREBASE_SERVICE_ACCOUNT`, `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_STORAGE_BUCKET`) are injected strictly via environment variables—never hardcoded. |

---

## 6. Out of Scope for V1 / Planned Future Milestones

- **User Authentication:** Multi-user login, RBAC, and team permissions (currently placeholder in `/settings`).
- **Live External AI & Web Search Providers:** Live LLM inference and external search provider integration (e.g., Brave Search) are abstracted behind engine interfaces and scheduled for subsequent milestones.
- **Persistent Stage Write Endpoints:** Server service helpers (`storeEvidence`, `storeResearch`, `storeDebate`, `storeVerification`, `storeRisk`, `storeVerdict`, `storeMonitoringConfig`, `uploadDocument`) are implemented in `server/src/services/decisions.ts` and ready to be exposed via additional REST routes in future milestones.
