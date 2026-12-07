# FinHelp | System Architecture

> Privacy-first financial intelligence with deterministic calculations and self-hosted inference.

| Document control | Value |
| --- | --- |
| Version | 0.1 |
| Status | Proposed — pending review |
| Date | 2026-12-06 |
| Scope | Single-user MVP |
| Requirements | [Business requirements](BUSINESS.md) |

## 1. Architectural objectives

FinHelp consolidates financial records, computes reliable financial insights, and provides conversational and proactive assistance. The system must remain useful when the model is offline. Financial access is read-only; no payment, trading or money movement capabilities are exposed.

The design prioritizes a modular monolith over microservices, low operating cost, portability and explicit trust boundaries. All components described here are proposed, not implemented.

## 2. System context

```mermaid
flowchart LR
    User[Authenticated user] --> App[FinHelp]
    App --> Plaid[Plaid API]
    Plaid <--> Bank[Supported financial institutions]
    User -->|Manual import| App
    App --> Model[Self-hosted inference]
    App --> Notify[Notification delivery]
```

Plaid is the proposed primary aggregation provider, subject to production eligibility, pricing and account coverage. Manual import is the fallback. The ChatGPT Finances plugin is not assumed to expose a standalone API or reusable credentials.

## 3. Container architecture

```mermaid
flowchart TD
    Browser[React browser client] --> Proxy[TLS reverse proxy]
    Proxy --> API[FastAPI application]
    Proxy --> UI[Static React assets]
    API --> Auth[Authentication and authorization]
    API --> Agent[PydanticAI orchestration]
    API --> Domain[Financial domain services]
    Agent --> LLM[Ollama / private model]
    Agent --> Tools[Validated read-only tools]
    Tools --> Domain
    Domain --> DB[(PostgreSQL)]
    Worker[Worker and scheduler] --> Domain
    Worker --> Ingest[Banking adapters]
    Ingest --> Plaid[Plaid]
    Ingest --> DB
    Plaid -->|Verified webhook| API
    API -->|Persist job| DB
    Worker --> Notify[Notification adapter]
```

| Component | Responsibility | Technology |
| --- | --- | --- |
| Web client | Dashboard, chat, account linking and corrections | React / TypeScript |
| API | Authentication, validation and application orchestration | FastAPI / Pydantic |
| Financial domain | Reconciliation, budgets, debt and reports | Python / Decimal |
| Agent | Tool selection and grounded explanations | PydanticAI |
| Inference | Local or privately hosted model | Ollama; benchmark Qwen 4B/8B |
| Persistence | Financial records, jobs, audit events | PostgreSQL / SQLAlchemy / Alembic |
| Ingestion | Provider-specific API mapping | Plaid SDK / manual CSV |
| Background worker | Sync, report generation, retries | APScheduler + durable PostgreSQL jobs |
| Edge | TLS termination and same-origin routing | Caddy or equivalent |

## 4. Module boundaries

```text
finhelp/
  backend/
    pyproject.toml
    app/
      main.py
      api/
        routes/
        dependencies.py
      core/
        config.py
        security.py
        logging.py
      domain/
        accounts/
        transactions/
        budgets/
        debts/
        reporting/
      application/
        services/
        ports/
      infrastructure/
        db/
        banking/
          plaid/
          manual/
        inference/
        notifications/
      agent/
        orchestrator.py
        tools/
        prompts/
      jobs/
        scheduler.py
        worker.py
    migrations/
    tests/
      unit/
      integration/
      security/
  frontend/
  deploy/
  docs/
  compose.yaml
  .env.example
```

Domain modules must not depend on FastAPI, Plaid, Ollama or database ORM objects. Application services coordinate domain logic through typed ports. Infrastructure implements those ports. API and agent tools share application services, not duplicated financial calculations.

## 5. Financial ingestion

### 5.1 Account connection

```mermaid
sequenceDiagram
    participant U as Browser
    participant A as API
    participant P as Plaid
    participant D as Database
    U->>A: Request link token
    A->>P: Create link token
    P-->>A: Short-lived link token
    A-->>U: Link token
    U->>P: Complete Plaid Link
    P-->>U: Public token
    U->>A: Exchange public token
    A->>P: Exchange token
    P-->>A: Access token and item ID
    A->>D: Encrypt token and persist connection
    A->>D: Enqueue initial synchronization
    A-->>U: Connection status
```

Access tokens never reach the browser or model. Link callbacks are authenticated and validated. The server selects read-only products and requests only necessary permissions.

### 5.2 Incremental synchronization

Use the provider transaction cursor where supported. Fetch all pages, stage changes, apply additions/modifications/removals and advance the cursor atomically. On pagination mutation or transient failure, restart from the last committed cursor as required by the provider. Use a per-connection lock to prevent overlapping synchronization.

Webhook requests must be verified using the provider's documented verification procedure before enqueueing work. Periodic reconciliation provides recovery when webhooks are delayed or missed. Apply bounded retries with backoff and surface connection errors to the user.

