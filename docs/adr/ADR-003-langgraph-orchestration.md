# ADR-003: LangGraph as the Primary Agent Orchestration Framework

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens is designed as a multi-agent knowledge intelligence platform.

Its workflows may involve:

- A supervisor planning an investigation.
- Multiple specialist agents researching different dimensions.
- Parallel task execution.
- Conditional routing based on intermediate findings.
- Shared and isolated agent state.
- Tool execution and external integrations.
- Validation and evidence verification.
- Human approval checkpoints.
- Recovery from failures and interrupted workflows.

A simple sequence of LLM calls is insufficient for these requirements.

## Decision

Use LangGraph as the primary agent orchestration framework.

Use LangChain where its abstractions and integrations provide value, but do not make LangChain chains the controlling orchestration architecture.

LangGraph will manage:

- Graph state.
- Nodes and edges.
- Conditional routing.
- Supervisor-worker orchestration.
- Agent delegation and handoffs.
- Parallel execution.
- Checkpointing and persistence.
- Interrupts and human-in-the-loop workflows.
- Retry and recovery patterns.

## Initial architecture

The initial graph will contain logical components for:

1. Supervisor.
2. Geography Agent.
3. History Agent.
4. Culture Agent.
5. Society Agent.
6. Research Agent.
7. Validation Agent.
8. Synthesis Agent.

The final implementation may combine, split, or introduce agents when justified by measurable responsibilities and system complexity.

## State management

The graph will use explicitly defined state schemas.

State design must distinguish:

- User request.
- Investigation plan.
- Agent assignments.
- Agent results.
- Evidence and source references.
- Validation findings.
- Execution metadata.
- Errors and retry information.
- Human approval status.
- Final response.

State fields must be typed and validated.

Agents should receive only the context necessary for their assigned work.

## Alternatives considered

### Sequential LangChain chains

Not selected as the primary orchestration mechanism because complex conditional routing, delegation, recovery, and persistent workflow state require stronger workflow control.

### Independent autonomous agents

Not selected because unrestricted independent agents introduce coordination, security, cost, and observability challenges.

### Custom orchestration implemented from scratch

Not selected because it would add unnecessary complexity before the application demonstrates a need for custom orchestration infrastructure.

### Microsoft Agent Framework and Google ADK

Not selected as core runtime frameworks because LangGraph is the agreed primary orchestration framework.

Their concepts and capabilities will be compared through optional architecture exercises.

## Consequences

Positive:

- Explicit and inspectable execution graphs.
- Flexible agent delegation.
- Controlled state transitions.
- Conditional and parallel execution.
- Checkpointing and human approval patterns.
- Better workflow observability and testing.

Trade-offs:

- More design effort than simple chains.
- Graph state requires careful schema evolution.
- Checkpoint persistence introduces storage and recovery considerations.
- Parallel agent execution can increase latency and token cost.
- Framework upgrades require compatibility testing.

## Agent design rules

- Every agent must have a clear responsibility.
- Every agent must have explicit input and output contracts.
- Tool access must be permission-controlled.
- Agents must not silently modify another agent's responsibilities.
- External evidence must retain source provenance.
- Validation must be an explicit workflow stage.
- Retries must be bounded.
- Human approval must be supported for consequential actions.
- Cycles must have termination conditions and execution budgets.

## Observability requirements

The orchestration layer must expose:

- Node execution status.
- Agent handoffs.
- Execution duration.
- Tool calls.
- State transitions.
- Retry attempts.
- Failure reasons.
- Token usage where available.

Sensitive state and credentials must not be exposed through traces.

## Validation

The decision is validated when:

- A graph can execute a basic investigation.
- The supervisor can delegate to specialist agents.
- Conditional routing works.
- Parallel execution can be tested.
- State transitions are validated.
- Failures can be handled safely.
- Human approval can interrupt and resume a workflow.
- Agent-level and graph-level tests pass.

## Revisit conditions

Reconsider the orchestration framework only if measured requirements demonstrate that LangGraph cannot satisfy important workflow, performance, reliability, or maintainability needs.
