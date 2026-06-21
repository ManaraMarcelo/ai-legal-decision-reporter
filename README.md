# AI-Powered Legal Decision Reporter

![cover](cover.svg)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20Pipeline-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM%20%2F%20Engine-D71F00)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI-412991)
![Gemini](https://img.shields.io/badge/LLM-Gemini-4285F4)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white)
![cryptography](https://img.shields.io/badge/Security-cryptography-FF6B35)

> **Domain-Specialized AI Pipeline** — AI classification of specialized legal decisions with domain-specific prompts, declarative field schemas, and validated persistence with explicit pending tracking.

---

## Overview

Specialized legal decision workflows require classification fields, context rules, and accepted value sets that differ substantially from general reporting flows. Merging them into a shared pipeline creates maintenance complexity and risk of cross-contamination between domains.

This pipeline addresses that by providing a fully dedicated processing path for specialized legal portfolios. It fetches eligible records, enriches them with complementary text, builds domain-specific prompts, parses AI responses defensively, validates against declarative schemas, and persists results with explicit pending flags for quality control.

The technical value lies in three pillars:

- **Domain isolation** — a separate project with its own prompts, schemas, and pipeline prevents specialized logic from contaminating the general reporting flow
- **Declarative schema validation** — accepted fields and allowed values are defined in configuration files, not hardcoded in the pipeline, making the system easy to extend as legal requirements evolve
- **Pending tracking** — every persisted record includes a pending field list, enabling downstream operators to identify and resolve incomplete classifications without reprocessing the entire batch

---

## Architecture

```mermaid
flowchart TD
    A[PostgreSQL — Eligible Records] --> B[Pipeline Orchestrator]
    B --> C[Portfolio Type Identifier]
    C --> D[Context Enricher — complementary text]
    D --> E[Domain-Specific Prompt Builder]
    E --> F[AI Inference — OpenAI / Gemini]
    F --> G[Defensive JSON Parser]
    G --> H[Field Normalizer]
    H --> I[Schema Validator — fields + allowed values]
    I --> J[SQLAlchemy — Persist Result + Pending Flags]
    J --> K[SQL Audit Script — operational verification]

    F -. provider fallback .-> L[Alternative AI Provider]
    G -. parse failure .-> M[Error Flag — persist with error status]
    I -. validation failure .-> N[Pending Fields — persist with gaps]
    M --> J
    N --> J
```

### Architectural Blocks

- **Orchestration** — lean pipeline entry point with no embedded business logic; all domain rules live in separate modules, keeping the orchestrator small and reusable
- **Enrichment layer** — fetches complementary text (related records, prior decisions, contextual metadata) to improve AI classification accuracy for each record
- **AI layer** — domain-specific prompt files are selected based on portfolio type; multi-provider support allows fallback when a provider is unavailable or returns low-quality output
- **Validation layer** — declarative schemas define required fields and allowed values per portfolio type; validation produces both a clean result and an explicit list of pending fields for operator review
- **Audit layer** — SQL scripts enable operational teams to query classification quality, pending rates, and error distributions without modifying application code

---

## Key Technical Challenges

### 1. Isolating specialized domain logic without duplicating infrastructure
Creating a separate project per portfolio type risks duplicating database connection code, AI provider setup, and core parsing utilities.

**How I solved it:**
- Shared infrastructure modules (DB connection, AI provider clients, JSON parser) are extracted into a reusable core
- Only domain-specific components (prompts, schemas, enrichment logic) live in portfolio-specific modules
- The pipeline orchestrator is a thin driver that wires shared infrastructure to domain logic

### 2. Building prompts that reliably surface domain-specific fields
Generic prompts produce generic responses. Legal classification requires specific field extraction that varies by portfolio type and subject matter area.

**How I solved it:**
- Separate prompt files per portfolio type and subject matter
- Prompts include explicit field lists, accepted values, and formatting instructions
- Prompt selection is driven by the portfolio type identifier at runtime, with no hardcoded branching in the pipeline

### 3. Validating responses against evolving legal schemas
Legal classification fields and accepted values change as regulations evolve. Hardcoding them in the pipeline creates maintenance friction.

**How I solved it:**
- Field definitions and allowed value sets are stored in declarative schema files (not in code)
- Validation reads the schema at runtime, so adding a new field or value requires only a schema file update
- Validation produces two outputs: the normalized result and the list of fields that remain pending

### 4. Making partial results useful, not lost
When AI cannot classify all required fields, discarding the entire response wastes the correctly classified fields and forces full reprocessing.

**How I solved it:**
- Partial results are persisted with a pending field list rather than rejected outright
- Operators can query pending records and resolve them through manual review or targeted reprocessing
- Error status is stored separately from pending status, distinguishing "incomplete" from "failed"

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Core language | Python 3.11+ | Clean module structure and AI/DB integration |
| AI inference | OpenAI + Gemini | Multi-provider for quality, cost, and availability balance |
| Database ORM | SQLAlchemy | Shared engine management across all pipeline stages |
| Database | PostgreSQL | Transactional storage for results, pending flags, and audit |
| Data processing | pandas | Record batching, normalization, and inspection |
| Security | cryptography | Credential and sensitive field handling |
| Configuration | python-dotenv | Environment-based credential separation |

---

## Architecture Decisions

**Separate project over shared pipeline** — specializing the pipeline for a specific legal domain avoids the hidden coupling that emerges when general and specialized flows share the same codebase and schema.

**Declarative schemas over hardcoded validation** — externalizing field definitions and allowed values into configuration files makes schema evolution a data change, not a code change, reducing deployment risk.

**Pending tracking over rejection** — persisting partial results with explicit pending fields preserves work done and gives operators actionable information rather than a silent gap in the database.

**Defensive parser always on** — even with well-designed prompts, AI output inconsistencies are inevitable at scale. The defensive parser is not an exception handler; it's a required production component.

---

## Results

- **Clean domain separation** — specialized legal portfolio logic is isolated from the general reporting pipeline, with zero cross-contamination risk
- **Operator-actionable output** — every persisted record is either complete or carries an explicit pending field list, enabling targeted resolution without full reprocessing
- **Evolving schema support** — new legal classification fields are added via schema file updates, not code changes
- **Multi-provider resilience** — automatic fallback between AI providers prevents classification gaps from single-provider outages

---

## What I'd Do Differently

1. **Schema versioning** — track schema changes over time so historical records can be re-validated against the schema version active when they were created
2. **AI confidence scoring** — add a secondary pass to rate classification confidence per field, flagging low-confidence fields for human review before persistence
3. **Real-time pending dashboard** — an operational view showing pending rates by portfolio type and subject matter would accelerate resolution workflows
4. **Prompt regression testing** — automated tests comparing AI outputs against labeled reference cases would detect prompt regressions when switching models or updating prompts
5. **Event-driven enrichment** — replace scheduled batch enrichment with event-driven triggers so new complementary text updates trigger reclassification automatically

---

## Running Locally

```bash
pip install -r requirements.txt
python src/pipeline.py
```

> Environment variables, database credentials, and integration details have been intentionally omitted for this public portfolio version.

---

## Author

**Marcelo Manara** — Software Engineer | AI Systems · Cloud · Python · AWS

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marcelo--manara-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/marcelo-manara)
[![GitHub](https://img.shields.io/badge/GitHub-ManaraMarcelo-181717?logo=github&logoColor=white)](https://github.com/ManaraMarcelo)
[![Portfolio](https://img.shields.io/badge/Portfolio-portifolio--peach--beta.vercel.app-000000?logo=vercel&logoColor=white)](https://portifolio-peach-beta.vercel.app)
