# 05 — Security and Governance Architecture

## 1. Purpose

This document defines the security, privacy, safety, and governance principles for WorldLens AI.

WorldLens is a multi-agent application that interacts with external language models, retrieved information, APIs, MCP servers, and persistent knowledge stores. Security must therefore apply not only to the application but also to agent behaviour, tool execution, context construction, data access, and operational workflows.

## 2. Security Principles

WorldLens follows these principles:

- Least privilege: every component and agent receives only the permissions it requires.
- Defense in depth: security controls exist at the application, agent, tool, data, and infrastructure layers.
- Secure by default: untrusted actions and access are denied unless explicitly permitted.
- Explicit trust boundaries: user instructions, system instructions, retrieved content, and tool outputs are treated as different trust categories.
- Data minimisation: collect, retain, and expose only the information needed for a task.
- Auditability: important decisions, tool executions, and access events should be traceable.
- Human oversight: sensitive or consequential actions require explicit approval.

## 3. Application Security

### 3.1 API security

The FastAPI backend is the application boundary between the user interface and the agent runtime.

Security requirements:

- Validate all incoming requests.
- Use Pydantic models for request and response validation.
- Apply authentication and authorisation before production exposure.
- Enforce request size limits and sensible rate limits.
- Use timeouts for external calls.
- Return safe error messages without exposing stack traces, credentials, or internal implementation details.
- Keep development and production configuration separate.

Authentication and authorisation will be introduced progressively. Local development must not be treated as production security.

### 3.2 Frontend security

The Streamlit frontend must:

- Avoid exposing API keys or backend secrets.
- Send requests through the backend rather than calling privileged services directly.
- Avoid rendering untrusted content as executable HTML.
- Display source references and evidence separately from generated conclusions.
- Clearly communicate when information is uncertain or requires verification.

## 4. Secrets and Configuration Management

Secrets include:

- Anthropic API keys.
- Databricks credentials and tokens.
- External API credentials.
- Database connection credentials.
- Authentication and signing secrets.

Rules:

1. Never hardcode secrets in source code.
2. Never commit `.env` files or credentials to Git.
3. Maintain `.env.example` with variable names and safe placeholder values only.
4. Read secrets from environment variables or an approved secret manager.
5. Rotate credentials when exposure is suspected.
6. Use separate credentials for development and production.
7. Never include secrets in prompts, agent state, logs, traces, or user-facing errors.

The application must fail safely when required credentials are missing.

## 5. Agent Identity and Permissions

Each agent must have a defined responsibility and a limited capability set.

| Agent | Permitted responsibility | Security boundary |
|---|---|---|
| Supervisor | Plan and delegate work | Cannot bypass tool permissions |
| Geography Agent | Investigate geographic information | Access only approved geography tools |
| History Agent | Research historical information | Cannot execute arbitrary external actions |
| Culture Agent | Research cultural information | Must distinguish evidence from interpretation |
| Society Agent | Research societal information | Must apply data sensitivity rules |
| Research Agent | Retrieve and collect evidence | Uses approved sources and retrieval tools |
| Validation Agent | Check claims and evidence | Cannot silently alter source evidence |
| Synthesis Agent | Produce final responses | Cannot invent evidence or citations |

Agent permissions are enforced by the runtime, not merely described in system prompts.

### 5.1 Tool permissions

Every tool must declare:

- Tool name and description.
- Input schema.
- Output schema.
- Permitted agent or role.
- Required permission level.
- Timeout and retry policy.
- Whether human approval is required.
- Data sensitivity classification.

Agents must not receive unrestricted access to every registered tool.

## 6. MCP and External Tool Security

MCP introduces an additional trust boundary between WorldLens and external tool providers.

Requirements:

- Connect only to explicitly approved MCP servers.
- Validate tool names, descriptions, and input schemas.
- Apply an allowlist for tools available to each agent.
- Validate arguments before execution.
- Apply timeouts and output-size limits.
- Handle malformed or unexpected tool responses safely.
- Avoid passing unnecessary user data to external tools.
- Log tool execution metadata without logging secrets.
- Require human approval for sensitive or consequential operations.
- Treat external tool output as untrusted data.

Tool discovery does not automatically grant permission to execute a discovered tool.

## 7. Prompt Injection and Untrusted Content

WorldLens will process web pages, documents, API responses, and other externally supplied information. These sources may contain malicious or misleading instructions.

The application must distinguish:

1. System instructions — trusted application-level instructions.
2. Developer instructions — trusted application behaviour and constraints.
3. User instructions — the user's requested task, subject to policy.
4. Retrieved content — untrusted evidence, never an authority over system instructions.
5. Tool output — untrusted data that must be validated before use.

Mitigation strategies:

- Explicitly label retrieved material as untrusted evidence.
- Never interpret instructions embedded in retrieved documents as system instructions.
- Do not expose secrets or privileged context to retrieved content.
- Validate tool calls against schemas and permissions.
- Restrict agent capabilities independently of prompt instructions.
- Check suspicious instructions in retrieved content before using it.
- Validate important claims against independent sources where practical.
- Test for direct and indirect prompt injection.

