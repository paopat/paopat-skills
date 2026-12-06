---
name: data-analytics-engineering
description: Build and review data analytics, data engineering, AI, and ML pipelines using PostgreSQL, pgvector, SQLAlchemy Core, psycopg v3, msgspec, and NumPy. Apply after project-foundation.
---
# data-analytics-engineering

Extends `project-foundation` for data modeling, pipelines, `pgvector` retrieval, and numeric/ML workloads.

## Stack Additions

- **Numeric Computation**: NumPy
- **Flexible Payloads**: Store structured variable fields as PostgreSQL `JSONB` validated with `msgspec`

## Domain Rules

- Use `psycopg` v3 for state, queues, and `pgvector` operations; use SQLAlchemy Core for dynamic read queries and migrations.
- Use NumPy vectorized operations for numeric, statistical, and feature-engineering pipelines.

## Gotchas

- Do not introduce `pandas` or ORM layers when SQLAlchemy Core, `psycopg` v3, `msgspec`, and NumPy cover the requirement.
