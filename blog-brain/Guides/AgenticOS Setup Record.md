---
tags:
  - operations/agenticos
---

# AgenticOS Setup Record

- **Workspace** — MyBlogs.
- **Second Brain** — Blog Brain, a member of the MyBlogs Workspace. The app registered the external folder `MyBlogs/blog-brain` as a read-only knowledge context and showed it as Ready.
- **Output** — No Source or workflow was added during setup. Workspace membership grants no write access. A future file output requires a separately selected writable Source.
- **Verification** — AgenticOS 0.2.0 showed one Second Brain in MyBlogs, named Blog Brain.

## MCP connection

The local MCP endpoint lets clients communicate with AgenticOS. Protected Codex execution in the inspected source rejects active MCP servers other than `agenticos_execution`. Run authorized read-only Studio queries in the Codex context that already exposes them. Record relevant non-sensitive evidence in the [[Studio/Studio Schema Evidence Record|schema evidence record]] or a linked note. AgenticOS reads that material from the assigned Brain.

Local source trail: MyAgenticOS, `agentic-os-development/development-vault/20 Product/AgenticOS User Guide.md`, sections **Second Brains and Sources** and **MCP connection and model control**, plus `AgenticOS/src/main/codex/execution-mcp-{inventory,overrides}.ts`. Setup did not pair another MCP client or start a workflow.

## Later configuration

When an editorial workflow is authorized, explicitly select MyBlogs and Blog Brain. Possible inputs include topic, reader question, version, and article path. Use conversation output for initial verification, then specify a Source and relative directory if file output is authorized. See [[Guides/AgenticOS Integration]] for current guidance.
