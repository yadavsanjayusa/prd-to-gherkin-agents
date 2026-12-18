# Roadmap

Tick items off as you build them. Each milestone should end with tests passing and the README updated.

## Milestone 1 — Backend core, agents and MCP server

- [ ] Config module with model tiers, budgets and thresholds from environment variables
- [ ] LLM client: structured output through tool use, retries with backoff and jitter, circuit breaker, fallback model
- [ ] Mock LLM provider so the whole pipeline runs offline (tests, CI, demos)
- [ ] Per-run tracing: spans, token usage and cost by agent, token budget enforcement
- [ ] Input guardrails: PII masking (email, phone, SSN, Luhn-checked card numbers), injection screening, fail closed
- [ ] Extractor agent: PRD → numbered requirements with source quotes
- [ ] Knowledge base: structure-aware chunking, hybrid search, reranking, ACL filter applied before ranking
- [ ] Generator agent: scenarios with every step tagged to requirement IDs
- [ ] Validators: Gherkin syntax, coverage map, step → PRD grounding check, critic score
- [ ] `Orchestrator` interface + plain Python supervisor with typed, checkpointed state
- [ ] Review queue: confidence-based routing, approve / edit / reject, decisions stored
- [ ] Publishers: `.feature` export, GitHub pull request, Jira/Xray (dry run without credentials)
- [ ] FastAPI endpoints: runs, run detail, reviews, knowledge-base search, metrics
- [ ] MCP server: `search_knowledge_base`, `validate_gherkin`, `generate_tests`, `get_run`, `submit_review`; BDD rules and feature files as resources; review checklist prompt; stdio + streamable HTTP

## Milestone 2 — Evaluations, tests and CI

- [ ] Golden set: 10+ PRDs with expected requirements and reference feature files
- [ ] Metrics: requirement recall, coverage, hallucination rate, syntax pass rate, retrieval recall@k and MRR
- [ ] Thresholds file; eval runner exits non-zero on regression
- [ ] Unit tests for guardrails, retrieval, validators, supervisor decisions, MCP tools
- [ ] GitHub Actions: lint, tests, eval gate (mock provider)

## Milestone 3 — React + TypeScript frontend

- [ ] New run page (paste or upload a PRD)
- [ ] Runs list with status, cost and confidence
- [ ] Run detail: requirements, scenarios with traceability links, flagged steps, trace timeline
- [ ] Review queue with approve / edit / reject
- [ ] Metrics page: cost, tokens, override rate, eval trends

## Milestone 4 — Infrastructure and docs

- [ ] Dockerfiles and `docker compose up` for API, MCP server and UI
- [ ] AWS CDK stack (see docs/ARCHITECTURE.md)
- [ ] Architecture decision records in `docs/decisions/`

## Milestone 5 — Verify and demo

- [ ] End-to-end run against the real Claude API on three sample PRDs
- [ ] Record a 3-minute demo video
- [ ] Write a short blog post on the design and trade-offs

After Milestone 5, work through [LABS.md](LABS.md).
