# ADR-005: FastAPI and Streamlit Application Architecture

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens requires an interactive experience for submitting investigations, monitoring agent execution, reviewing evidence, and exploring synthesised findings.

The application also requires a backend API that can independently manage agent execution, context, integrations, and security.

## Decision

Use:

- FastAPI as the backend API framework.
- Streamlit as the initial frontend framework.
- LangGraph as the independently organised agent runtime.

Streamlit communicates with FastAPI through HTTP APIs.

## Responsibilities

### Streamlit frontend

- Investigation request submission.
- Investigation progress and status.
- Agent execution visualisation.
- Evidence and source presentation.
- Structured findings and conclusions.
- Conversation and investigation history.
- Error and uncertainty presentation.

### FastAPI backend

- Request validation.
- API endpoints.
- Authentication and authorisation boundaries.
- Investigation lifecycle management.
- Agent runtime invocation.
- Context and memory coordination.
- Tool integration.
- Response validation.
- Error handling.

### Agent runtime

- LangGraph workflow execution.
- Supervisor and specialist agents.
- Delegation and handoffs.
- Tool execution coordination.
- Validation and synthesis.

## API design

Initial API endpoints:

| Method | Endpoint | Responsibility |
|---|---|---|
| GET | /health | Basic application health |
| GET | /ready | Dependency readiness |
| POST | /investigate | Start an investigation |
| GET | /investigate/{id} | Retrieve investigation status and result |
| GET | /investigate/{id}/events | Retrieve execution events |

Endpoint contracts will be defined using Pydantic models.

Long-running investigations may use background execution and persistent workflow state rather than relying on a single synchronous HTTP request.

## Alternatives considered

### Streamlit-only application

Not selected because tightly coupling UI, orchestration, and integrations would make the application harder to test, scale, and expose through other clients.

### FastAPI with React

Not selected for the initial implementation because it introduces a separate frontend ecosystem and additional development complexity.

React may be considered if the application later requires capabilities that Streamlit cannot reasonably provide.

### Gradio

Not selected because Streamlit is the agreed initial frontend framework and is suitable for the intended interactive knowledge experience.

## Consequences

Positive:

- Clear separation of frontend and backend.
- Independently testable API and agent runtime.
- Reusable APIs for future clients.
- Easier security and integration boundaries.
- Streamlit enables rapid development of interactive interfaces.

Trade-offs:

- Two application processes during local development.
- HTTP communication introduces additional latency and error handling.
- Deployment must coordinate frontend and backend configuration.
- Streamlit may require custom components for advanced interaction patterns.

## Engineering rules

- Keep business logic outside Streamlit UI code.
- Keep agent orchestration outside API route handlers.
- Define API contracts with Pydantic.
- Use typed service interfaces.
- Validate all external input.
- Do not expose backend secrets in frontend code.
- Apply request timeouts and error handling.
- Keep API routes modular.
- Test frontend-facing API contracts independently.

## Validation

The decision is validated when:

- FastAPI exposes the initial health endpoint.
- Streamlit can communicate with FastAPI.
- Investigation requests pass through validated API contracts.
- The backend can invoke the agent runtime.
- API and application components can be tested independently.

## Revisit conditions

Reconsider the frontend framework if Streamlit limitations materially affect the intended user experience, deployment, accessibility, or performance requirements.
