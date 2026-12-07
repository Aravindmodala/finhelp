# FinHelp

**Your finances. Your infrastructure. Your AI.**

![Status](https://img.shields.io/badge/status-planning-blue) ![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![Architecture](https://img.shields.io/badge/architecture-self--hosted-555555)

FinHelp is a proposed privacy-first personal financial assistant that combines read-only financial integrations, deterministic financial analytics and a self-hosted language model to help users understand spending, manage debt and plan ahead.

> **Project status:** Documentation and planning. No runtime, banking integration or security controls have been implemented yet.

## Product capabilities

| Capability | Planned outcome |
| --- | --- |
| Financial overview | Consolidated balances and transaction history |
| Expense intelligence | Categorization, recurring charges and spending trends |
| Budgeting | Spending limits, shared expense reconciliation and alerts |
| Debt planning | Minimum-payment tracking and repayment scenarios |
| AI assistant | Grounded conversational answers using scoped financial tools |
| Proactive reports | Scheduled daily summaries and weekly income reviews |

## Proposed architecture

```mermaid
flowchart TD
    UI[React dashboard] --> API[FastAPI]
    API --> Agent[PydanticAI agent]
    Agent --> LLM[Ollama / private LLM]
    Agent --> Tools[Scoped financial tools]
    API --> Tools
    Tools --> Engine[Deterministic financial engine]
    Engine --> DB[(PostgreSQL)]
    Bank[Plaid / manual import] --> Sync[Read-only ingestion]
    Sync --> DB
    Scheduler[Scheduler] --> Engine
    Scheduler --> Notify[Notifications]
```

## Technology stack

| Layer | Proposed technology |
| --- | --- |
| Frontend | React, TypeScript |
| Backend | Python 3.12, FastAPI, Pydantic |
| Persistence | PostgreSQL, SQLAlchemy, Alembic |
| Agent | PydanticAI, Ollama, quantized open-weight model |
| Financial ingestion | Plaid, manual imports |
| Scheduling | APScheduler |
| Development | uv, Docker Compose, Ruff, pytest |

## Privacy and security

- Read-only banking access; no transfers or payment execution.
- Keep banking credentials and access tokens out of prompts and source control.
- Calculate monetary values with decimal arithmetic outside the LLM.
- Enforce authentication, authorization and scoped tools before exposing financial records.
- Treat transaction descriptions and imported content as untrusted input.
- Self-host inference; Plaid and hosting providers remain external trust dependencies.
- Use synthetic fixtures for development and testing.

These are design requirements, not claims of implemented security.

## Roadmap

- [x] Repository and product documentation
- [ ] Backend foundation and configuration
- [ ] Database schema and migrations
- [ ] Financial ingestion and reconciliation
- [ ] Budget, cash-flow and debt engine
- [ ] Private LLM and agent tools
- [ ] Persistent preferences and financial memory
- [ ] Dashboard and scheduled notifications
- [ ] Security validation, testing and deployment

## Getting started

The repository is currently documentation-only. Runtime installation instructions, environment templates and Docker configuration will be added with the backend foundation.

## Documentation

- [Business and product requirements](docs/BUSINESS.md)

## Development guidelines

Use feature branches and focused pull requests. Add tests for financial calculations and access controls. Never commit real account data, API keys, access tokens or environment files. No license has been selected yet.
