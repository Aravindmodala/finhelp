# FinHelp — Business and Product Requirements

| Document control | Value |
| --- | --- |
| Version | 0.1 |
| Status | Proposed |
| Date | 2026-12-06 |
| Product | FinHelp |
| Audience | Product owner, engineering and security reviewers |

## 1. Executive summary

FinHelp is a proposed self-hosted personal financial assistant designed to turn fragmented financial records into actionable, auditable insights. Unlike a conventional expense dashboard, it combines deterministic financial calculations with conversational access and proactive reporting while retaining control over model deployment.

## 2. Problem and opportunity

Individuals managing multiple accounts, recurring obligations and debt must repeatedly reconcile transactions, estimate available cash and decide how to allocate income. Manual spreadsheets require ongoing maintenance, while hosted AI products may introduce additional data-sharing concerns.

FinHelp aims to reduce this operational burden without delegating control of money to an autonomous agent.

## 3. Target users and value proposition

The initial user is a privacy-conscious individual managing multiple accounts, recurring bills and repayment goals. The MVP is single-user and self-hosted. Broader commercialization is a future hypothesis, not an established business model.

The value proposition is consolidated financial visibility, explainable calculations, proactive reminders and control over inference infrastructure.

## 4. Objectives and scope

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-01 | Connect supported accounts using read-only financial ingestion or manual import | Must |
| FR-02 | Synchronize and deduplicate transactions; preserve source provenance | Must |
| FR-03 | Categorize expenses and support user corrections | Must |
| FR-04 | Track recurring obligations, budgets and shared expenses | Must |
| FR-05 | Calculate cash flow, minimum payments and debt scenarios | Must |
| FR-06 | Provide conversational access through authorized financial tools | Must |
| FR-07 | Generate scheduled daily and weekly financial reports | Must |
| FR-08 | Persist user-approved financial preferences and goals | Should |
| FR-09 | Present a responsive dashboard and notifications | Should |
| FR-10 | Support configurable local and self-hosted cloud inference | Should |

Out of scope: executing payments or trades, collecting bank login credentials, credit underwriting, tax filing, regulated advisory services, multi-tenant SaaS and autonomous financial commitments.

## 5. Core user journeys

1. **Onboarding:** Configure authentication, connect a supported account or import records, and confirm data coverage.
2. **Daily review:** Review balances, recent spending, upcoming obligations and data freshness.
3. **Weekly income review:** Reconcile actual income, reserve essential obligations and compare available allocation scenarios.
4. **Debt planning:** Record balances, interest rates and minimum payments; compare repayment strategies without executing them.
5. **Conversational analysis:** Ask a financial question, receive a grounded answer with calculation assumptions and source dates.
6. **Correction:** Correct a category or recurring obligation and apply an explicit rule to future matching records.

## 6. Financial business rules

- Use decimal arithmetic and explicit currency codes; do not combine currencies without a dated exchange rate.
- Distinguish available balances, posted balances and pending transactions.
- Reconcile internal transfers and card repayments to avoid double counting spending.
- Offset refunds and reimbursements against appropriate expenses when supported by evidence.
- Separate required payments from discretionary spending and distinguish confirmed bills from predictions.
- Never assume missing account data represents zero balances or zero obligations.
- Withhold definitive affordability guidance when available cash or required commitments are unknown.
- Treat LLM output as explanatory; authoritative calculations come from tested financial services.

## 7. Privacy and non-functional requirements

| Area | Requirement |
| --- | --- |
| Access control | Authenticated single-user access; deny unauthorized tool calls |
| Secrets | Encrypted token storage, restricted access, no secrets in source control or prompts |
| Data minimization | Send only necessary financial facts to the model; redact sensitive identifiers |
| Integrity | Idempotent ingestion, auditable corrections and reproducible calculations |
| Reliability | Retry transient failures, prevent duplicate scheduled reports, expose stale data |
| Security | TLS, dependency review, prompt-injection defenses and restricted tool permissions |
| Recovery | Encrypted backups and tested restoration before production use |
| Portability | Containerized deployment and replaceable model provider |
| Cost | Target infrastructure budget of $20/month initially, subject to measured resource needs and provider terms |

Self-hosting reduces external inference exposure but does not eliminate reliance on banking aggregators or cloud infrastructure. Production security and privacy claims require verification.

## 8. Proposed solution

A modular FastAPI backend owns financial domain logic and PostgreSQL persistence. A PydanticAI agent accesses scoped, read-only financial tools and uses an Ollama-hosted model. React provides the user interface. A scheduler invokes deterministic reporting workflows independently of model availability. Plaid is a candidate ingestion provider; manual import provides a fallback.

## 9. MVP acceptance criteria

- Replaying the same ingestion batch does not duplicate transactions.
- Fixture-based spending totals reconcile to expected decimal values.
- Internal transfers and card payments are not counted twice.
- Missing or stale balances are explicitly identified in reports.
- Unauthorized requests cannot retrieve financial records.
- The agent cannot execute payments or access raw banking credentials.
- Scheduled jobs are idempotent and report failures.
- Financial calculations remain available when the model is offline.
- A backup can be restored successfully in a test environment.

## 10. Success measures

Proposed pilot measures: zero unexplained reconciliation differences on controlled fixtures; zero duplicate transactions in replay tests; zero unauthorized access in security tests; successful scheduled report delivery during a seven-day pilot; and actual monthly infrastructure cost within the initial budget. Measure report usefulness and model latency during the pilot before setting additional targets.

## 11. Delivery roadmap

| Milestone | Deliverable |
| --- | --- |
| M1 | Backend foundation, configuration and test harness |
| M2 | Data model, migrations and synthetic fixtures |
| M3 | Ingestion, synchronization and reconciliation |
| M4 | Budgeting, recurring obligations and debt calculations |
| M5 | Private inference and authorized agent tools |
| M6 | Financial memory, dashboard and scheduled reports |
| M7 | Security review, recovery tests and deployment |

## 12. Risks and dependencies

| Risk | Mitigation |
| --- | --- |
| Banking provider eligibility, coverage or pricing | Verify terms; maintain manual import fallback |
| Stale or incomplete financial records | Expose freshness and coverage; require confirmation |
| Model hallucinations or prompt injection | Scoped tools, validated outputs and deterministic calculations |
| CPU inference latency | Benchmark quantized models; keep reporting independent of inference |
| Infrastructure compromise | Least privilege, patching, encrypted storage and recovery testing |
| Scope creep | Prioritize single-user MVP; defer commercial features |

## 13. Open decisions

Confirm banking provider access, hosting region and provider, authentication mechanism, notification channel, retention policy, model benchmark results and software license before production deployment. Commercial pricing and market validation are deferred until the personal MVP is proven.
