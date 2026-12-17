# MCP Setup – Proof of Learning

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

`RecursiveCharacterTextSplitter` splits text hierarchically, trying to preserve natural structure. It starts with larger boundaries and recursively falls back to smaller ones when a piece exceeds `chunk_size`. It then produces chunks according to the configured size and overlap.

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
