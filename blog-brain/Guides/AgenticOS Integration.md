---
aliases:
  - AgenticOS Hub
tags:
  - operations/agenticos
---

# AgenticOS Integration

**MyBlogs** is the Workspace. **Blog Brain** is its external read-only Second Brain at `MyBlogs/blog-brain`. The installed AgenticOS 0.2.0 displayed the Brain as **Ready**, showed the Workspace membership, and indexed the ten notes present during initial registration. The app's graph detects vault notes independently of a workflow. Workspace membership grants knowledge access. A writable output folder requires its own Source registration.

The local client-facing MCP endpoint connects authorized clients to AgenticOS on loopback. The protected Codex execution path in the inspected AgenticOS source separately expects `agenticos_execution` as its only active MCP server. Use the existing Studio read-only tools from the Codex context that already exposes them, then record sanitized evidence in the vault using [[Studio/Read-only Studio Verification]]. A future AgenticOS workflow can read those notes through its assigned Brain. Studio MCP pairing and workflow runs were outside this setup.

## Finding evidence inside an authorized workflow

At local AgenticOS revision `6011949d`, the scoped knowledge tools bind access to one ready user Brain. `agenticos_brains_search` queries indexed graph metadata. A missed search result does not establish that a term is absent from note bodies. Start with the English research index or use `agenticos_brains_tree` to find the known note. `agenticos_brains_read_note` reads a bounded section of the selected note. Follow the returned offset when more content is available.

The scoped tool implementation checks the selected Brain and workflow scope before and after a call. If scope changes or the Brain becomes unavailable, recheck the saved binding and readiness in AgenticOS before relying on retrieval. Preserve the exact note path, relevant section, and source link in the evidence record. This source review used `src/main/mcp/scoped-knowledge-tools.ts` and `src/main/codex/execution-mcp-inventory.ts`. No workflow was run to test these calls.

For a future workflow, bind the Workspace and Brain explicitly, configure inputs for reader question, language, version, and optional article path, then review the expected result. Start with conversation output when execution is authorized. File output requires an explicitly selected writable Source. Keep credentials and runtime configuration outside the vault.

Local evidence is listed in [[Guides/AgenticOS Setup Record|the setup record]], including the AgenticOS user guide and execution inventory and override source files.

Use [[Research/Research Index]] for indexed evidence and [[Guides/Agentic Editorial System]] for editorial ownership. Use [[Studio/Read-only Studio Verification]] for Studio contract verification.
