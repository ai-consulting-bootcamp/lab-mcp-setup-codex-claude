# MCP Setup – Proof of Learning

### Prerequisites
- VS Code installed and opened
- Codex available in VS Code
- Access to settings files confirmed

### Recognize Checkpoint

I reviewed the official documentation listed in the lab:

- Codex MCP documentation: https://developers.openai.com/codex/mcp
- Claude Code MCP documentation: https://code.claude.com/docs/en/mcp
- LangChain MCP documentation: https://docs.langchain.com/use-these-docs

For this submission, the applicable setup path was Codex in VS Code. The Codex documentation explains how to access MCP settings and add a server endpoint. The LangChain documentation identifies the endpoint used:

`https://docs.langchain.com/mcp`

The Claude Code documentation was not used because the instructor confirmed that Claude Code was not required for this lab.

## 1. Setup and Workflow
![Codex MCP configuration](codex_mcp_setup.png)

The LangChain MCP server was used to search the Docs by LangChain knowledge base.

- Client: Codex extension in VS Code.
- Configuration method: Codex MCP settings.
- Transport: Streamable HTTP.
- Endpoint: https://docs.langchain.com/mcp
- Status: Enabled.

Workflow:

1. Search the LangChain documentation for `RecursiveCharacterTextSplitter`.
2. Retrieve evidence about its recursive behavior and separator hierarchy.
3. Compare the retrieved evidence with the proposed explanation.
4. Record grounding risks and verification requirements.

MCP tool used:

`mcp__langchain__search_docs_by_lang_chain`

## 2. User Query
I used the following query to verify my langchain MCP is configured.

Explain how `RecursiveCharacterTextSplitter` works and identify its default separators. Include retrieved evidence and the source URL.

## 3. MCP Tool Evidence


The LangChain MCP server returned the following relevant evidence:

> “It splits on a descending list of separators (paragraphs, then sentences, then words), which keeps semantically related text together whenever it fits within the target size.”

The integration documentation also states that the splitter:

> “attempts to keep larger units (e.g., paragraphs) intact”

and, when a unit exceeds the chunk size, moves to the next level and continues down to the word level if necessary.

Retrieved source URLs:

- https://docs.langchain.com/oss/python/langchain/chunking#start-with-recursive-character-splitting
- https://docs.langchain.com/oss/python/integrations/splitters/index#text-structure-based
- https://reference.langchain.com/python/langchain-text-splitters/character/RecursiveCharacterTextSplitter

## 4. Final Output
Retrieved evidence:
“What the MCP tool returned.”


`RecursiveCharacterTextSplitter` splits text hierarchically, trying to preserve natural structure. It starts with larger boundaries and recursively falls back to smaller ones when a piece exceeds `chunk_size`. It then produces chunks according to the configured size and overlap.

My conclusion: `RecursiveCharacterTextSplitter preserves larger textsections where posssible and tries to do smaller sections when a chunk is greater than the target size

### Implementtion detail requiring verification.

The commonly documented default separator list is:

```python
["\n\n", "\n", " ", ""]
```

These represent paragraph breaks, line breaks, spaces, and finally individual characters as the fallback.

## 5. Verification

- The MCP evidence directly supports the descending, recursive splitting strategy.
- The MCP evidence directly supports preserving larger units when they fit within the target size.
- The literal separator list should be verified against the implementation or API reference because the MCP search excerpts did not display the list itself.
- The source URLs above provide the trace from the explanation back to LangChain documentation.

## 6. Grounding Risks and Limitations

1. The exact list `["\n\n", "\n", " ", ""]` was not shown in the retrieved MCP excerpts; it requires an additional implementation-level verification.
2. The documentation describes a conceptual progression including sentences, while the listed character separators do not explicitly include sentence punctuation.
3. Claims about the detailed merge algorithm and overlap behavior were not fully present in the retrieved excerpts and should not be treated as directly proven by those excerpts alone.

## 7. Optional Stretch – Grounding Guardrail

### Identified Problem

The first response stated an exact default separator list even though the retrieved MCP excerpts described the hierarchy conceptually and did not display the literal list. This could produce a plausible but insufficiently grounded answer.

### Guardrail Prompt

```text
Use only information retrieved through the LangChain MCP server.
For every factual claim, provide a supporting excerpt and source URL.
Do not supplement retrieved information with prior knowledge.
If evidence is missing, write: "Insufficient retrieved evidence."
Clearly distinguish supported claims from unverified claims.
```

### Improved Output

The MCP evidence says that RecursiveCharacterTextSplitter first tries to split text at large boundaries, such as paragraphs. If a section is too large, it splits it into smaller sections. This helps keep related text together when possible.

Source URLs:

- https://docs.langchain.com/oss/python/integrations/splitters/index#text-structure-based
- https://docs.langchain.com/oss/python/langchain/chunking#start-with-recursive-character-splitting

For the literal default separator list: **Insufficient retrieved evidence.** The MCP excerpts did not display the exact list.

### Before and After Comparison

**Before:** The answer gave `['\\n\\n', '\\n', ' ', '']` as the default list without direct supporting evidence from the retrieved excerpts.

**After:** The answer reports only the recursive hierarchy supported by MCP and explicitly labels the exact separator list as unsupported by the retrieved evidence.

### Remaining Limitation

The guardrail prevents unsupported claims, but the current MCP search results still do not provide the literal default separator list. An implementation-level source would be needed to verify that detail.

This matters because the lab’s goal is to prove that the final answer is traceable to inspectable MCP evidence, not just plausible from prior LLM knowledge.
