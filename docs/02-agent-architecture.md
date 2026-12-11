# WorldLens AI — Agent Architecture

**Version:** 1.0
**Status:** Initial architecture baseline
**Related documents:** 00-project-charter.md, 01-solution-architecture.md

---

## 1. Purpose

This document defines the logical design, responsibilities, communication contracts and execution behaviour of WorldLens AI agents.

The architecture uses LangGraph as its primary orchestration framework and Anthropic Claude as its primary reasoning model.

The objective is to build a coordinated multi-agent research system rather than a collection of independent conversational agents.

## 2. Architectural Principles

1. A central supervisor controls task orchestration.
2. Each specialist agent has a clearly bounded responsibility.
3. Agent inputs and outputs use typed contracts.
4. Agents receive only the context necessary for their assigned tasks.
5. Independent research tasks may execute concurrently.
6. Shared state is updated through controlled mechanisms.
7. Agent execution must have explicit completion criteria.
8. Retries and recursive delegation must be bounded.
9. Evidence provenance must survive every handoff.
10. The final response must distinguish evidence from interpretation.

## 3. Agent Hierarchy

### 3.1 Supervisor Agent

The Supervisor is responsible for the overall investigation.

Responsibilities:
- Interpret the user's request.
- Identify research domains.
- Assess complexity and evidence requirements.
- Construct an investigation plan.
- Select specialist agents.
- Assign tasks and dependencies.
- Monitor task execution.
- Handle failures and incomplete results.
- Determine whether additional research is necessary.
- Initiate final synthesis.

The Supervisor owns orchestration decisions but should not perform every specialist task itself.

### 3.2 Geography Agent

Responsibilities:
- Investigate physical and human geography.
- Identify spatial relationships.
- Analyse regional characteristics.
- Retrieve relevant geographical evidence.
- Return findings with provenance.

### 3.3 History Agent

Responsibilities:
- Investigate historical events and periods.
- Build historical timelines.
- Identify historical causes and consequences.
- Connect historical developments across locations.
- Return claims with supporting sources.

### 3.4 Culture Agent

Responsibilities:
- Investigate traditions and cultural practices.
- Analyse heritage and cultural influences.
- Compare cultural identities.
- Distinguish documented traditions from interpretation.

### 3.5 Society Agent

Responsibilities:
- Investigate demographic characteristics.
- Analyse migration and urbanisation.
- Identify social and economic developments.
- Provide relevant societal context.

### 3.6 Research Agent

Responsibilities:
- Discover appropriate information sources.
- Retrieve documents and data.
- Extract relevant evidence.
- Normalise source metadata.
- Record provenance.
- Identify gaps in available information.

The Research Agent provides research support. It does not independently certify factual correctness.

### 3.7 Validation Agent

Responsibilities:
- Evaluate factual claims.
- Examine supporting evidence.
- Detect contradictions.
- Identify weak or missing sources.
- Flag unsupported conclusions.
- Assign validation outcomes.
- Recommend additional research where necessary.

The Validation Agent must not claim independent verification when the available evidence is insufficient.

### 3.8 Synthesis Agent

Responsibilities:
- Integrate validated findings.
- Identify relationships across research domains.
- Construct a coherent explanation.
- Preserve citations and source references.
- Represent uncertainty.
- Generate the final structured response.

## 4. Agent Execution Lifecycle

The intended lifecycle is:

1. Request received.
2. Supervisor analyses intent.
3. Supervisor generates an investigation plan.
4. Tasks are created with explicit identifiers.
5. Tasks are assigned to specialist agents.
6. Independent tasks execute concurrently where appropriate.
7. Results are aggregated.
8. Evidence undergoes validation.
9. Supervisor decides whether further research is required.
10. Synthesis Agent creates the final answer.
11. Response is returned and execution metadata is recorded.

## 5. Agent Task Contract

Every delegated task should contain:

- task_id
- investigation_id
- assigned_agent
- objective
- research_question
- required_context
- expected_output
- evidence_requirements
- dependencies
- priority
- execution_status
- maximum_attempts

A task must have a defined scope and completion condition.

## 6. Agent Result Contract

Every specialist result should contain:

- task_id
- agent_id
- status
- summary
- findings
- evidence_items
- limitations
- unresolved_questions
- execution_metadata

A specialist must be able to return a partial or failed result without fabricating a successful conclusion.

## 7. Evidence Contract

EvidenceItem should include:

- evidence_id
- claim
- source_reference
- source_title
- source_url where available
- source_type
- retrieved_at
- relevant_excerpt
- supporting_context
- confidence_assessment
- validation_status

Confidence is an assessment, not proof of correctness.

Evidence must remain associated with its originating source throughout the workflow.

## 8. LangGraph State Design

The initial graph state should support:

### Request State
- investigation_id
- conversation_id
- user_question
- request_timestamp

