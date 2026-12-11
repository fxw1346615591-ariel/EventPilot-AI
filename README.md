# EventPilot | AI Event Management

**A full-stack, multi-agent prototype for managing an event from the first customer message to final settlement.**

[中文介绍](README_CN.md) · [My contributions](CONTRIBUTIONS.md) · [Run locally](docs/getting-started.md) · [Technical architecture](docs/portfolio-architecture.md)

![Python](https://img.shields.io/badge/Python-backend-3776AB) ![FastAPI](https://img.shields.io/badge/FastAPI-REST-009688) ![React](https://img.shields.io/badge/React-TypeScript-087EA4) ![AI](https://img.shields.io/badge/LLM-OpenAI%20%2F%20Mock-555555)

## Product overview

Event planning often involves repeated coordination between customers, suppliers and finance teams. EventPilot explores a conversational alternative: customers describe their needs, review a timed service plan, approve supplier quotations and follow the event through execution and simulated settlement.

This is a postgraduate team project developed at the University of Sydney (ELEC5620). It is an academic prototype, not a commercial booking or payment service.

| 4 business agents | 51 fictional suppliers | 10 service categories |
| --- | --- | --- |
| Planning, procurement, finance and operations | Catalogue-backed matching | Venue, photography, catering and more |

## My role — Xiaowen Fan

Co-developed the **Event Planner** module with a teammate. My contributions covered customer requirement collection and interpretation, event proposal generation, service scheduling, plan confirmation and the handoff from the confirmed plan to procurement. The rest of the system was developed collaboratively by the team.

[Contribution details and relevant source files →](CONTRIBUTIONS.md)

## Product capabilities

- **Conversational planning:** extract six requirement groups, ask focused follow-up questions and generate a timed service plan that customers can revise.
- **Supplier procurement:** filter catalogue facts, compare quotations and explain selections based on preferences and budget.
- **Financial management:** calculate service fees and contingency, validate the total budget, and simulate deposit and final payments.
- **Event operations:** track arrival and service progress, handle supplier delays with customer approval, and record event acceptance and optional feedback.
- **Controlled AI workflow:** validate model output with Python rules; require customer confirmation before procurement and approval before booking.

## How the system works

```mermaid
flowchart TD
    A[Customer chat] --> B[Event Planner: requirements and proposal]
    B --> C{Customer confirms plan?}
    C -->|Revise| B
    C -->|Confirm| D[Vendor Procurement: shortlist and quotes]
    D --> E[Finance: total budget check]
    E -->|Over budget| F[Bounded supplier reselection]
    F --> E
    E -->|Within budget| G[Customer approves quotation]
    G --> H[Supplier confirmation and simulated deposit]
    H --> I[Operations: execution and delay handling]
    I --> J[Customer accepts event completion]
    J --> K[Simulated final payment and feedback]
```

If the bounded reselection cannot resolve an over-budget case, it returns to planning. Workflow services coordinate the four business agents; there is no separate Supervisor Agent.

## Technical architecture

```mermaid
flowchart TB
    UI[React + TypeScript customer chat and supplier portal] --> API[FastAPI REST API]
    API --> W[Python workflow and session services]
    W --> P[Event Planner]
    W --> V[Vendor Procurement]
    W --> F[Financial Manager]
    W --> O[Event Operations]
    P --> L[LLM abstraction: Mock or OpenAI]
    V --> L
    V --> C[JSON vendor catalogue and mock replies]
    W --> S[SQLite operational records]
```

Conversation sessions and demo checkpoints are held in memory. SQLite persists procurement and operations records where implemented. See [architecture details](docs/portfolio-architecture.md).

## Try the prototype locally

The default mock mode requires no API key. Use Python 3.12 and Node.js 20 (the original CI versions).

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r backend/requirements.txt
python -m uvicorn src.api.app:app --app-dir backend --port 8000
```

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open [customer chat](http://localhost:5173/) or [supplier portal](http://localhost:5173/?view=vendor). The links work only while the local services are running.

Example prompt supported by the original fictional dataset:

> I need a conference in Sydney on 16 December 2026 from 9 am to 5 pm for 50 guests. My budget is $100000 and I need a venue, lighting and event staff.

The dataset uses fixed dates in December 2026; a future demo may require updating its availability fixtures and date-sensitive logic. See the [demo walkthrough](docs/demo-walkthrough.md) and [setup guide](docs/getting-started.md).

## Repository guide

| Path | Purpose |
| --- | --- |
| `frontend/` | React customer interface and supplier portal |
| `backend/src/agents/` | Four business agents |
| `backend/src/services/` | Workflow, session and persistence logic |
| `backend/src/llm/` | Local demo and OpenAI clients |
| `backend/data/` | Fictional catalogue and mock responses |
| `backend/tests/` | Unit and integration test suite |
| `.github/workflows/ci.yml` | Original backend and frontend CI workflow |
| `docs/` | Architecture, setup, API and demo documentation |

## Quality and limitations

The original repository includes 18 test modules and a GitHub Actions workflow. Run `python -m pytest backend/tests -q` and `npm run build` in `frontend/` to verify the application. This portfolio package has not been runtime-validated: the packaging environment lacked the OpenAI Python dependency and cached frontend dependencies. No passing CI or live deployment is claimed.

Supplier data, booking and payment are simulated. The supplier portal and demo recovery controls are designed for classroom use, not public production access. Do not expose this prototype to real customer data or payments. No open-source license is granted by this portfolio copy; the project remains a collaborative academic work.
