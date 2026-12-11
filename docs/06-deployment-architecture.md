# 06 — Deployment Architecture

## 1. Purpose

This document defines the development, packaging, deployment, and operational architecture of WorldLens AI.

The deployment strategy prioritises reproducibility, security, maintainability, and a gradual path from local development to a production-ready application.

## 2. Deployment Principles

WorldLens follows these principles:

- Local-first development.
- Reproducible environments using uv and uv.lock.
- Configuration separated from application code.
- No credentials committed to source control.
- Automated quality checks before integration.
- Independent frontend, backend, agent, and data-layer responsibilities.
- Observable execution with structured logs and error handling.
- Deployment portability without unnecessary cloud-provider dependencies.

## 3. Development Environment

Initial development environment:

| Component | Technology |
|---|---|
| Operating system | Windows |
| IDE | Visual Studio Code |
| Language | Python 3.12 |
| Package manager | uv |
| Source control | Git |
| Repository | GitHub |
| LLM | Anthropic Claude API |
| Agent orchestration | LangGraph |
| Backend | FastAPI |
| Frontend | Streamlit |
| Data platform | Databricks Free Edition |

The local environment is the primary development and debugging environment.

## 4. Logical Deployment Architecture

The application consists of the following logical components:

### 4.1 Experience layer

Streamlit provides the user-facing interface.

Responsibilities:

- Accept investigation requests.
- Display agent execution progress.
- Present structured findings.
- Display evidence and source references.
- Show uncertainty and validation outcomes.
- Maintain a user-friendly interaction history.

### 4.2 API layer

FastAPI exposes application endpoints.

Initial endpoint candidates:

| Endpoint | Responsibility |
|---|---|
| GET /health | Application health |
| GET /ready | Dependency readiness |
| POST /investigate | Start an investigation |
| GET /investigate/{id} | Retrieve investigation status or result |
| GET /investigate/{id}/events | Retrieve execution events where supported |

The API layer validates requests, manages execution boundaries, and communicates with the agent runtime.

### 4.3 Agent runtime

LangGraph executes the multi-agent workflow.

Responsibilities:

- Supervisor orchestration.
- Specialist delegation.
- State management.
- Parallel execution where appropriate.
- Retry and failure handling.
- Human approval checkpoints.
- Result synthesis and validation.

### 4.4 Intelligence layer

Anthropic Claude provides the primary language-model capability.

The application will use the Anthropic API through the official Python SDK, with model selection configurable by environment.

### 4.5 Knowledge layer

Databricks Free Edition provides the initial data and knowledge platform.

Potential capabilities include:

- Delta Lake.
- Unity Catalog.
- PySpark.
- Retrieval and vector capabilities where supported.
- MLflow and evaluation capabilities where supported.

Feature availability and operational limits must be verified before selecting a deployment dependency.

## 5. Local Development Topology

Initial local topology:

- Streamlit frontend runs locally.
- FastAPI backend runs locally.
- LangGraph executes inside the backend process initially.
- Claude API is accessed over HTTPS.
- Databricks is accessed through supported authenticated interfaces.
- Environment configuration is loaded from local environment variables.

The initial implementation may run frontend and backend as separate processes. This keeps the architecture modular while avoiding premature distributed-system complexity.

## 6. Environment Strategy

WorldLens will logically separate three environments.

| Environment | Purpose |
|---|---|
| Development | Individual development and experimentation |
| Test | Automated tests and integration validation |
| Production | Controlled user-facing deployment |

Configuration must be environment-specific.

Examples of configuration values:

- ANTHROPIC_API_KEY
- ANTHROPIC_MODEL
- DATABRICKS_HOST
- DATABRICKS_TOKEN or an approved alternative authentication configuration
- LOG_LEVEL
- ENVIRONMENT

These are configuration names only. Actual secret values must never be committed.

The application should validate required configuration at startup and fail safely when mandatory values are missing.

## 7. Dependency and Packaging Strategy

uv is the exclusive Python project and dependency manager.

Required practices:

- Declare dependencies in pyproject.toml.
- Commit uv.lock.
- Use uv sync to reproduce environments.
- Use uv run to execute application commands and tests.
- Use uv add and uv remove to manage dependencies.
- Use uv build when packaging is required.
- Avoid pip-based dependency management.
- Do not introduce requirements.txt.

Production and CI environments must use the committed lockfile for reproducibility.

## 8. Source Control and CI/CD

GitHub is the source-control platform.

Git workflow:

