# mcp_server

MCP server that exposes the pipeline to Claude Desktop, Claude Code and other agents.

| Kind | Name | Purpose |
|---|---|---|
| Tool | `search_knowledge_base` | ACL-filtered retrieval |
| Tool | `validate_gherkin` | Syntax and style check |
| Tool | `generate_tests` | Start a run from a PRD, returns a run ID |
| Tool | `get_run` | Scenarios, coverage and trace for a run |
| Tool | `submit_review` | Approve or reject scenarios (reviewer scope only) |
| Resource | BDD rules, feature files, run reports | Read-only context |
| Prompt | Review checklist | Guides a human or agent reviewer |

Transports: stdio for local clients, streamable HTTP with bearer auth for remote use.
