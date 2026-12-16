# MCP LangChain Validation Lab Proof

## Setup & Isolation
- Created the lab folder containing `lab_proof.md` and the `output/` subfolder, with no `.env` file and no API keys or tokens anywhere in the directory.
- Configured `docs-langchain` (`https://docs.langchain.com/mcp`, HTTP transport) in a project-local `.mcp.json` file without modifying unrelated projects or creating a new Python environment.
- Saved validation screenshots inside the `output/` subfolder.

## Side-by-Side Query & Tool Behavior
- **Prompt:** `Using the LangChain docs MCP server, how do I connect MultiServerMCPClient to a remote HTTP MCP server?`
- **Claude Code:** Queried the `docs-langchain` MCP server and returned Python and TypeScript `MultiServerMCPClient` examples (`streamable_http` / `http`, `get_tools()` / `getTools()`), references to `docs.langchain.com` pages, and a note on `MCPAdapter` and legacy `sse`.
- **Codex:** Queried LangChain MCP documentation and returned a Python `MultiServerMCPClient` example using `"transport": "streamable_http"`, optional `headers`, `await client.get_tools()`, a LangSmith MCP example, and a note to use `"sse"` only for legacy SSE servers.

## Response Quality Comparison
- **Source grounding:** Claude Code explicitly surfaced its docs-langchain MCP query and cited specific docs.langchain.com pages, while Codex returned a clean answer grounded in LangChain MCP client docs without listing individual page URLs.
- **Language and API coverage:** Claude Code showed both Python and TypeScript examples (MultiServerMCPClient with get_tools() / getTools() and streamable_http / http) plus a note on MCPAdapter, whereas Codex focused on a concise Python MultiServerMCPClient flow.
- **Practicality and clarity:** Codex gave a short, copy-ready Python snippet with optional headers and a LangSmith example, while Claude Code gave broader context across docs pages and APIs that takes a little more scanning.
- **Caveats and accuracy:** Both correctly noted that sse is only for legacy SSE endpoints, though snippets can mix "streamable_http" and "http" or show placeholder/versioned model strings that should be checked against your installed SDK.

## Verify
- **Screenshots:** Saved Claude Code (`/mcp` connected view and tool/config output) and Codex (MCP configuration/status and side-by-side output) screenshots in `output/`.
- **Why this setup is correct:** The `docs-langchain` server (`https://docs.langchain.com/mcp`) is configured with HTTP transport in a project-local `.mcp.json` file at the root of the lab folder. Keeping the configuration project-scoped avoids altering unrelated projects or global settings while still letting Claude Code and Codex query official LangChain documentation. Running `/mcp` in Claude Code confirmed `docs-langchain` is connected before sending the comparison prompt. Finally, keeping the folder free of `.env` files and API keys preserves clean isolation for the lab submission.

## Verification & Unsupported-Answer Risk
- **Verification:** Cross-checked the returned `MultiServerMCPClient` pattern, `get_tools()` usage, and `sse`-for-legacy-only rule against the week-3 notebook and the `docs.langchain.com` references returned.
- **Unsupported-answer risk:** Docs snippets may show different transport string conventions (`"streamable_http"` vs. `"http"`), newer alternative classes (`MCPAdapter`), or example/versioned model strings that must be verified against the target SDK version and official docs before production use.
