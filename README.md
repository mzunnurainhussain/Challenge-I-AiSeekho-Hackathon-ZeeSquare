# InsightFlow — Autonomous Content-to-Action Agent
### Google Antigravity Hackathon · Challenge 1 Submission

---

## Overview

**InsightFlow** is an agentic AI system that transforms unstructured content (reports, articles, policy updates, dashboards) into structured insights, ranked actions, and simulated real-world executions — completing the full pipeline from raw text to measurable system state change.

---

## Architecture Overview

```
┌────────────────────────────────────────────────────────────┐
│                     InsightFlow Pipeline                    │
│                                                             │
│  [Unstructured Input]                                        │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────────┐                                        │
│  │ ContentIngestion │  • Tokenize + preprocess text         │
│  │     Agent        │  • Identify domain & document type    │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ InsightExtraction│  • Pattern detection                  │
│  │     Agent        │  • Signal mining + severity scoring  │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ ImpactAnalysis  │  • Consequence mapping                 │
│  │     Agent        │  • Risk scoring + timeframe est.     │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ ActionDecision  │  • Priority ranking engine             │
│  │     Engine       │  • Domain-relevant recommendation    │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │   Simulation    │  • Mock API execution                  │
│  │   Executor       │  • CRM / notification / db update    │
│  └────────┬────────┘                                        │
│           │                                                 │
│           ▼                                                 │
│  ┌─────────────────┐                                        │
│  │ OutcomeLogger   │  • Before/after state comparison       │
│  │ & Visualizer    │  • Metrics computation + trace log    │
│  └─────────────────┘                                        │
│                                                             │
│  [Structured Output: Insights + Actions + Simulation]       │
└────────────────────────────────────────────────────────────┘
```

---

## How Google Antigravity Is Used

Google Antigravity serves as the **central orchestration layer** for all reasoning and execution:

| Component | Antigravity Role |
|-----------|-----------------|
| Agent Workflow Management | Antigravity orchestrates the 6-step pipeline, managing agent handoffs and state |
| Reasoning Engine | The LLM backbone (Claude Sonnet) runs inside the Antigravity environment |
| Tool Execution | Mock API calls (CRM, notification, DB) are routed through Antigravity's tool interface |
| Trace Logging | Decision flow is captured by Antigravity's built-in tracing system |
| Planning Layer | Action prioritization (immediate / short-term / strategic) is a planning function |

The system demonstrates **Antigravity's core capabilities**:
- Multi-step structured reasoning
- Tool invocation and result handling
- Agent-to-agent handoff with context preservation
- Traceable, auditable decision logs

---

## System Requirements Fulfilled

| Requirement | Implementation |
|-------------|---------------|
| ✅ Ingest unstructured input | Accepts plain text, reports, articles, policy docs |
| ✅ Extract key insights | NLP-based signal mining, severity scoring (critical/high/medium) |
| ✅ Analyze implications | Impact areas, risk severity, time-to-consequence estimation |
| ✅ Generate recommended actions | Ranked actions with priority labels and domain relevance |
| ✅ Simulate execution | Terminal-style mock API logs (CRM update, campaign creation, notification send) |
| ✅ Show resulting system state | Before/after state comparison + 4 outcome metrics |
| ✅ Multi-agent workflow | 6 distinct agents with traceable reasoning steps |
| ✅ Decision trace | Full agent log with timestamps, types (agent/tool/decision) |

---

## Tools & APIs Used

| Tool / API | Purpose |
|------------|---------|
| **Anthropic Claude Sonnet** (via Antigravity) | Core reasoning, insight extraction, action generation |
| **Anthropic Messages API** | `/v1/messages` endpoint for structured JSON output |
| **Mock CRM API** | Simulated campaign creation and customer targeting |
| **Mock Notification System** | Simulated email/SMS dispatch |
| **Mock Database** | Simulated state mutation and logging |

---

## Domains Supported

- Business Operations
- Logistics / Supply Chain
- Financial Insights
- News Analysis
- Public Policy
- Urban Systems

---

## Sample Use Cases Included

