# WorldLens AI — Project Charter

**Version:** 1.0  
**Status:** Initial baseline  
**Project:** WorldLens AI  
**Architecture approach:** Agentic, modular, evidence-driven

---

## 1. Executive Summary

WorldLens AI is an Agentic AI-powered Global Knowledge Intelligence Platform.

It investigates, analyses and connects information about geography, history, culture, societies, places, events and global relationships.

Unlike a conventional chatbot, WorldLens decomposes complex questions into research tasks, delegates them to specialised agents, gathers evidence from tools and knowledge sources, validates findings and synthesises a coherent response.

The platform is designed around multi-agent orchestration, context engineering, retrieval-augmented generation, interoperable tools and evidence-based reasoning.

## 2. Problem Statement

Information about the world is distributed across disconnected sources and disciplines.

A question about a city, for example, may require geographical knowledge, historical context, cultural understanding, demographic information and relationships with other regions.

Traditional search engines return disconnected results. Conventional chatbots may produce a single response without explicit research delegation, evidence validation or structured context management.

WorldLens aims to address this problem through a coordinated AI research system.

## 3. Product Vision

Build an intelligent research platform capable of investigating complex global questions through specialised agents, interoperable tools and governed knowledge.

The platform should:

- Understand complex, multi-dimensional questions.
- Decompose questions into independently researchable tasks.
- Delegate work to specialised agents.
- Retrieve and evaluate relevant information.
- Connect facts across multiple domains.
- Validate claims and identify conflicting evidence.
- Preserve relevant context across interactions.
- Present transparent, evidence-backed conclusions.

## 4. Initial Research Domains

### 4.1 Geography and Spatial Intelligence
- Countries, regions, cities and settlements.
- Physical geography and climate.
- Geographic proximity and spatial relationships.
- Borders, territories and regional connections.

### 4.2 History and Historical Intelligence
- Historical events and timelines.
- Civilisations and historical periods.
- Historical relationships between regions.
- Causes, consequences and continuity.

### 4.3 Culture and Heritage
- Traditions, customs and festivals.
- Architecture, art and heritage.
- Languages and cultural influences.
- Cultural similarities and differences.

### 4.4 Society and Demographics
- Population and demographic patterns.
- Urbanisation and migration.
- Social and economic developments.
- Regional identity and communities.

### 4.5 Global Relationship Intelligence
- Connections between countries and regions.
- Historical and cultural influence.
- Geographic and economic relationships.
- Relationships between people, events and places.

## 5. Core Product Capabilities

1. Natural-language research interface.
2. Multi-agent task decomposition and delegation.
3. Specialised domain research.
4. Tool calling and external information retrieval.
5. MCP-based tool interoperability.
6. REST API integrations.
7. Evidence collection and source attribution.
8. Claim validation and conflict detection.
9. Context selection, prioritisation and compaction.
10. Short-term and long-term memory.
11. Retrieval-augmented generation.
12. Structured outputs with schema validation.
13. Evaluation, tracing and observability.
14. Human review for selected high-impact operations.

## 6. Proposed Agent Capabilities

The following are initial architectural candidates. Their responsibilities and boundaries will be formalised in the Agent Architecture document.

| Agent | Responsibility |
|---|---|
| Supervisor Agent | Understand requests, plan work and coordinate execution |
| Geography Agent | Investigate geographic and spatial questions |
| History Agent | Research historical events and relationships |
| Culture Agent | Investigate traditions, heritage and cultural connections |
| Society Agent | Research demographic and societal context |
| Research Agent | Discover information and collect supporting evidence |
| Validation Agent | Check claims, source quality and contradictions |
| Synthesis Agent | Produce the final integrated response |

Agents should have explicit responsibilities, typed input/output contracts and controlled access to tools.

## 7. High-Level Technical Architecture

### Experience Layer
- Streamlit user interface.
- FastAPI application backend.

### Intelligence Layer
- Anthropic Claude API.
- LangGraph orchestration.
- LangChain integrations.
- Specialised agents and supervisor patterns.
- Pydantic structured contracts.

### Context Engineering Layer
- Context construction and selection.
- Conversation state.
- Short-term and long-term memory.
- Retrieval and ranking.
- Context-window budgeting.
- Context compaction and trimming.

### Integration Layer
- MCP clients and servers.
- REST APIs.
- Tool discovery and execution.
- A2A interoperability where appropriate.

### Knowledge Layer
- Databricks Free Edition.
- Delta Lake.
- Unity Catalog.
- Retrieval and vector search capabilities where available.
- PySpark for relevant data engineering workloads.

### Trust and Operations Layer
- Evaluation datasets.
- Agent and tool tracing.
- Response quality evaluation.
- Guardrails and input validation.
- Security and governance.
- Cost and latency monitoring.

## 8. Technology Decisions

