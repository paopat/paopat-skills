---
name: platform-webapp-dev
description: Architect and build platforms, backend services, APIs, and web applications using Litestar, hexagonal architecture, inward-only dependencies, and src/ project layout. Apply after project-foundation.
---
# platform-webapp-dev

Extends `project-foundation` for Litestar services and hexagonal architecture.

## Architecture

- **Deployment Model**: Dedicated environment per customer (own codebase, 1 engine process, 1 Postgres DB, isolated object storage namespace).
- **Dependency Rule**: Inward only (`adapters -> ports <- application -> domain`). `domain` and `ports` use standard library `dataclasses` only, with zero I/O or external imports.
- **Transaction Boundary**: Manage transactions in `application/`; `adapters/outbound/postgres.py` never commits or rolls back.

## Project Layout

```text
src/
├── main.py                         # System startup and configuration
├── adapters/
│   ├── inbound/
│   │   └── http_api.py             # User and system request entry points
│   └── outbound/
│       ├── external_service.py     # External systems and notifications
│       ├── object_storage.py       # Document and file storage
│       └── postgres.py             # Business data, tasks, and search
├── application/
│   ├── coordinator.py              # Business process and query coordination
│   └── dispatcher.py               # Background task execution
├── domain/
│   ├── events.py                   # Business events and facts
│   ├── results.py                  # Business operation outcomes
│   ├── state.py                    # Business records and lifecycle state
│   ├── step.py                     # Business rules and state changes
│   ├── tasks.py                    # Business process actions
│   └── transitions.py              # Business lifecycle transitions
└── ports/
    ├── external.py                 # External service contracts
    ├── inbound.py                  # Request handling contracts
    └── storage.py                  # Data and file access contracts
```

## Gotchas

- Never import `msgspec`, `psycopg`, `sqlalchemy`, or `httpx` inside `domain/` or `ports/`.
