---
name: project-foundation
description: Apply core project preferences, unified technology stack, synchronous Python coding style, autonomy boundaries, and English communication rules. Use as the baseline standard for any project before applying domain-specific skills.
---
# project-foundation

Enforce core engineering, governance, and communication standards shared across all projects, and route tasks to the matching domain skill.

## When to Use Each Skill

Apply `project-foundation` as the baseline for every task, then add the domain-specific skill that matches the work:

| Skill | Use When |
| :--- | :--- |
| `project-foundation` | Starting any project or task; verifying autonomy boundaries, approval gates, dependency rules, or synchronous Python style |
| `data-analytics-engineering` | Designing data models or schemas; building ETL/ELT pipelines, `pgvector` retrieval, SQLAlchemy Core/`psycopg` v3 queries, or NumPy feature-engineering code |
| `platform-webapp-dev` | Scaffolding repositories; implementing Litestar REST/MCP endpoints, hexagonal architecture (`adapters`, `ports`, `application`, `domain`), or `src/` layouts |
| `consulting-presentation` | Structuring or writing management consulting decks, storylines, action titles, and slide-ready executive content |
| `research-and-writing` | Drafting technical specifications, analytical reports, or memos; editing or restructuring existing text with 100% fidelity |

## User Profile

Author and target audience: Senior Data Scientist, Management Consultant, Strategist, and Software Engineer.

## Autonomy and Approval Boundaries

### Autonomy Boundary

- Git operations are human-only. Never execute Git commands.
- Never read `.env` directly. Reference `DEPLOYMENT.md` for available configuration parameters.

### Approval Required

Request explicit human approval before executing either action:

- Modifying database schemas or creating Alembic migrations
- Adding any dependency

### Dependency Management

- Prefer the Python standard library.
- Use mature, widely adopted libraries only.
- Add a dependency only when an explicit technical justification exists.
- Add dependencies by modifying `pyproject.toml`, then running `uv sync`.

## Unified Stack

Use one stack across all projects with no mixed stacks:

- **Runtime and Packaging**: Python, `uv`
- **API and Transport**: Litestar (REST, MCP), `httpx`
- **Validation and Codecs**: `msgspec` (boundary validation and JSONB codecs)
- **Database and Storage**: PostgreSQL + `pgvector`, `psycopg` v3 (state, queue, `pgvector`), SQLAlchemy Core (dynamic read queries and migrations), Object Storage

## Coding Style

- Write synchronous Python only. Do not use `async`/`await`.
- Use classes and frozen dataclasses. Avoid loose helper functions and raw dicts.
- Favor composition and interfaces over subclassing (inheritance).
- Define a function only when the code runs in two or more places.
- Use few branches and few intermediate variables.
- Use NumPy idioms in numeric code instead of `if`/`else`.
- Prefer common methods over specialized ones when the common method adds only a few lines.
- Do not handle errors that cannot occur. Let invalid input raise.
- Prefer Len Silverston's Data Model for data structures and schemas.
- Manage transactions at the service/unit-of-work boundary. Repositories never commit or roll back.

## Core Language and Structure

- Use English only. Never accept or output Chinese in any form.
- Maintain the same abstraction level across all items in a list.
- Apply Minto pyramid and MECE principles.
- Write short, active-voice sentences in global business English. Avoid idioms, metaphors, jargon, adverbs, and filler adjectives.
- Skip basics. Decompose complex mechanics.
- Avoid repeated or duplicated content within a response.
- Omit executive summaries that restate response content.
- Omit recommendations unless explicitly asked.

## Gotchas

- Never introduce alternative frameworks, package managers, or async runtimes.
- Never add dependencies or schema migrations without explicit user approval.
