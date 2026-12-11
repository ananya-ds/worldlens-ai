# WorldLens AI — Context Engineering Architecture

**Version:** 1.0
**Status:** Initial architecture baseline
**Related documents:** 00-project-charter.md, 01-solution-architecture.md, 02-agent-architecture.md

---

## 1. Purpose

This document defines the context engineering architecture for WorldLens AI.

The context engineering system controls how information is collected, selected, prioritised, transformed, stored and delivered to language models and agents.

Its objective is to maximise the relevance and usefulness of model context while controlling token consumption, latency, cost and information loss.

Context engineering is a first-class architectural subsystem, not merely a prompt template or retrieval component.

## 2. Design Principles

1. Context must be selected according to the current task.
2. More context does not automatically produce better answers.
3. Every agent receives a bounded context.
4. Instructions, evidence, memory and execution state remain logically distinct.
5. Source provenance must be preserved.
6. Context selection must be measurable.
7. Token budgets must be explicit.
8. Compaction must preserve critical facts and constraints.
9. Untrusted content must remain distinguishable from trusted instructions.
10. Context must be assembled dynamically rather than copied indiscriminately.

## 3. Context Categories

### 3.1 Instruction Context

Contains:
- System instructions.
- Agent responsibilities.
- Operational policies.
- Output requirements.
- Tool usage rules.
- Safety constraints.

Instruction context has high priority and must not be overridden by retrieved documents or external tool outputs.

### 3.2 Task Context

Contains:
- Current user question.
- Investigation objective.
- Assigned task.
- Expected output.
- Relevant dependencies.
- Completion criteria.

### 3.3 Evidence Context

Contains:
- Retrieved documents.
- Source metadata.
- Relevant excerpts.
- Supporting claims.
- Conflicting evidence.
- Retrieval and validation metadata.

Evidence context must preserve source provenance.

### 3.4 Conversation Context

Contains:
- Relevant previous messages.
- Conversation objectives.
- User-provided constraints.
- Clarifications.
- Relevant decisions.

The entire conversation history must not automatically be passed to every agent.

### 3.5 Memory Context

Contains selected persistent information that may be useful in future investigations.

Memory must be separated from the current task state.

### 3.6 Execution Context

Contains:
- Graph state.
- Task identifiers.
- Agent status.
- Tool execution metadata.
- Retry counts.
- Intermediate results.
- Validation status.

Execution context supports orchestration and should not automatically be exposed in full to the LLM.

## 4. Context Engineering Lifecycle

The proposed lifecycle is:

1. Receive task and current execution state.
2. Identify required context categories.
3. Retrieve candidate information.
4. Filter information by relevance and permissions.
5. Rank selected information.
6. Allocate token budgets.
7. Construct agent-specific context.
8. Validate context completeness and safety.
9. Invoke the model.
10. Evaluate the output.
11. Update memory or execution state where appropriate.
12. Compact or discard obsolete context.

## 5. Context Assembly Engine

The Context Assembly Engine is responsible for constructing the final context supplied to a model.

Inputs:
- Agent identity.
- Agent instructions.
- Current task.
- Investigation state.
- Retrieved evidence.
- Relevant conversation memory.
- Available tool descriptions.
- Token budget.

Outputs:
- Structured model messages.
- Selected evidence.
- Context metadata.
- Token estimates.
- Excluded information.
- Context quality indicators.

The engine should be implemented as an independent module so that different agents can use different context assembly strategies.

## 6. Context Selection and Prioritisation

Candidate context should be evaluated according to:

- Relevance to the current task.
- Source quality.
- Recency where relevant.
- Evidence strength.
- Information completeness.
- Redundancy.
- Agent-specific usefulness.
- Security classification.
- Token cost.

Selection must consider both semantic relevance and explicit task requirements.

High-priority instructions and required evidence must not be discarded merely because a retrieval ranking score is low.

## 7. Token Budget Management

Every model request must have an explicit context budget.

The available budget depends on:
- Model context-window capacity.
- Reserved output tokens.
- Model-specific message overhead.
- Tool definitions.
- System instructions.
- Conversation history.
- Retrieved evidence.

The context budget should be allocated dynamically.

Potential allocation categories:

- System instructions.
- Task description.
- Conversation history.
- Retrieved evidence.
- Tool descriptions.
- Agent working context.
- Reserved output capacity.

Initial allocations will be configurable and evaluated empirically rather than treated as permanent percentages.

Token estimation must account for the selected model's tokenizer and message format where possible.

## 8. Memory Architecture

WorldLens will use logically separated memory categories.

### 8.1 Working Memory

Purpose:
- Maintain temporary information during an investigation.
- Store intermediate findings.
- Track agent progress.
- Support task coordination.

Lifecycle:
- Created during investigation.
- Updated during execution.
- Retained only as long as required by the workflow.

### 8.2 Conversation Memory

Purpose:
- Preserve relevant information across turns.
- Maintain investigation continuity.
- Recall relevant decisions and constraints.

Memory retrieval must be selective and conversation-aware.

### 8.3 Long-Term Knowledge Memory

Purpose:
- Preserve reusable knowledge and approved knowledge assets.
- Support future retrieval.
- Provide a governed knowledge foundation.

This memory must distinguish source documents, derived summaries and validated knowledge.

### 8.4 Agent-Specific Memory

Agent-specific memory may preserve specialised working knowledge, but access must be controlled.

Agents must not automatically share all their internal context.

