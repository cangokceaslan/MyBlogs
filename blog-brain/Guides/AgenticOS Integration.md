# AgenticOS Integration

**MyBlogs** is the Workspace. **Blog Brain** is its external read-only Second Brain at `MyBlogs/blog-brain`. The installed AgenticOS 0.2.0 displayed the Brain as **Ready**, showed the Workspace membership, and indexed the ten notes present during initial registration. The app's graph detects vault notes independently of a workflow. Workspace membership grants knowledge access. A writable output folder requires its own Source registration.

The public-facing local MCP endpoint connects authorized clients to AgenticOS on loopback. The protected Codex execution path in the inspected AgenticOS source separately expects `agenticos_execution` as its only active MCP server. Use the existing Studio read-only tools from the Codex context that already exposes them, then record sanitized evidence in the vault using [[Studio/Read-only Studio Verification]]. A future AgenticOS workflow can read those notes through its assigned Brain. Studio MCP pairing and workflow runs were outside this setup.

For a future workflow, bind the Workspace and Brain explicitly, configure inputs for reader question, language, version, and optional article path, then review the expected result. Start with conversation output when execution is authorized. File output requires an explicitly selected writable Source. Keep credentials and runtime configuration outside the vault.

Local evidence is listed in [[Rehber/AgenticOS Kurulumu|the original Turkish setup record]], including the AgenticOS user guide and execution inventory and override source files.