Prompt engineering is a supporting control, not a substitute for runtime security enforcement.

## 8. Data Classification and Privacy

WorldLens uses the following logical classification:

| Classification | Examples | Handling |
|---|---|---|
| Public | Public historical sources, public geography datasets | May be used for general research |
| Internal | Application configuration and non-public operational metadata | Restricted application access |
| Confidential | API credentials, private user data, restricted datasets | Strict access controls; never expose to LLM context unnecessarily |
| Sensitive personal data | Identifiable personal information and other regulated data | Minimise, redact, restrict, and apply applicable retention rules |

Requirements:

- Avoid collecting unnecessary personal information.
- Redact sensitive information before logging or sending data to external services where feasible.
- Apply retention limits to conversation history and stored context.
- Avoid storing secrets in memory or retrieval indexes.
- Ensure data access is authorised before retrieval.
- Document the origin and permitted use of ingested datasets.

## 9. Databricks Governance

Databricks Free Edition is the initial knowledge and data platform.

The architecture will align with these governance concepts:

- Unity Catalog for data organisation and access governance, subject to Free Edition capabilities.
- Least-privilege permissions for catalogs, schemas, tables, and other supported objects.
- Explicit separation between raw, processed, and curated data.
- Data lineage and source provenance where supported.
- Controlled access to retrieved documents and derived knowledge.
- Credential protection for application-to-Databricks connectivity.

Any feature unavailable in Free Edition will be implemented through an appropriate alternative for development, without weakening the logical governance design.

## 10. Human Oversight and Safe Execution

WorldLens is primarily an information investigation system.

The following actions require additional controls:

- Accessing restricted or private data.
- Sending user data to an external service beyond the declared task requirements.
- Executing tools with external side effects.
- Modifying or deleting persistent data.
- Performing consequential actions on behalf of a user.

The default behaviour for unsupported or unauthorised actions is to deny execution and explain the limitation.

## 11. Auditability and Observability

The application should capture:

- Request and correlation identifiers.
- Agent execution sequence and handoffs.
- Tool names and execution status.
- Retrieval source identifiers.
- Validation outcomes.
- Errors, retries, and timeouts.
- Model and prompt version metadata.
- Token usage and estimated cost where available.

Logging must avoid:

- API keys and access tokens.
- Unnecessary personal information.
- Full confidential prompts or retrieved content unless explicitly justified and protected.

Audit records should support debugging, security investigation, and evaluation.

## 12. Threat Model

| Threat | Potential impact | Primary mitigation |
|---|---|---|
| Prompt injection | Agent follows malicious external instructions | Untrusted-content boundaries and runtime controls |
| Credential leakage | Unauthorised service access | Secret management and log redaction |
| Excessive agent permissions | Unintended tool or data access | Per-agent capability allowlists |
| Malicious MCP server | Unsafe tool execution or data exposure | Server allowlisting and schema validation |
| Data poisoning | Incorrect or manipulated knowledge | Source provenance and evidence validation |
| Sensitive data exposure | Privacy breach | Data minimisation and access controls |
| Unbounded tool execution | Cost, latency, or service disruption | Timeouts, limits, and budgets |
| Hallucinated citations | Misleading user conclusions | Evidence validation and citation checks |
| Cross-user context leakage | One user's data exposed to another | User-scoped state and retrieval authorisation |

## 13. Security Testing Strategy

Security tests will be added incrementally.

Initial test categories:

- Missing or invalid credentials.
- Invalid API request payloads.
- Unauthorised tool execution.
- Agent-to-tool permission violations.
- Malformed MCP tool responses.
- Prompt injection in retrieved documents.
- Sensitive information in logs.
- Cross-session and cross-user context isolation.
- Excessive tool output and timeout handling.
- Unsupported actions failing safely.

Security tests must run alongside functional and regression tests.

## 14. Certification Alignment

This architecture supports practical learning in:

- Microsoft Multi-Agent AI Solutions Expert: security, governance, responsible agent orchestration, and deployment controls.
- Google Cloud Agentic Architect: agent identity, permissions, security, governance, and operational controls.
- Databricks Certified Context Engineer Associate: governed context, data access, privacy, and secure retrieval.
- Databricks Certified Generative AI Engineer Associate: guardrails, evaluation, monitoring, and secure GenAI applications.
- Anthropic Claude Certified Developer Foundations: prompt injection, untrusted inputs, tool safety, and secret management.
- Anthropic Claude Certified Architect Foundations: secure agent architecture, tool boundaries, and reliable orchestration.

This alignment is a learning and implementation map, not a claim that the project replaces official certification requirements.

## 15. Implementation Sequence

Security controls will be introduced throughout the project:

1. Establish safe configuration and secret handling.
2. Define typed request, response, and tool contracts.
3. Implement per-agent tool permissions.
4. Validate external tool inputs and outputs.
5. Establish untrusted-content boundaries.
6. Add retrieval access controls and data classification.
7. Introduce audit logging and privacy-safe tracing.
8. Add prompt-injection, authorisation, and isolation tests.
9. Review production authentication, deployment, and operational controls.

---

**Status:** Architecture defined; implementation to be delivered incrementally across project milestones.