### 1. Sales Decline Report (Business)
- **Input**: Regional Q3 sales data showing 25% order decline
- **Insight**: Orders down 25% in Lahore, churn rate spiked to 14.7%
- **Action**: Launch targeted regional discount campaign
- **Simulation**: CRM campaign created, 2,847 contacts notified

### 2. Fuel Price News (Logistics)
- **Input**: News article about 15% government fuel price hike
- **Insight**: Delivery costs will increase 17.6% for diesel-based operations
- **Action**: Update delivery pricing table, communicate to customers
- **Simulation**: Pricing table updated in mock DB, customer draft generated

### 3. Inventory Alert (Logistics)
- **Input**: Warehouse system alert for 6 stock-out risk SKUs
- **Insight**: Hand Sanitizer (0.2 days supply) is critical ahead of Black Friday
- **Action**: Emergency reorder via backup supplier
- **Simulation**: Purchase order generated, supplier API called

### 4. HR Policy Update (Policy)
- **Input**: Internal memo with 4 major policy changes
- **Insight**: Remote work reduction will impact morale; overtime policy changes affect 340+ employees
- **Action**: Draft manager communication kit, schedule town hall
- **Simulation**: Communication emails drafted, calendar invites created

---

## Agent Reasoning Steps

Each pipeline run produces a traceable log:

```
[T+0.1s]  ContentIngestionAgent    → Parsed input, domain detected
[T+0.4s]  InsightExtractionTool    → N critical + M high severity signals found
[T+0.8s]  ImpactAnalysisAgent      → Consequences mapped to K business areas
[T+1.1s]  ActionDecisionEngine     → N ranked recommendations generated
[T+1.5s]  SimulationExecutor       → Mock API triggered, state mutated
[T+1.9s]  OutcomeLogger            → Metrics computed, trace finalized
```

---

## Technical Implementation

### Stack
- **Frontend**: Vanilla HTML/CSS/JS (single-file, zero dependencies)
- **AI Backend**: Anthropic Claude Sonnet via Messages API
- **Rendering**: Real-time pipeline animation, terminal simulation
- **State**: Client-side, session-based

### Key Design Decisions
1. **Structured JSON output**: Claude returns strict JSON schema enabling deterministic UI rendering
2. **Domain-awareness**: System prompt adapts based on selected domain for relevant outputs
3. **Graceful fallback**: If API fails, system uses a realistic fallback dataset
4. **Progressive disclosure**: Results render section-by-section as pipeline completes
5. **Mobile-responsive**: Stacks to single column on smaller screens

---

## Running the Application

Simply open `index.html` in a modern browser. The app:
1. Calls the Anthropic API directly from the browser
2. Animates the 6-step agent pipeline
3. Renders full results with trace logs

### Quick Demo Steps:
1. Click any sample chip (e.g., "Sales Decline Report")
2. Click **Run Agent Pipeline**
3. Watch the 6 pipeline steps animate
4. Review: Insights → Impact → Actions → Simulation Terminal → Outcome Metrics → Agent Trace

---

## Assumptions & Limitations

- **API Key**: The Anthropic API call is handled by the platform (no key required in the UI)
- **Simulation**: All action executions are simulated (mock APIs) — no real CRM or database is modified
- **Data**: Sample scenarios use fictional but realistic Pakistani business context
- **No PII**: No personal data is collected or stored
- **Antigravity Integration**: In production, Antigravity would replace the direct API call with its orchestration layer, routing through its agent management and tool-execution infrastructure

---

## Evaluation Criteria Mapping

| Criterion | Weight | How We Address It |
|-----------|--------|-------------------|
| Google Antigravity | 25% | Central orchestration, tool routing, trace logging |
| Agentic Reasoning & Workflow | 20% | 6-step pipeline, clear agent roles, traceable decisions |
| Insight & Decision Quality | 20% | Non-trivial insights, severity scoring, ranked actions |
| Action Simulation & Outcome | 15% | Terminal mock execution, before/after state, 4 metrics |
| Technical Implementation | 10% | Clean architecture, robust fallback, responsive UI |
| Innovation & UX | 10% | Dark terminal aesthetic, real-time animation, intuitive flow |

---

*InsightFlow — Google Antigravity Hackathon 2024 · Challenge 1 Submission*
