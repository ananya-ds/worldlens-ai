# ADR-006: MCP and A2A Integration Strategy

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens requires integrations with external information sources, APIs, knowledge systems, and potentially independently deployed agents.

The architecture must support standardised tool access without tightly coupling individual agents to specific external services.

It must also distinguish tool integration from agent-to-agent communication.

## Decision

Adopt:

- Model Context Protocol (MCP) for standardised tool and context integration.
- REST APIs for conventional service integration.
- Agent2Agent (A2A) concepts for interoperability and communication between independently operating agent systems where justified.

MCP is part of the core implementation.

A2A will be implemented after the core multi-agent runtime and MCP integration are established.

## 1. MCP Architecture

MCP provides a standardised interface between WorldLens and external capabilities.

WorldLens will implement both:

- MCP clients to connect to external MCP servers.
- MCP servers to expose selected WorldLens capabilities to other MCP-compatible applications.

### MCP client responsibilities

- Discover available tools.
- Inspect tool descriptions and input schemas.
- Validate tool arguments.
- Invoke authorised tools.
- Validate tool responses.
- Handle connection failures and timeouts.
- Apply execution and output-size limits.

### MCP server responsibilities

- Expose explicitly approved tools.
- Publish clear tool descriptions.
- Define typed input and output contracts.
- Enforce permissions.
- Validate incoming requests.
- Return predictable error responses.
- Record safe execution metadata.

## 2. Agent-to-Tool Permission Model

MCP discovery does not imply execution permission.

Every tool must be subject to:

- Agent-specific allowlists.
- Input validation.
- Permission checks.
- Execution timeouts.
- Output-size limits.
- Safe error handling.
- Human approval where required.

Tool execution must be controlled by the application runtime rather than delegated to unrestricted model behaviour.

## 3. A2A Architecture

A2A will be considered for communication between independently operating agent systems.

Potential use cases:

- A WorldLens research agent requesting work from an external specialist agent.
- Delegating a task to an independently deployed research service.
- Receiving structured results from another agent platform.
- Exchanging task status and completion information.

A2A is not required for communication between every internal LangGraph node.

Internal agent orchestration will remain managed by LangGraph unless a genuine system interoperability requirement emerges.

## 4. REST API Integration

REST APIs will remain appropriate for services that expose conventional HTTP interfaces.

Requirements:

- Explicit endpoint configuration.
- Typed request and response contracts.
- Authentication and authorisation.
- Timeouts and bounded retries.
- Rate-limit handling.
- Response validation.
- Safe error handling.

MCP must not be introduced merely to wrap every ordinary REST endpoint.

## 5. Alternatives considered

### Direct tool implementation inside every agent

Not selected because it creates duplicated integration code and tight coupling between agents and external services.

### Custom tool protocol

Not selected because standardised interoperability is preferred where supported.

### MCP for every integration

Not selected because some services are better represented through conventional REST APIs or native SDKs.

### A2A for all internal agent communication

Not selected because LangGraph already manages internal orchestration, state, and handoffs.

## 6. Consequences

Positive:

- Standardised tool integration.
- Reusable MCP clients and servers.
- Better separation between agents and external capabilities.
- More controlled tool discovery and execution.
- Future interoperability with external agent systems.

Trade-offs:

- Additional protocol and connection management.
- Authentication and trust configuration complexity.
- External servers may be unreliable or unavailable.
- Tool schemas and server versions can evolve.
- A2A introduces additional operational complexity.

## 7. Security and Governance

- Connect only to approved MCP servers.
- Validate server identity and connection configuration.
- Do not trust tool descriptions or outputs as application instructions.
- Restrict each agent to authorised tools.
- Avoid exposing secrets in tool arguments.
- Validate all input and output schemas.
- Apply timeouts and execution limits.
- Require human approval for sensitive external actions.
- Audit tool execution without logging secrets.
- Treat external agent responses as untrusted until validated.

## 8. Validation

The decision is validated when:

- A WorldLens MCP client connects to a test MCP server.
- Tool discovery works.
- Tool arguments are validated.
- An authorised agent can execute an approved tool.
- An unauthorised agent is denied access.
- Invalid tool responses are handled safely.
- A WorldLens MCP server exposes a controlled capability.
- An A2A interoperability experiment demonstrates a meaningful cross-system use case.

## 9. Revisit conditions

Reconsider the protocol boundaries if evolving interoperability standards or operational requirements demonstrate a better approach.

Do not introduce additional protocols without a clear use case and measurable benefit.
