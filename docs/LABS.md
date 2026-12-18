# Labs

Extensions to build after the core is working. Each one deepens a skill that comes up in principal-level AI interviews.

| # | Lab | Done when |
|---|---|---|
| 1 | Swap SQLite for Postgres + pgvector | All tests and evals pass against Postgres in Docker Compose |
| 2 | Move orchestration to AWS Step Functions with task-token human review | A run pauses for review and resumes when a reviewer approves through the API |
| 3 | Build a LangGraph `Orchestrator` using the same agents | Both orchestrators pass the same golden set; write up the trade-offs |
| 4 | Calibrate the LLM judge against human labels | Report judge–human agreement and only gate on criteria above your threshold |
| 5 | Export traces with OpenTelemetry | Runs appear in a tracing backend (Langfuse, Jaeger or X-Ray) |
| 6 | Red-team the system | Plant injection pages in the knowledge base; document each attack and the fix |
| 7 | Secure the remote MCP server with OAuth and per-tool scopes | A token without the reviewer scope cannot call `submit_review` |
| 8 | Shadow and canary-compare two model versions | A comparison report and automatic rollback on metric regression |