1. Create a feature branch.
2. Implement a small, reviewable change.
3. Run formatting, linting, and tests locally.
4. Commit the change.
5. Open a pull request.
6. Run automated CI checks.
7. Review and merge into the main branch.

### 8.1 GitHub Actions

GitHub Actions will be the initial CI/CD platform.

Initial pipeline responsibilities:

- Check out the repository.
- Install the supported Python version.
- Install uv.
- Synchronise dependencies from uv.lock.
- Run Ruff checks.
- Run pytest.
- Build the Python package where appropriate.

Deployment automation will be introduced only after a deployment target and its authentication model have been verified.

## 9. Databricks Deployment Considerations

Databricks Free Edition is the primary data platform, not an assumed full application-hosting environment.

The following must be verified independently:

- Databricks Apps availability and deployment permissions.
- Supported application frameworks.
- Outbound connectivity to the Anthropic API.
- Supported authentication methods.
- Databricks SQL and data-access capabilities.
- Unity Catalog permissions.
- Storage and compute limitations.
- Availability of required retrieval and evaluation features.

If Databricks Apps is unavailable or unsuitable in Free Edition, the application can remain locally hosted or use another suitable hosting environment while continuing to use Databricks for its knowledge layer.

No architecture decision should assume an unsupported Free Edition feature.

## 10. Application Configuration and Secrets

Local development:

- Use a local .env file.
- Maintain .env.example with placeholder values.
- Ensure .env is excluded from Git.

CI/CD:

- Store credentials in GitHub Actions secrets or an approved secret store.
- Expose only the secrets required by a particular workflow.
- Never print credentials in pipeline logs.

Production:

- Use the hosting platform's approved secret-management mechanism.
- Apply credential rotation and least-privilege access.
- Separate deployment credentials from application runtime credentials.

## 11. Observability and Operations

The application should provide:

- Structured application logs.
- Request correlation IDs.
- Agent execution traces.
- Tool execution status.
- Model latency and token usage.
- Retrieval performance.
- Error and retry information.
- Evaluation metrics.
- Health and readiness checks.

Observability must not expose API keys, private credentials, or unnecessary personal information.

## 12. Reliability and Recovery

The runtime should support:

- Timeouts for external services.
- Bounded retries with backoff.
- Graceful handling of model and tool failures.
- Explicit failure states in agent workflows.
- Recovery from interrupted investigations where supported.
- Limits on execution time and token consumption.
- Clear user-facing explanations when a task cannot be completed.

Long-running investigations should not depend exclusively on a single synchronous HTTP request. Background execution and persistent workflow state can be introduced when required.

## 13. Deployment Security

Before production exposure:

- Enable appropriate authentication and authorisation.
- Configure secure transport.
- Restrict access to privileged endpoints.
- Validate all incoming requests.
- Configure secret management.
- Review dependency vulnerabilities.
- Apply rate limits and execution budgets.
- Review logs and traces for sensitive data.
- Test failure and recovery behaviour.

## 14. Scalability Strategy

The first implementation will prioritise correctness and modularity over premature scaling.

Potential future improvements:

- Background job execution.
- Persistent LangGraph checkpoints.
- Separate agent workers.
- Distributed execution.
- Caching of reusable retrieval results.
- Controlled parallelism.
- Queue-based execution.
- Independent scaling of frontend and backend.

These capabilities will be introduced only when supported by measured requirements.

## 15. Certification Alignment

This deployment architecture supports practical learning in:

- Microsoft Multi-Agent AI Solutions Expert: deployment, monitoring, evaluation, and operational governance.
- Google Cloud Agentic Architect: deployment architecture, operations, reliability, and security.
- Databricks Certified Context Engineer Associate: operational context and data-platform integration.
- Databricks Certified Generative AI Engineer Associate: application packaging, evaluation, and monitoring.
- Anthropic Claude Certified Developer Foundations: API integration, reliability, cost, and operational practices.
- Anthropic Claude Certified Architect Foundations: architecture decisions, deployment boundaries, and system reliability.

This alignment does not replace official certification training or examination requirements.

## 16. Implementation Sequence

1. Establish a reproducible local development environment.
2. Implement the FastAPI backend.
3. Implement the LangGraph agent runtime.
4. Connect Claude through secure configuration.
5. Connect the Databricks knowledge layer.
6. Implement the Streamlit experience.
7. Add automated tests and GitHub Actions.
8. Validate hosting and deployment options.
9. Introduce production security and observability.
10. Document release, rollback, and recovery procedures.

---

**Status:** Deployment architecture defined; deployment implementation will follow after core application capabilities are established.