### 5.3 Provider contract

```python
class BankingProvider(Protocol):
    async def list_accounts(self, connection_id: UUID) -> list[AccountSnapshot]: ...
    async def sync_transactions(self, connection_id: UUID, cursor: str | None) -> SyncBatch: ...
    async def get_liabilities(self, connection_id: UUID) -> LiabilitySnapshot: ...
```

Illustrative interface only. Provider-specific capabilities, unsupported fields and freshness must be explicit. Manual imports use staged validation, preview and deduplication; they do not pretend to support live balance refresh.

## 6. Persistence and data integrity

| Entity | Purpose |
| --- | --- |
| users | Owner identity and preferences |
| bank_connections | Provider item, encrypted token, cursor, connection state |
| accounts | Provider account mapping, type, currency |
| balance_snapshots | Available/current balance, observed timestamp |
| transactions | Provider ID, amount, currency, status, dates, category |
| transaction_rules | User-approved categorization and transfer rules |
| recurring_obligations | Confirmed or predicted bills and due dates |
| debts | Balance, APR, minimum payment, source and freshness |
| budgets / goals | Period limits, repayment and savings targets |
| shared_expenses | Expense allocation and reimbursement links |
| financial_memory | Explicit preferences, provenance and revision |
| conversations | Optional retained chat history |
| jobs / job_runs | Durable work, leases, attempts and execution status |
| reports / audit_events | Calculation snapshots, provenance and security events |

Use UUID primary keys, owner-scoped foreign keys and unique provider identifiers scoped to the connection. Monetary fields use PostgreSQL NUMERIC and Python Decimal; rates use explicit precision. Store timestamps in UTC and evaluate calendar periods in the user's configured timezone. Preserve source currency and distinguish observed, inferred and user-entered values.

Pending-to-posted replacements must be reconciled using provider references where available. Do not deduplicate unrelated purchases solely because amount and date match. A detailed schema and retention policy will be specified separately.

## 7. Financial intelligence engine

All authoritative arithmetic belongs to deterministic services:

- Ledger reconciliation: distinguish external spending, income, internal transfers, card repayments, refunds and debt payments.
- Budget engine: aggregate net categorized expenses within explicit date and currency boundaries.
- Cash-flow engine: available cash minus confirmed unpaid commitments and configured reserves; return an incomplete result if required inputs are missing.
- Debt engine: compare repayment scenarios using explicit APR, minimum payment, fees and assumptions; distinguish estimates from lender statements.
- Recurring detection: propose candidates from transaction patterns; user confirmation overrides predictions.
- Reporting: persist calculation inputs, source dates, assumptions and result version.

Never infer zero balances from missing records. Do not sum multiple currencies without a dated conversion rate. Avoid double counting card purchases and subsequent repayments.

## 8. Agent architecture

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant G as Agent
    participant M as Private LLM
    participant T as Financial tools
    U->>A: Financial question
    A->>G: Authorized request context
    G->>M: Minimized prompt and tool schemas
    M-->>G: Proposed tool call
    G->>T: Validate arguments and enforce owner scope
    T-->>G: Structured facts and freshness
    G->>M: Bounded tool results
    M-->>G: Draft explanation
    G-->>A: Validated response with provenance
    A-->>U: Answer and limitations
