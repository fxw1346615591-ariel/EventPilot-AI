# Architecture and design decisions

The final implementation uses React/TypeScript/Vite, FastAPI/Python, four business agents, an LLM abstraction, JSON fixtures and SQLite. It does not use a separate Supervisor Agent or the earlier Streamlit design.

## Planning gate

```mermaid
flowchart LR
    A[Customer message] --> B[LLM structured suggestion]
    B --> C[Python validation]
    C --> D{Six requirement groups complete?}
    D -->|No| E[Focused follow-up]
    E --> A
    D -->|Yes| F[Timed service plan]
    F --> G{Customer confirms?}
    G -->|Revise| F
    G -->|Yes| H[Procurement]
```

The six groups are event type, exact date/start/end time, location, guest count, budget and requested services. Model suggestions are validated before workflow transitions. Supplier facts come from the catalogue. Finance applies a 10% service fee and 10% contingency; an over-budget case can trigger one bounded reselection. See the [original project guide](original-project-guide.md) for details.

## State and integration

- Customer and supplier interfaces communicate with the backend through REST endpoints.
- Workflow services coordinate agents and business rules.
- Conversation sessions and demo checkpoints are in memory; procurement and operations use local SQLite persistence where implemented.
- Mock supplier data is JSON. The interactive classroom scenario uses three shortlisted venue suppliers; other services use marked mock replies.

Original [architecture notes](architecture.md), [API contract](api-contract.md) and [vendor interface specification](vendor-data-and-interfaces.md) are retained for technical reference.
