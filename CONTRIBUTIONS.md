# Individual contribution | 个人贡献

**Xiaowen Fan (范孝文)** — Event Planner module, shared development with a teammate.

The scope below follows the original Stage 2 group contribution statement. That statement is not included because it contains student identifiers.

| Contribution | Business purpose |
| --- | --- |
| Customer requirement collection and interpretation | Convert conversational input into usable event requirements |
| Event proposal generation | Prepare an actionable event plan |
| Service scheduling | Define arrival, start and end times |
| Plan confirmation | Support customer review before procurement |
| Planner-to-procurement connection | Hand off the confirmed plan to the next business module |

## Relevant shared code for a technical walkthrough

- [Event Planner Agent](backend/src/agents/event_planner.py)
- [Planner workflow service](backend/src/services/planner_workflow_service.py)
- [Event session service](backend/src/services/event_session_service.py)
- [Planner unit tests](backend/tests/unit/test_event_planner_agent.py)
- [Planner and vendor integration tests](backend/tests/integration/test_planner_vendor_flow.py)

These links identify relevant shared implementation and tests, not exclusive file authorship. The source archive does not establish individual line-by-line ownership.

## Team attribution

The five-person team delivered the overall system, including the customer frontend and supplier portal, procurement, finance, operations, integration and testing. This portfolio is a copy of the collaborative academic project, not a claim of sole authorship. No additional open-source license is asserted.