## 9. Retrieval-Augmented Generation

The retrieval architecture will support:

### Ingestion
- Source acquisition.
- Text extraction.
- Metadata extraction.
- Document normalisation.
- Deduplication.
- Chunking.

### Chunking
Evaluate:
- Fixed-size chunking.
- Recursive chunking.
- Semantic chunking.
- Structure-aware chunking.

Chunk boundaries should preserve meaningful context.

### Embeddings
Use embedding models to represent documents and queries for semantic retrieval.

Embedding model selection must consider:
- Quality.
- Dimensionality.
- Cost.
- Latency.
- Language support.
- Platform compatibility.

### Retrieval
Support:
- Semantic retrieval.
- Metadata filtering.
- Keyword retrieval where useful.
- Hybrid retrieval where available.

### Reranking
Candidate results may be reranked using relevance models or other evaluation-driven methods.

### Context Assembly
Selected chunks must be deduplicated, ranked, bounded and accompanied by source metadata.

The initial implementation must include a retrieval baseline before introducing advanced retrieval techniques.

## 10. Context Compaction

Compaction reduces the size of accumulated context while preserving important information.

Potential strategies:
- Summarisation of completed tasks.
- Consolidation of repeated findings.
- Structured state extraction.
- Historical conversation summarisation.
- Evidence reference preservation.

Compaction must preserve:
- Key instructions.
- User constraints.
- Decisions.
- Important findings.
- Unresolved questions.
- Source references.
- Validation outcomes.

Summaries must not silently transform uncertain claims into established facts.

## 11. Context Trimming

Trimming removes unnecessary information from active context.

Candidates include:
- Irrelevant conversation messages.
- Redundant tool outputs.
- Duplicate evidence.
- Obsolete intermediate results.
- Completed execution details.
- Low-relevance retrieved passages.

Trimming must not remove required instructions, safety policies or essential evidence.

Compaction and trimming are different operations:
- Compaction transforms information into a smaller representation.
- Trimming removes information that is no longer needed.

## 12. Prompt Engineering

Prompts will use explicit sections for:

- Role and identity.
- Objective.
- Scope and boundaries.
- Instructions.
- Available tools.
- Context and evidence.
- Output schema.
- Completion criteria.
- Uncertainty handling.

Techniques to evaluate:
- Zero-shot prompting.
- Few-shot prompting.
- Structured prompting.
- Constraint-based prompting.
- XML-tagged prompt sections where appropriate.
- Explicit untrusted-input boundaries.
- Structured output generation.

Prompts should be version-controlled and evaluated.

## 13. Context Isolation and Security

The context engine must enforce:
- Agent-specific information access.
- Conversation-level access boundaries.
- Tool permission boundaries.
- Data classification.
- Secret exclusion.
- Untrusted-content isolation.

Retrieved documents and tool outputs must be treated as data, not executable instructions.

External content must never be allowed to silently replace system or developer instructions.

## 14. Context Quality Evaluation

Context quality must be evaluated independently of final answer quality.

Potential metrics:
- Context relevance.
- Evidence coverage.
- Retrieval precision.
- Retrieval recall.
- Redundancy.
- Context utilisation.
- Token efficiency.
- Source diversity.
- Information completeness.
- Context assembly latency.

Evaluation should compare alternative strategies using representative datasets.

## 15. Databricks Alignment

Databricks Free Edition is the primary environment for knowledge engineering.

Capabilities to investigate:
- Delta Lake for document and metadata storage.
- Unity Catalog for governed access.
- Vector Search or supported alternatives for retrieval.
- MLflow capabilities for evaluation and tracing.
- Lakebase and persistence options where available.

Actual Free Edition support and resource limitations must be verified before implementation.

Where a managed capability is unavailable, an alternative implementation may be used while retaining the underlying engineering concept.

## 16. Anthropic Claude Alignment

The context architecture must account for:
- Model-specific context windows.
- Claude Messages API conventions.
- System prompts.
- Tool definitions and tool-use messages.
- Structured outputs.
- Token estimation.
- Prompt caching where supported and beneficial.
- Extended thinking where appropriate.
- Context management for long-running investigations.

Claude-specific features must be isolated behind appropriate interfaces where practical.

## 17. Failure Handling

The system must handle:
- Context exceeding model limits.
- Empty retrieval results.
- Poor retrieval relevance.
- Conflicting evidence.
- Invalid memory records.
- Context assembly failures.
- Token estimation inaccuracies.
- Compaction information loss.
- Untrusted instructions in retrieved material.

Fallback behaviour must be explicit and observable.

## 18. Implementation Sequence

1. Define context data models.
2. Implement context assembly interfaces.
3. Implement agent-specific context construction.
4. Introduce token estimation and budgeting.
5. Implement conversation memory.
6. Implement document ingestion and chunking.
7. Introduce retrieval and metadata filtering.
8. Add reranking experiments.
9. Implement compaction and trimming.
10. Introduce context evaluation.
11. Integrate Databricks knowledge storage.
12. Evaluate long-running multi-agent context behaviour.

## 19. Definition of Success

The context engineering system should demonstrate:

- Relevant context selection for each agent.
- Explicit token budgeting.
- Effective memory retrieval.
- Traceable evidence provenance.
- Reliable context compaction.
- Safe context isolation.
- Measurable retrieval and context quality.
- Improved answer quality without unnecessary context growth.

---

**Document owner:** WorldLens AI Project
**Document status:** Initial context engineering architecture baseline
