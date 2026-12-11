# WorldLens AI — Data Architecture

**Version:** 1.0
**Status:** Initial architecture baseline
**Related documents:** 00-project-charter.md, 01-solution-architecture.md, 03-context-engineering-architecture.md

---

## 1. Purpose

This document defines how WorldLens AI acquires, processes, stores, governs, retrieves and serves knowledge.

The objective is to establish a reliable knowledge foundation for multi-agent research, retrieval-augmented generation and context engineering.

Databricks Free Edition is the primary data platform.

## 2. Data Architecture Principles

1. Preserve source provenance throughout the knowledge lifecycle.
2. Separate raw source data from processed and derived knowledge.
3. Store structured data in appropriate governed structures.
4. Apply metadata consistently.
5. Avoid unnecessary duplication.
6. Make ingestion and transformation repeatable.
7. Apply data quality checks.
8. Enforce access and governance boundaries.
9. Support incremental updates.
10. Treat retrieved content as untrusted input.

## 3. Knowledge Domains

The initial knowledge domains are:

- Geography.
- History.
- Culture and heritage.
- Society and demographics.
- Global relationships.
- Places and locations.
- Historical events.
- People and organisations.

Knowledge assets should support relationships across these domains.

## 4. Source Data Architecture

Potential source categories:

### 4.1 Structured Sources
- CSV datasets.
- JSON datasets.
- Public statistical datasets.
- Geographic datasets.
- Historical event datasets.
- Public demographic datasets.

### 4.2 Semi-Structured Sources
- REST API responses.
- JSON documents.
- XML documents.
- Metadata feeds.

### 4.3 Unstructured Sources
- Web pages.
- Research reports.
- Articles.
- PDFs.
- Text documents.
- Public reference materials.

Source selection must consider reliability, licensing, accessibility and relevance.

## 5. Ingestion Architecture

The ingestion layer will support:

- Python ingestion modules.
- REST API integrations.
- MCP-connected source tools.
- File-based ingestion.
- Batch ingestion.
- Incremental ingestion where supported.

Each ingestion operation should record:

- ingestion_id
- source_id
- source_type
- source_location
- retrieved_at
- ingestion_status
- content_hash
- processing_version
- error_details where applicable

Ingestion must be idempotent where practical.

## 6. Processing Architecture

Processing stages:

1. Content acquisition.
2. Format detection.
3. Text and metadata extraction.
4. Normalisation.
5. Language identification where relevant.
6. Duplicate detection.
7. Data quality validation.
8. Document classification.
9. Chunking.
10. Embedding generation where applicable.
11. Storage.

Raw source material must remain distinguishable from transformed and derived records.

## 7. Knowledge Storage Architecture

Databricks Free Edition will be used for structured knowledge storage and relevant retrieval workloads.

### 7.1 Delta Lake

Potential responsibilities:
- Store ingestion metadata.
- Maintain document records.
- Store processed knowledge.
- Maintain source references.
- Store chunk metadata.
- Store structured entities and relationships.
- Support analytical queries.

### 7.2 Unity Catalog

Potential responsibilities:
- Organise catalogs, schemas and tables.
- Govern data access.
- Manage permissions.
- Support lineage and discovery where available.

### 7.3 Retrieval Storage

Investigate supported retrieval capabilities, including Databricks Vector Search where available.

If managed vector search is unavailable or unsuitable in Free Edition, implement a compatible alternative for learning and development without changing the retrieval interface.

### 7.4 Application State

Application execution state, conversation state and long-term knowledge must remain logically distinct.

The persistence mechanism will be selected according to workload and verified platform support.

## 8. Proposed Logical Data Model

### 8.1 Source Registry

Purpose: Maintain source metadata.

Proposed fields:
- source_id
- source_name
- source_type
- source_url
- publisher
- licence
- reliability_category
- last_checked_at
- active_status

### 8.2 Document Registry

Purpose: Maintain document-level metadata.

Proposed fields:
- document_id
- source_id
- title
- description
- document_type
- language
- publication_date
- ingestion_timestamp
- content_hash
- processing_status

### 8.3 Document Chunks

Purpose: Store retrievable document segments.

Proposed fields:
- chunk_id
- document_id
- chunk_index
- chunk_text
- token_count
- section_title
- entity_references
- embedding_reference
- metadata

### 8.4 Knowledge Entities

Purpose: Represent meaningful world entities.

Potential entity types:
- Country
- Region
- City
- Place
- Person
- Organisation
- HistoricalEvent
- CulturalTradition
- GeographicFeature

Proposed fields:
- entity_id
- entity_type
- canonical_name
- alternative_names
- description
- geographic_reference
- metadata

### 8.5 Knowledge Relationships

Purpose: Represent relationships between entities.

Potential relationships:
- LOCATED_IN
- BORDERED_BY
- INFLUENCED_BY
- PARTICIPATED_IN
- ASSOCIATED_WITH
- HISTORICALLY_CONNECTED_TO
- CULTURAL_INFLUENCE_ON

Proposed fields:
- relationship_id
- source_entity_id
- relationship_type
- target_entity_id
- supporting_document_ids
- valid_from
- valid_to
- confidence_assessment

