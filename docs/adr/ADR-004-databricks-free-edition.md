# ADR-004: Databricks Free Edition as the Primary Knowledge Platform

- Status: Accepted
- Date: 2026-12-12
- Decision owners: WorldLens AI project

## Context

WorldLens requires a knowledge platform for ingesting, processing, organising, retrieving, and governing information about geography, history, culture, society, and related topics.

The project also aims to develop practical skills aligned with Databricks Certified Context Engineer Associate and Databricks Certified Generative AI Engineer Associate.

The available development platform is Databricks Free Edition.

## Decision

Use Databricks Free Edition as the primary data and knowledge platform.

The architecture will explore and use supported capabilities such as:

- Delta Lake.
- Apache Spark and PySpark.
- Unity Catalog.
- Structured and semi-structured data processing.
- Data lineage and governance concepts.
- Retrieval and vector capabilities where available.
- MLflow and evaluation capabilities where available.

The application must verify the availability and limits of individual features before making them runtime dependencies.

## Architectural boundary

Databricks is responsible primarily for:

- Knowledge ingestion.
- Data transformation.
- Structured knowledge storage.
- Document and metadata management.
- Retrieval-oriented data preparation.
- Governance and access control.
- Data quality and lineage where supported.
- Evaluation datasets and experiment tracking where supported.

The application runtime remains logically independent:

- FastAPI handles application APIs.
- LangGraph handles agent orchestration.
- Claude provides primary model intelligence.
- Streamlit provides the user experience.
- MCP and REST interfaces connect external capabilities.

## Logical data layers

The knowledge architecture will follow a Bronze, Silver, and Gold approach.

### Bronze

Raw source records and ingested content.

### Silver

Cleaned, normalised, validated, and enriched data.

### Gold

Curated knowledge assets, entity relationships, evidence records, and retrieval-ready content.

The exact physical implementation will be adapted to supported Databricks Free Edition capabilities.

## Initial knowledge entities

The logical data model will include:

- Sources.
- Documents.
- Document chunks.
- Entities.
- Relationships.
- Evidence.
- Topics.
- Investigations.
- Retrieval metadata.
- Evaluation records.

These entities may be implemented through Delta tables and other appropriate storage structures.

## Retrieval architecture

The initial retrieval strategy will support:

- Metadata filtering.
- Keyword-based retrieval.
- Semantic retrieval where supported.
- Source-aware retrieval.
- Relevance evaluation.
- Evidence provenance.
- Context assembly for agents.

Vector Search or AI Search must not be assumed available until verified in the current Free Edition environment.

If a required capability is unavailable, the application will use an alternative implementation while preserving the same logical retrieval interface.

## Governance

The knowledge platform must support:

- Source provenance.
- Data classification.
- Access control.
- Controlled ingestion.
- Schema validation.
- Data quality checks.
- Retention and deletion considerations.
- Separation of raw and curated knowledge.

Unity Catalog will be used where supported by the available edition.

## Alternatives considered

### Azure Databricks

Not selected as the required development platform because the project is explicitly based on Databricks Free Edition.

### Google BigQuery and Vertex AI

Not selected because Google Cloud infrastructure is not required for the core application.

### Local-only storage

Not selected as the primary knowledge platform because the project needs practical experience with Databricks data engineering and governance concepts.

Local storage may still be useful for tests, lightweight caching, and development alternatives.

### External vector database

Not selected as a mandatory dependency. It may be evaluated later if Databricks Free Edition limitations prevent a required retrieval capability.

## Consequences

Positive:

- Direct Databricks engineering experience.
- Practical application of Delta Lake and governance concepts.
- Alignment with the two Databricks certification learning paths.
- Separation of knowledge engineering and agent orchestration.
- Reusable data and retrieval interfaces.

Trade-offs:

- Free Edition may have compute, networking, feature, or deployment limitations.
- Some enterprise features may not be available.
- External application connectivity and authentication must be verified.
- Platform-specific limitations may require alternative implementations.

## Security requirements

- Use supported authenticated connection methods.
- Never hardcode tokens.
- Apply least-privilege access.
- Keep credentials outside prompts and agent state.
- Validate data before ingestion.
- Respect source licensing and access restrictions.
- Avoid storing unnecessary personal information.
- Preserve source provenance in retrieved evidence.

## Validation

The decision is validated when:

- WorldLens can connect to the available Databricks environment.
- A sample ingestion workflow is implemented.
- Structured knowledge can be stored and retrieved.
- Source metadata is preserved.
- Access controls are documented and tested where supported.
- Retrieval results can be evaluated.
- Unsupported Free Edition features have documented alternatives.

## Revisit conditions

Reconsider the platform selection only if Free Edition limitations materially prevent the project's core requirements or if a different platform offers a compelling operational or architectural advantage.