| Area | Selected Technology |
|---|---|
| Language | Python 3.12 |
| Package management | uv |
| Primary LLM | Anthropic Claude |
| LLM SDK | Anthropic Python SDK |
| Agent orchestration | LangGraph |
| Framework integrations | LangChain |
| Data validation | Pydantic v2 |
| Backend | FastAPI |
| Frontend | Streamlit |
| Knowledge platform | Databricks Free Edition |
| Data processing | PySpark |
| Agent interoperability | MCP and A2A |
| Version control | Git and GitHub |

Technology choices are subject to Architecture Decision Records and capability verification.

## 9. Platform Constraints

- Databricks Free Edition is the primary Databricks environment.
- Azure and Google Cloud infrastructure are not mandatory dependencies.
- Microsoft and Google certification concepts will be implemented using platform-independent equivalents where appropriate.
- Vendor-specific capabilities will be covered through separate optional comparisons or labs.
- Claude API access is required for the primary intelligence engine.
- All credentials must be managed outside source code.
- Python dependencies must be managed through uv.

## 10. Non-Goals

The initial product is not intended to be:

- A conventional travel booking application.
- A generic conversational chatbot.
- A traditional BI dashboard.
- A simple web search wrapper.
- A collection of independent agents without coordinated orchestration.
- A system that presents unsupported AI-generated claims as verified facts.

## 11. Quality Attributes

### Reliability
- Explicit error handling and retry policies.
- Typed agent contracts.
- Controlled execution and recovery.

### Accuracy and Trust
- Evidence-backed responses.
- Source attribution.
- Claim validation.
- Explicit uncertainty handling.

### Security
- Secure secret management.
- Input validation.
- Tool permission boundaries.
- Protection against prompt injection.
- Untrusted-data isolation.

### Maintainability
- Modular architecture.
- Separation of concerns.
- Automated testing.
- Version-controlled configuration.
- Documented architectural decisions.

### Observability
- Agent execution traces.
- Tool-call visibility.
- Evaluation results.
- Latency and token usage tracking.

### Efficiency
- Context-window budgeting.
- Retrieval optimisation.
- Model and tool selection.
- Cost-aware orchestration.

## 12. Development Principles

1. Design before implementation.
2. Prefer explicit contracts over unstructured agent communication.
3. Use specialised agents only when they provide meaningful separation of responsibility.
4. Keep orchestration, tools, memory and domain logic modular.
5. Treat retrieved content and external tool results as untrusted data.
6. Evaluate agent behaviour empirically.
7. Keep human oversight for operations requiring approval.
8. Document significant architectural decisions.
9. Build incrementally with automated tests.
10. Verify platform capabilities before depending on them.

## 13. Certification Alignment

WorldLens will serve as a practical engineering and learning project aligned with six certification programmes:

1. Microsoft Multi-Agent AI Solutions Expert.
2. Google Cloud Agentic Architect.
3. Databricks Certified Context Engineer Associate.
4. Databricks Certified Generative AI Engineer Associate.
5. Anthropic Claude Certified Developer Foundations.
6. Anthropic Claude Certified Architect Foundations.

The detailed objective-to-implementation mapping will be maintained separately in `docs/certifications/`.

Project implementation is supplementary preparation; it does not replace official training, labs or certification assessments.

## 14. Milestone Roadmap

| Milestone | Focus |
|---|---|
| M1 | Project foundation, architecture and engineering standards |
| M2 | Claude intelligence engine and structured outputs |
| M3 | LangGraph multi-agent orchestration |
| M4 | Context engineering, memory and RAG |
| M5 | MCP, A2A and external integrations |
| M6 | Databricks knowledge platform and governance |
| M7 | Evaluation, security and observability |
| M8 | Microsoft and Google ecosystem concept comparisons |
| M9 | Streamlit and FastAPI application |
| M10 | Production readiness, CI/CD and deployment |

Milestones may be refined as implementation and platform constraints are discovered.

## 15. Definition of Success

WorldLens should demonstrate:

- Successful multi-agent task decomposition and delegation.
- Reliable tool invocation and structured outputs.
- Evidence-backed research with source traceability.
- Effective context management across complex tasks.
- Measurable evaluation of answer quality and agent behaviour.
- Secure, observable and maintainable application architecture.
- A usable application experience beyond a conventional chatbot.

## 16. Current Project Status

**Current milestone:** M1 — Project Foundation and Architecture.

**Completed:**
- GitHub repository initialised.
- Python 3.12 environment established.
- uv project configuration established.
- Source package and CLI entry point verified.
- Initial README and Git ignore rules created.

**Pending:**
- Architecture documentation.
- Certification traceability matrix.
- Architecture Decision Records.
- Testing and code quality standards.
- Initial Git commit.

---

**Document owner:** WorldLens AI Project  
**Document role:** Project-level architectural baseline
