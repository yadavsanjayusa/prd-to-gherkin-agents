# prd-to-gherkin-agents

Turn product requirement documents (PRDs) into validated, traceable Gherkin test suites with a team of Claude-powered agents, with a human reviewer in the loop.

> Status: early development. See [docs/ROADMAP.md](docs/ROADMAP.md) for what is built and what is next.

## What it does

1. **Screens the input.** Masks PII and flags prompt-injection attempts before anything reaches a model. It fails closed.
2. **Extracts requirements.** Turns the PRD into numbered requirements (`R-001`, `R-002`, …), each with the source sentence it came from.
3. **Retrieves context.** Pulls the team's BDD rules, a domain glossary and similar existing feature files from a permission-aware knowledge base.
4. **Generates scenarios.** Writes Gherkin and tags every step with the requirement IDs it covers.
5. **Checks the work.** Validates syntax, maps coverage, traces every step back to the PRD to catch hallucinations, and scores quality with a critic.
6. **Decides.** A supervisor retries uncovered requirements (bounded), routes low-confidence output to a human, and enforces token budgets.
7. **Gets human approval.** Reviewers approve, edit or reject each scenario in a React UI. Their decisions feed the evaluation set.
8. **Publishes.** Approved tests go out as `.feature` files, GitHub pull requests and Jira/Xray test cases.

The same capabilities are exposed through an **MCP server**, so Claude Desktop, Claude Code and other agents can search the knowledge base, validate Gherkin, start runs and check results.

## Architecture

```mermaid
flowchart LR
    PRD[PRD] --> G[Input guardrails]
    G --> X[Extractor agent]
    X --> R[Retrieval: hybrid search + ACL filter]
    R --> GEN[Generator agent]
    GEN --> V[Validators: syntax, coverage, grounding, critic]
    V --> S{Supervisor}
    S -- uncovered requirements, max 3 rounds --> GEN
    S -- low confidence --> H[Human review UI]
    S -- high confidence --> P[Publish]
    H -- approved --> P
    P --> OUT[.feature files / GitHub PR / Jira-Xray]
```

The production deployment on AWS (CloudFront, API Gateway, Step Functions, ECS Fargate, Claude on Amazon Bedrock, Aurora Postgres with pgvector) is described in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Tech stack

| Layer | Choice |
|---|---|
| Agents and API | Python 3.12, FastAPI, Anthropic SDK (Claude API or Amazon Bedrock) |
| Orchestration | Plain Python supervisor behind an `Orchestrator` interface; LangGraph and Step Functions versions as alternatives |
| Knowledge base | Hybrid BM25 + vector search, reranking, ACL filtering; SQLite locally, Postgres + pgvector in production |
| MCP server | Python MCP SDK; stdio and streamable HTTP transports |
| Frontend | React + TypeScript (Vite) |
| Infrastructure | Docker Compose locally; AWS CDK (TypeScript) for cloud |
| Quality | pytest, golden-set evaluations as a CI gate, GitHub Actions |

## Repository layout

```
backend/      FastAPI service, agents, guardrails, retrieval, tracing
mcp_server/   MCP server exposing tools, resources and prompts
frontend/     React + TypeScript review UI
evals/        Golden set, metrics and thresholds for the CI gate
infra/        Docker Compose and AWS CDK stack
docs/         Architecture, roadmap, labs, design decisions
```

## Getting started

Setup instructions arrive with the first milestone. The plan is:

```bash
cp .env.example .env          # add ANTHROPIC_API_KEY, or keep LLM_PROVIDER=mock to run offline
docker compose up             # API on :8000, UI on :5173
```

## Design principles

- **Bounded autonomy.** Every agent loop has step, token and time limits, and a human exit.
- **Traceability first.** Every generated step links to the requirement and the PRD sentence behind it.
- **Fail closed.** If a guardrail or permission check can't run, the request stops.
- **Evaluate before shipping.** Prompt or model changes must pass the golden set in CI.
- **No lock-in.** The core logic is plain, testable Python; frameworks plug in behind interfaces.

## License

[MIT](LICENSE)