```

Use a single agent initially, not a multi-agent system. The model selects tools but does not receive database credentials, raw bank tokens, arbitrary SQL or unrestricted network access. Tool arguments are typed and bounded; authorization is enforced by the server, never by the prompt.

| Tool | Output |
| --- | --- |
| get_account_summary | Account balances and freshness |
| get_spending_summary | Net category totals and date range |
| list_transactions | Bounded, filtered transaction records |
| get_upcoming_obligations | Confirmed and predicted obligations |
| calculate_cash_flow | Deterministic result and missing inputs |
| compare_debt_strategies | Scenario results and assumptions |
| get_budget_status | Limits, usage and remaining allocation |

Limit tool iterations, response size, execution time and concurrency. Treat transaction descriptions and imported text as untrusted data. Model output is explanatory; display authoritative totals directly from service results. If the model fails, return a deterministic report or an explicit unavailable state. User-approved preference changes use separate authenticated application operations.

## 9. API surface

Proposed versioned routes:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /health/live | Process health |
| GET | /health/ready | Dependency readiness |
| POST | /api/v1/connections/link-token | Start linking |
| POST | /api/v1/connections/exchange | Complete linking |
| POST | /api/v1/connections/{id}/sync | Request synchronization |
| DELETE | /api/v1/connections/{id} | Disconnect provider |
| POST | /api/v1/webhooks/plaid | Verified provider events |
| GET | /api/v1/accounts | Account overview |
| GET | /api/v1/transactions | Paginated transactions |
| GET | /api/v1/spending | Aggregated spending |
| GET | /api/v1/obligations | Upcoming obligations |
| GET / PUT | /api/v1/budgets | Budget configuration |
| POST | /api/v1/debt/scenarios | Calculate repayment scenarios |
| POST | /api/v1/chat | Agent conversation |
| GET | /api/v1/reports | Generated reports |

Use consistent error responses, request IDs, bounded pagination and idempotency for retryable mutations. Streaming chat via SSE is optional; disable proxy buffering for that endpoint if adopted.

## 10. Scheduling and reliability

Run the scheduler in a dedicated worker process, not in every API replica. Persist jobs and execution state in PostgreSQL. Use unique execution keys, leases and bounded retries to prevent duplicate work. Store report generation separately from notification delivery so a delivery failure does not regenerate the report.

Proposed defaults: morning review at 09:00, evening review at 21:00, weekly income review on Friday, periodic account sync subject to provider limits. All schedules are configurable and timezone-aware. Handle daylight-saving changes explicitly. Deterministic reports must continue without inference. Notifications should contain minimal sensitive information and link to authenticated views.

## 11. Security and privacy

| Threat | Control |
| --- | --- |
| Account takeover | Established authentication library/provider, strong credentials, MFA where supported |
| Session theft | Secure HttpOnly cookies, appropriate SameSite, expiry and rotation |
| CSRF / XSS | CSRF validation for mutations, same-origin deployment, CSP and output escaping |
| Unauthorized record access | Owner-scoped queries and service-level authorization |
| Token exposure | Authenticated encryption, separate key storage, redacted logs |
| Prompt injection | Treat external content as data, scoped tools, no arbitrary execution |
| Forged webhooks | Provider signature verification and replay protection |
| Database compromise | Restricted network, least privilege, encrypted backups |
| Dependency compromise | Locked dependencies, vulnerability scanning, reviewed updates |

Do not expose PostgreSQL or Ollama directly to the public internet. Keep credentials out of Git, logs and prompts. Use synthetic test data. Define disconnect, deletion, backup retention and restore procedures before production. Self-hosting inference does not eliminate trust in Plaid or the hosting provider.

## 12. Deployment topology

```mermaid
flowchart TD
    Client[Browser] -->|HTTPS or private VPN| Edge[Reverse proxy]
    subgraph Host[Single private VPS]
        Edge --> Web[React static assets]
        Edge --> API[FastAPI]
        API --> DB[(PostgreSQL)]
        API --> Model[Ollama]
        Worker[Scheduler / worker] --> DB
        Worker --> Model
    end
    Worker -->|TLS| Provider[Financial provider]
    Provider -->|Verified HTTPS webhook if enabled| Edge
```

Local development uses Docker Compose and a local Ollama instance. Production initially targets one Linux VPS with persistent encrypted storage and separate backups. A private VPN can restrict user access; a public webhook endpoint, if needed, is separately constrained. A polling-only mode is an alternative where supported.

Start benchmarking with a quantized 4B model and 12–16 GB RAM; 8B or longer context may require more memory. CPU inference latency, cloud availability and provider fees must be measured. Initial infrastructure target is $20/month, not a guaranteed quote. No GPU requirement is assumed.

## 13. Observability and testing

Collect structured redacted logs, sync age, job failure counts, API latency, inference latency and database health. Avoid transaction descriptions, account identifiers and prompts in telemetry by default.

Test layers: pure domain unit tests with decimal fixtures; provider contract tests using sandbox or mocks; PostgreSQL integration tests for atomic cursor updates and deduplication; authorization and prompt-injection tests; scheduler retry and duplicate-delivery tests; backup restoration and end-to-end synthetic workflows.

CI should run formatting, linting, type checks, tests and dependency scanning before merge. Production credentials are not available to pull-request workflows.

## 14. Architecture decisions and trade-offs

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Modular monolith | Simpler deployment and transactional consistency | Requires disciplined module boundaries |
| PostgreSQL durable jobs | Avoid additional broker cost initially | Worker lease/retry logic must be tested |
| Deterministic financial engine | Accuracy and auditability | More explicit domain implementation |
| Provider abstraction | Avoid Plaid lock-in | Mapping and capability contracts add effort |
| Private inference | Control over model data path | CPU latency and maintenance |
| Single-user MVP | Reduce security and product complexity | Multi-tenant expansion requires redesign |

## 15. Implementation order and review gates

1. Foundation: configuration, health endpoints, CI, Compose and test harness.
2. Persistence: migrations, owner scoping and synthetic fixtures.
3. Ingestion: sandbox integration, manual imports and reconciliation tests.
4. Intelligence: budgets, obligations, cash flow and debt calculations.
5. Agent: model benchmark, scoped tools and grounded responses.
6. Experience: dashboard, scheduler, notifications and approved memory.
7. Production readiness: threat review, restore drill, performance and cost validation.

Open decisions: authentication implementation, exact model and quantization, Plaid eligibility and supported institutions, notification provider, retention duration, hosting region, backup strategy and license. Review these before introducing real financial data.

No implementation or production security claim is implied by approval of this document.