Relationships must have supporting evidence where factual claims are made.

### 8.6 Evidence Records

Purpose: Preserve claim-level provenance.

Proposed fields:
- evidence_id
- claim_id
- document_id
- chunk_id
- source_url
- supporting_excerpt
- retrieval_timestamp
- validation_status

### 8.7 Ingestion Audit

Purpose: Track ingestion and processing operations.

Proposed fields:
- ingestion_id
- source_id
- started_at
- completed_at
- records_processed
- records_failed
- execution_status
- error_summary

## 9. Data Organisation

The initial logical organisation will use a medallion-inspired approach.

### Bronze Layer
Raw ingested records and source metadata.

### Silver Layer
Cleaned, normalised and deduplicated records.

### Gold Layer
Curated entities, relationships, validated knowledge and application-ready datasets.

The medallion pattern is a logical data organisation strategy. It does not require every dataset to have identical physical structures.

## 10. Chunking Strategy

Evaluate multiple approaches:

- Fixed-size chunking.
- Recursive chunking.
- Semantic chunking.
- Structure-aware chunking.

Chunking must preserve:
- Document identity.
- Section context.
- Relevant metadata.
- Source references.
- Logical boundaries.

Chunk sizes and overlap must be tested empirically.

## 11. Embedding Strategy

Embedding models will be selected based on:

- Retrieval relevance.
- Language coverage.
- Embedding dimensionality.
- Inference cost.
- Latency.
- Compatibility with the selected retrieval backend.

Embedding generation must be reproducible and versioned.

Changing an embedding model may require re-embedding existing documents.

## 12. Retrieval Architecture

The retrieval system should support:

### Semantic Retrieval
Find content based on conceptual similarity.

### Metadata Filtering
Restrict retrieval by:
- Domain.
- Geography.
- Date range.
- Source type.
- Document type.
- Language.
- Access permissions.

### Keyword Retrieval
Support exact names, identifiers and specific historical terminology.

### Hybrid Retrieval
Combine lexical and semantic approaches where supported.

### Reranking
Reorder candidate documents according to task-specific relevance.

### Evidence Selection
Select the most useful passages while controlling redundancy and token consumption.

## 13. Knowledge Graph Considerations

WorldLens must reason about relationships, not only isolated documents.

A logical entity-relationship model will be used to represent:
- Geographic containment.
- Historical connections.
- Cultural influence.
- People and events.
- Organisations and regions.

Initial implementation may use Delta tables and relational joins.

A dedicated graph database is not mandatory for the initial release.

## 14. Data Quality

Data quality checks should include:

- Schema validation.
- Required-field validation.
- Duplicate detection.
- Source availability.
- Date consistency.
- Entity resolution.
- Referential integrity.
- Metadata completeness.
- Content extraction quality.

Failed records must be recorded and made available for investigation.

## 15. Governance and Security

The knowledge platform must support:

- Least-privilege access.
- Catalog and schema permissions.
- Data classification.
- Sensitive-data handling.
- Source licensing awareness.
- Data lineage where supported.
- Retention policies.
- Auditability.

Only appropriately authorised information may be retrieved for a given request.

## 16. Knowledge Freshness

Knowledge must be evaluated for freshness.

Potential mechanisms:
- Scheduled ingestion.
- Incremental refresh.
- Source change detection.
- Content hash comparison.
- Retrieval-time freshness indicators.

Freshness requirements depend on the information domain.

For example, historical facts and current demographic statistics require different refresh strategies.

## 17. Databricks Free Edition Constraints

The architecture must be validated against actual Free Edition capabilities.

Before implementation, verify:
- Unity Catalog support.
- Delta Lake functionality.
- Available compute.
- Vector Search availability.
- MLflow capabilities.
- Storage limitations.
- Network and external API access.
- Application deployment capabilities.

Managed services must not be treated as available merely because they exist in commercial Databricks editions.

## 18. Evaluation

The data and retrieval system will be evaluated using:

- Ingestion completeness.
- Extraction accuracy.
- Chunk quality.
- Retrieval precision.
- Retrieval recall.
- Ranking quality.
- Evidence coverage.
- Source freshness.
- Duplicate rate.
- Retrieval latency.

A representative retrieval evaluation dataset will be maintained.

## 19. Implementation Sequence

1. Define source and document schemas.
2. Build ingestion interfaces.
3. Implement document processing.
4. Establish Bronze, Silver and Gold data organisation.
5. Implement chunking.
6. Evaluate embedding models.
7. Implement retrieval baseline.
8. Add metadata filtering.
9. Evaluate hybrid retrieval and reranking.
10. Build entity and relationship datasets.
11. Integrate knowledge retrieval with agents.
12. Introduce governance and evaluation.
13. Verify and adopt supported Databricks capabilities.

## 20. Definition of Success

The data architecture should demonstrate:

- Repeatable source ingestion.
- Traceable document provenance.
- Governed knowledge storage.
- Reliable document processing.
- Relevant retrieval.
- Evidence-backed agent responses.
- Measurable retrieval quality.
- Maintainable knowledge relationships.

---

**Document owner:** WorldLens AI Project
**Document status:** Initial data architecture baseline
