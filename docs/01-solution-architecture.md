# WorldLens AI — Solution Architecture

**Version:** 1.0  
**Status:** Initial architecture baseline  
**Related document:** 00-project-charter.md

---

## 1. Architecture Objectives

The architecture must support:

- Multi-agent planning, delegation and execution.
- Specialised domain research.
- Controlled tool invocation.
- Context-aware reasoning and memory.
- Retrieval-augmented generation.
- Evidence collection and validation.
- Structured, traceable responses.
- Evaluation, observability and governance.
- Incremental evolution towards production deployment.

The architecture prioritises modularity, explicit interfaces and controlled agent collaboration.

## 2. Architectural Style

WorldLens adopts a supervisor-led hierarchical multi-agent architecture.

The Supervisor Agent owns task planning, delegation and orchestration. Specialist agents execute bounded responsibilities. The Synthesis Agent integrates validated findings into the final response.

Agents do not communicate through unrestricted peer-to-peer conversations. Coordination occurs through explicit orchestration state and typed contracts.

## 3. Logical Architecture Layers

### 3.1 Experience Layer

**Technology:** Streamlit

Responsibilities:
- Accept natural-language research requests.
- Display research progress.
- Present agent execution summaries.
- Display citations and supporting evidence.
- Maintain conversation interaction.

### 3.2 API Layer

**Technology:** FastAPI and Pydantic

Responsibilities:
- Expose application endpoints.
- Validate incoming requests.
- Manage conversation identifiers.
- Handle application-level authentication and authorisation.
- Stream responses where appropriate.
- Provide a stable interface between frontend and agent runtime.

### 3.3 Intelligence and Orchestration Layer

**Technologies:** Anthropic Claude API, LangGraph and LangChain

Responsibilities:
- Interpret user intent.
- Develop investigation plans.
- Select appropriate specialist agents.
- Execute delegated tasks.
- Manage graph state and conditional transitions.
- Recover from failures.
- Apply iteration limits and execution policies.

### 3.4 Context Engineering Layer

Responsibilities:
- Construct model context.
- Select relevant information.
- Prioritise instructions and evidence.
- Manage token budgets.
- Retrieve relevant conversation history.
- Maintain short-term and long-term memory.
- Compact or trim context when necessary.
- Prevent irrelevant context from degrading responses.

### 3.5 Tool and Integration Layer

**Technologies:** MCP Python SDK and REST APIs

Responsibilities:
- Discover available tools.
- Validate tool input schemas.
- Invoke authorised tools.
- Normalise tool results.
- Apply execution timeouts and error handling.
- Preserve tool provenance.
- Enforce permission boundaries.

A2A interoperability may be introduced when independent agent systems need to communicate through explicit agent-to-agent contracts.

### 3.6 Knowledge and Data Layer

**Platform:** Databricks Free Edition

Potential capabilities:
- Delta Lake for structured knowledge assets.
- Unity Catalog for governance.
- PySpark for data transformation.
- Retrieval and vector search capabilities where supported.
- MLflow capabilities where supported.

Platform capabilities must be verified before they become mandatory architectural dependencies.

### 3.7 Trust and Operations Layer

Responsibilities:
- Input and output validation.
- Prompt injection protection.
- Tool access controls.
- Evidence and citation validation.
- Evaluation datasets.
- Execution tracing.
- Token and cost monitoring.
- Latency and failure monitoring.
- Human approval where required.

## 4. Initial Agent Architecture

### 4.1 Supervisor Agent

The Supervisor is the primary orchestration authority.

Responsibilities:
- Understand the research question.
- Determine required domains.
- Create a structured execution plan.
- Delegate tasks.
- Track agent completion.
- Resolve execution failures.
- Decide whether additional research is required.
- Route validated results to synthesis.

### 4.2 Geography Agent

Responsibilities:
- Investigate geographic characteristics.
- Analyse spatial relationships.
- Identify regional and environmental context.
- Return evidence-backed findings.

### 4.3 History Agent

Responsibilities:
- Research historical periods and events.
- Establish timelines.
- Identify historical influences.
- Explain historical relationships.

### 4.4 Culture Agent

Responsibilities:
- Research traditions and cultural practices.
- Identify cultural influences.
- Analyse similarities and differences.
- Distinguish established evidence from interpretation.

### 4.5 Society Agent

Responsibilities:
- Investigate demographic and societal context.
- Analyse population and migration patterns.
- Identify relevant social and economic factors.

### 4.6 Research Agent

Responsibilities:
- Discover relevant information sources.
- Retrieve supporting material.
- Extract evidence.
- Record source metadata and provenance.

### 4.7 Validation Agent

Responsibilities:
- Verify factual claims against available evidence.
- Detect contradictions.
- Evaluate source relevance and reliability.
- Flag unsupported assertions.
- Identify uncertainty.

### 4.8 Synthesis Agent

Responsibilities:
- Integrate validated findings.
- Identify connections across domains.
- Construct a coherent explanation.
- Preserve source attribution.
- Communicate uncertainty.

## 5. End-to-End Request Lifecycle

Consider the question:

"Why do Edinburgh and North Berwick have different historical and cultural identities?"

### Step 1: Request ingestion

The user submits a natural-language request through Streamlit.

FastAPI validates the request and creates or retrieves the conversation context.

### Step 2: Intent analysis

The Supervisor Agent determines:
- Primary question.
- Research domains.
- Required depth.
- Evidence requirements.
- Whether external tools are necessary.

### Step 3: Investigation planning

The Supervisor produces a structured plan containing:
- Research tasks.
- Assigned specialist agents.
- Expected outputs.
- Dependencies.
- Completion criteria.

