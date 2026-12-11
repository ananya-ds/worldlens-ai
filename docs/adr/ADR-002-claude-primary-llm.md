# ADR-002: Anthropic Claude as the Primary LLM

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens requires a capable language model for research, reasoning, multi-agent coordination, structured outputs, tool use, synthesis, and context-intensive investigations.

The project also aims to develop practical skills aligned with Anthropic Claude Developer Foundations and Claude Architect Foundations.

## Decision

Use Anthropic Claude as the primary language model provider.

Integration approach:

- Official Anthropic Python SDK.
- Claude Messages API as the initial API interface.
- Environment-based model configuration.
- Pydantic validation for structured application contracts.
- Explicit tool-use lifecycle management.
- Streaming support where useful.
- Bounded retries and timeout handling.
- Centralised model invocation through a WorldLens LLM abstraction.

The model identifier must be configurable. It must not be duplicated across agent implementations.

## Provider abstraction

The application will separate:

1. Agent orchestration.
2. Model-provider integration.
3. Model configuration.
4. Tool execution.
5. Structured output validation.

LangGraph agents will depend on application-level interfaces rather than directly embedding provider-specific API calls throughout the codebase.

Anthropic-specific capabilities will be exposed through controlled provider adapters.

## Alternatives considered

### OpenAI models

Not selected as the primary provider because Claude API access is the project's established starting point.

The architecture should nevertheless permit an alternative provider in the future.

### Google Gemini

Not selected as the primary provider because Google Cloud infrastructure and model services are not mandatory for the core project.

Gemini may be considered in optional comparative experiments.

### Local open-source models

Not selected for the initial implementation because the project prioritises Claude API capabilities and practical agent engineering.

Local models may be introduced later for cost, privacy, or offline experimentation.

## Consequences

Positive:

- Direct practical experience with Claude APIs and SDKs.
- Strong alignment with the two Anthropic certification learning paths.
- Consistent primary model for agent workflows.
- Opportunity to explore tool use, structured outputs, streaming, and context management.

Trade-offs:

- External API dependency and network availability.
- Token consumption and API costs.
- Model behaviour and capabilities may change across model versions.
- Provider-specific features require adapter boundaries.

## Reliability and cost controls

The implementation must support:

- Configurable model selection.
- Explicit request timeouts.
- Bounded retry policies.
- Token and cost tracking where available.
- Safe handling of rate limits and API errors.
- Prompt and model version tracking.
- Evaluation before changing production model configurations.

Fallback behaviour must be explicit. The application must not silently switch providers or models in a way that changes output quality or security assumptions.

## Security requirements

- Read API credentials from environment variables or an approved secret manager.
- Never hardcode API keys.
- Never expose credentials to agents or user-facing responses.
- Avoid sending unnecessary confidential information to the model.
- Treat model responses as untrusted until validated.
- Validate tool calls and structured outputs before execution or use.

## Validation

The decision is validated when:

- Claude API connectivity works.
- Model configuration is externalised.
- Structured responses can be validated.
- Tool-use requests can be processed safely.
- Errors, timeouts, and rate limits are handled.
- Model invocation is isolated behind a reusable application interface.

## Revisit conditions

Reconsider the primary model if there is a material improvement in capability, reliability, cost, privacy, or operational requirements.

Any change must preserve the provider abstraction and pass the application's evaluation suite.