### Planning State
- investigation_plan
- selected_domains
- execution_dependencies

### Task State
- assigned_tasks
- completed_tasks
- failed_tasks
- pending_tasks

### Research State
- agent_results
- evidence_items
- unresolved_questions

### Validation State
- validation_results
- detected_conflicts
- additional_research_required

### Context State
- selected_context
- memory_references
- context_budget
- retrieval_metadata

### Response State
- synthesis_result
- final_answer
- citations
- response_status

The implementation must use explicit reducers or controlled state updates for fields that can receive concurrent results.

Large documents and raw research payloads should not automatically be copied into every agent's context.

## 9. Delegation and Routing

The Supervisor selects agents based on task requirements.

Example:

Question:
"How have geography, history and culture shaped Edinburgh and North Berwick differently?"

Potential delegation:

- Geography Agent: Compare geographical and regional characteristics.
- History Agent: Investigate their historical development.
- Culture Agent: Examine cultural identity and heritage.
- Research Agent: Retrieve supporting sources.

The Supervisor determines whether these tasks are independent and can run concurrently.

Tasks with dependencies must execute in the appropriate order.

## 10. Parallel Execution

Parallel execution should be used when:
- Tasks are independent.
- Each agent has sufficient context.
- Results do not require another agent's output.
- Concurrent execution does not exceed API or resource limits.

Parallel execution must account for:
- Shared-state update conflicts.
- Rate limits.
- Partial task failures.
- Cancellation and timeout behaviour.
- Result ordering and deterministic aggregation.

## 11. Validation and Recovery

The validation process should produce explicit outcomes:

- ACCEPTED
- NEEDS_MORE_EVIDENCE
- CONFLICTING_EVIDENCE
- REJECTED
- INCOMPLETE

If validation is insufficient, the Supervisor may:
- Request additional research.
- Reassign a task.
- Narrow the original question.
- Return a qualified answer.
- Report that the evidence is insufficient.

The graph must enforce maximum iterations and retry limits to prevent infinite execution.

## 12. Memory and Context Isolation

Different memory categories must remain logically separated:

### Shared Investigation Context
Information required by multiple agents during one investigation.

### Agent Working Context
Temporary information required by a specific agent.

### Conversation Memory
Relevant interaction history associated with a conversation.

### Long-Term Knowledge
Persisted knowledge and reusable information retrieved from governed knowledge sources.

Agents must not automatically receive the entire conversation history or all available memory.

## 13. Tool Permissions

Tool access is controlled through explicit agent permissions.

Examples:
- Geography Agent: geographic research tools.
- History Agent: historical research tools.
- Research Agent: approved source discovery and retrieval tools.
- Validation Agent: source inspection and evidence comparison tools.

The Supervisor coordinates access but should not bypass tool-level authorisation.

Tool schemas and outputs must be validated.

External content is always treated as untrusted input.

## 14. Human-in-the-Loop

Human approval may be required for:
- Sensitive external actions.
- High-impact operations.
- Changes to governed knowledge.
- Actions involving protected information.
- Decisions requiring human judgement.

Research-only workflows should not introduce unnecessary approval interruptions.

LangGraph interrupt and resume functionality will be evaluated for these workflows.

## 15. Observability

Every investigation should provide traceable execution metadata:

- Investigation identifier.
- Agent identifier.
- Task identifier.
- Start and completion times.
- Model and model configuration.
- Tool calls.
- Token usage where available.
- Retry count.
- Execution status.
- Errors.
- Validation outcome.

Sensitive prompt content and credentials must not be indiscriminately written to logs.

## 16. Agent Evaluation

Agents will be evaluated independently and as a complete system.

Potential evaluation dimensions:
- Task completion accuracy.
- Evidence relevance.
- Evidence completeness.
- Source quality.
- Tool selection.
- Structured output validity.
- Delegation quality.
- Claim validation quality.
- Final synthesis quality.
- Latency and token efficiency.

Evaluation must use representative test datasets and measurable criteria.

## 17. Implementation Strategy

The first implementation will establish:
1. Pydantic agent contracts.
2. Shared LangGraph state.
3. Supervisor node.
4. One specialist agent.
5. Task delegation.
6. Result aggregation.
7. Validation.
8. Synthesis.

Additional agents will be introduced incrementally.

A single-agent baseline will be retained for comparison during evaluation.

## 18. Future Architecture Extensions

Potential future capabilities:
- Nested subgraphs.
- Dynamic agent selection.
- Specialist agent registries.
- MCP tool discovery.
- A2A interoperability.
- Human approval workflows.
- Persistent memory.
- Agent-level evaluation.
- Cost-aware model routing.

These extensions must be justified by measurable requirements rather than added solely for architectural complexity.

---

**Document owner:** WorldLens AI Project
**Document status:** Initial agent architecture baseline