### Step 4: Agent delegation

The Supervisor delegates independent tasks to relevant specialist agents.

For example:
- Geography Agent investigates spatial and regional context.
- History Agent investigates historical development.
- Culture Agent investigates cultural identity.
- Research Agent retrieves supporting evidence.

Independent tasks may execute concurrently when safe and useful.

### Step 5: Tool execution

Agents request information through authorised tools.

The tool integration layer handles MCP servers and REST APIs.

Tool results are treated as untrusted external data until validated.

### Step 6: Context management

The Context Engineering Layer:
- Selects relevant information.
- Applies token budgets.
- Removes irrelevant context.
- Preserves important instructions and evidence.
- Maintains execution state.

### Step 7: Validation

The Validation Agent examines the collected findings.

It identifies:
- Unsupported claims.
- Conflicting evidence.
- Missing sources.
- Uncertain conclusions.

The Supervisor may request additional research when validation is insufficient.

### Step 8: Synthesis

The Synthesis Agent produces an integrated answer using validated evidence.

### Step 9: Response delivery

The API returns the response to Streamlit.

The interface presents:
- Final explanation.
- Supporting sources.
- Relevant domain findings.
- Research execution summary.
- Uncertainty disclosures where appropriate.

### Step 10: Observability and persistence

Execution metadata, evaluation information and relevant conversation state are persisted according to the data governance policy.

## 6. LangGraph Orchestration Model

The initial graph will conceptually contain:

START
  |
  v
REQUEST_ANALYSIS
  |
  v
SUPERVISOR_PLANNING
  |
  v
TASK_DISPATCH
  |
  +------> GEOGRAPHY_AGENT
  |
  +------> HISTORY_AGENT
  |
  +------> CULTURE_AGENT
  |
  +------> SOCIETY_AGENT
  |
  +------> RESEARCH_AGENT
  |
  v
RESULT_AGGREGATION
  |
  v
VALIDATION
  |
  +------> ADDITIONAL_RESEARCH (conditional)
  |
  v
SYNTHESIS
  |
  v
RESPONSE
  |
  v
END

This is a conceptual graph. The implementation will use explicit state schemas, conditional edges, bounded execution and error handling.

## 7. Agent Communication and Contracts

Agent communication must use typed, validated data structures.

Proposed contract categories:

- ResearchRequest
- InvestigationPlan
- AgentTask
- AgentResult
- EvidenceItem
- SourceReference
- ValidationResult
- SynthesisResult

Pydantic models will enforce:
- Required fields.
- Data types.
- Allowed status values.
- Structured evidence metadata.
- Validation constraints.

Raw unstructured agent messages must not become the sole mechanism of orchestration.

## 8. Context Engineering Design

Context engineering is a dedicated architectural capability.

The context system will distinguish:

### Instruction Context
System instructions, agent responsibilities and operational policies.

### Task Context
Current question, investigation plan and delegated task.

### Evidence Context
Retrieved documents, source metadata and supporting claims.

### Conversation Context
Relevant prior messages and user interaction state.

### Memory Context
Persisted information selected for future interactions.

### Execution Context
Graph state, task status, retries and tool execution metadata.

Context assembly must be selective and token-budget-aware.

## 9. MCP and A2A Integration

### MCP

MCP will provide a standardised mechanism for connecting agents to tools and external resources.

WorldLens will implement:
- MCP client functionality.
- MCP server functionality.
- Tool discovery.
- Schema validation.
- Tool invocation.
- Error handling.
- Access controls.

### A2A

A2A will be evaluated for interoperability between independently deployed agents or agent systems.

It will not replace LangGraph's internal orchestration responsibilities.

## 10. Knowledge Architecture

Databricks Free Edition is the primary knowledge platform.

The planned knowledge lifecycle:

Source Data
    |
    v
Ingestion
    |
    v
Transformation and Normalisation
    |
    v
Delta Lake Knowledge Assets
    |
    v
Metadata and Governance
    |
    v
Retrieval
    |
    v
Context Assembly
    |
    v
Agent Reasoning

Unity Catalog, Vector Search and MLflow capabilities will be used only after verifying their availability and limitations in the selected Free Edition environment.

## 11. Reliability and Failure Handling

The architecture must account for:

- LLM API timeouts.
- Rate limits.
- Invalid structured outputs.
- Tool execution failures.
- MCP connection failures.
- Missing or conflicting evidence.
- Agent execution failures.
- Context-window exhaustion.
- Partial task completion.

Controls include:
- Bounded retries.
- Timeouts.
- Structured error states.
- Fallback paths.
- Maximum graph iterations.
- Explicit incomplete-result reporting.

## 12. Security Boundaries

- API keys must never be committed to Git.
- External content is untrusted.
- Tool access must follow least privilege.
- Tool arguments must be validated.
- Sensitive information must be protected.
- Prompt injection must be considered at ingestion and tool boundaries.
- Agent permissions must be explicit.
- Human approval must be used for sensitive or consequential operations.

## 13. Deployment Direction

The initial development environment is local Windows with VS Code.

The intended application deployment direction is:
- FastAPI application backend.
- Streamlit user interface.
- Databricks Free Edition for knowledge and data workloads.
- Claude API for model inference.

Databricks Apps deployment will be evaluated against actual Free Edition support, application limitations and networking requirements before implementation.

## 14. Architecture Evolution

The architecture will evolve through documented Architecture Decision Records.

Significant changes require:
- A stated problem.
- Considered alternatives.
- Decision rationale.
- Consequences.
- Certification objective implications where relevant.

---

**Document owner:** WorldLens AI Project  
**Document status:** Initial solution architecture baseline
