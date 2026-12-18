# Architecture

## Run flow

| Step | Component | Calls Claude | Notes |
|---|---|---|---|
| 1 | Input guardrails | No | PII masking, injection screening, fail closed |
| 2 | Extractor agent | Yes (small tier) | PRD → numbered requirements with source quotes |
| 3 | Retrieval | No | Hybrid search, rerank, ACL filter before ranking |
| 4 | Generator agent | Yes (large tier) | Steps tagged with requirement IDs |
| 5 | Validators | Partly | Syntax and coverage are deterministic; grounding and critic use Claude |
| 6 | Supervisor | No | Retry (max 3 rounds), escalate, or route by confidence; token budget |
| 7 | Human review | No | Approve, edit or reject in the UI |
| 8 | Publish | No | `.feature` files, GitHub PR, Jira/Xray |

## Production deployment on AWS

```mermaid
flowchart LR
    subgraph Clients
        UI[Reviewers: React UI]
        MCPC[Claude Desktop / Claude Code]
        SRC[PRD sources: S3, Confluence, Jira]
    end
    subgraph Edge
        CF[CloudFront + WAF]
        APIGW[API Gateway: TLS, JWT, rate limits]
        SSO[Cognito / corporate SSO]
        EB[EventBridge]
    end
    subgraph Services[Private subnets]
        API[API service: FastAPI on ECS Fargate]
        MCP[MCP server: streamable HTTP, OAuth scopes]
        SFN[Step Functions: Distributed Map per PRD]
        AG[Agent workers on ECS Fargate]
        ING[Ingestion worker]
        PUB[Publisher + notifier]
    end
    subgraph AI
        RT[Model router: tiers, budgets, fallback]
        BR[Claude on Amazon Bedrock]
        GR[Bedrock Guardrails + Comprehend]
    end
    subgraph Data[Encrypted with KMS]
        PG[(Aurora Postgres + pgvector)]
        S3[(S3: PRDs, features, reports)]
        DDB[(DynamoDB: task tokens)]
        RD[(ElastiCache Redis)]
        SM[(Secrets Manager)]
    end
    UI --> CF --> APIGW
    MCPC --> APIGW
    SSO -.-> APIGW
    SRC --> EB
    APIGW --> API
    APIGW --> MCP --> API
    API --> SFN
    EB --> SFN
    EB --> ING --> PG
    SFN --> AG
    SFN --> DDB
    AG --> RT --> BR
    AG --> GR
    AG --> PG
    AG --> S3
    AG --> PUB --> EXT[GitHub / Jira-Xray / Slack]
```

**Cross-cutting:** CloudWatch metrics and alarms, OpenTelemetry traces with token cost per run, CloudTrail plus a run audit log, and a cost dashboard by team. **Delivery:** GitHub Actions → eval gate → CDK deploy (staging, then prod) → canary with automatic rollback.

## Key decisions

- **Plain Python orchestrator first.** Everything is explicit and testable; LangGraph and Step Functions plug in behind the same interface (Labs 2 and 3).
- **Permissions enforced at retrieval.** Chunks carry source ACLs and are filtered before ranking, never by asking the model to hide content.
- **Traceability as the hallucination check.** A step that can't be traced to a requirement is removed or sent to review.
- **Bedrock in production, Anthropic API as fallback.** Data stays in the AWS account; the router can switch providers.
