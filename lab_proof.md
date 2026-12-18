# LAB | Setting Up MCP in Codex and Claude Code

## 1. Objective

The objective of this lab was to configure and test the Model Context Protocol (MCP) using the official LangChain documentation MCP server.

The goal was to connect AI assistants to external documentation, retrieve information through MCP tools, and verify that the final answers were supported by identifiable sources.

## 2. Setup and Configuration

**Environment:**
- VS Code
- Codex
- Claude Free (web interface)
- LangChain Documentation MCP server

**MCP server endpoint:**

`https://docs.langchain.com/mcp`

### Codex configuration

The LangChain documentation server was added to the Codex configuration file:

`~/.codex/config.toml`

The server was named `langchain-docs`.

The connection was successfully established and the server appeared as available in Codex.

### Claude configuration

The LangChain documentation MCP server was also added as a custom connector in Claude's web interface.

The connector appeared as **Docs by LangChain** and was successfully connected.

## 3. Testing MCP in Codex

I used the LangChain documentation MCP server to retrieve official documentation about LangChain agents and tools.

**Test query:**

"Using the LangChain documentation MCP server, find the official documentation explaining what a LangChain agent is and how it uses tools. Summarise the key points and identify the documentation source you retrieved."

Codex successfully accessed the LangChain documentation through MCP and retrieved relevant information.

The retrieved documentation included:
- What a LangChain agent is.
- How agents use tools.
- How the model interacts with tools in a loop.
- The relationship between the model, tools, observations and final results.

## 4. Testing MCP in Claude

The same question was submitted to Claude using the connected Docs by LangChain MCP connector.

Claude requested permission to access the connector. After granting permission, the MCP tool was invoked and Claude returned an answer based on the retrieved documentation.

This provided an opportunity to compare two AI assistants using the same MCP server and the same query.

## 5. Retrieved Evidence and Verification

The following screenshots document the configuration and tests.

**Codex evidence:**

- `01_codex_mcp_connected.png` – Shows the LangChain MCP server connected in Codex.
- `02_codex_question_and_tool_call.png` – Shows the question submitted and the MCP tool call.
- `03_1.codex_retrieved_source.png` – Shows retrieved documentation evidence.
- `03_2.codex_retrieved_source.png` – Shows additional retrieved documentation evidence.
- `04_docs_page_verification.png` – Shows the official LangChain Agents documentation page.

**Claude evidence:**

- `05_claude_mcp_tool_call.png` – Shows Claude requesting permission and using the LangChain MCP connector.
- `06_claude_answer_and_source.png` – Shows Claude's final answer and identified documentation source.

**Official documentation source:**

https://docs.langchain.com/oss/python/langchain/agents

The retrieved information was checked against the official LangChain documentation.

## 6. Comparison: Codex and Claude

Both assistants were tested using the same question and the same LangChain documentation MCP server.

The main observations were:

- Both assistants successfully connected to the LangChain documentation MCP server.
- Both were able to invoke the MCP connector to retrieve documentation.
- Both returned information about LangChain agents and their use of tools.
- The tool interaction and permission process differed between the two interfaces.
- Both tests provided identifiable documentation evidence that could be checked against the official source.

**Important distinction:** The Codex integration was tested in the VS Code environment. The Claude integration was tested using Claude's web interface, not Claude Code.

## 7. Failure or Limitation

The main limitation was access to Claude Code.

Claude Code requires a paid subscription or API billing. Therefore, the Claude Code integration in VS Code could not be completed using the available free access.

As an alternative, Claude's free web interface supported a custom MCP connector, allowing the LangChain documentation server to be connected and tested.

However, this does not demonstrate a completed Claude Code integration.

Another potential grounding risk is that an AI assistant may generate a plausible answer using its existing knowledge without actually retrieving the requested documentation. Inspecting the MCP tool call and retrieved content helps identify this problem.

## 8. Workflow (Pseudocode)

**INPUT:**

Official LangChain documentation, the MCP server endpoint, and a user query about LangChain agents and tools.

**DECIDE:**

Use the MCP retrieval/tool path through Codex and Claude to access the official LangChain documentation.

**BUILD:**

Configure the LangChain documentation MCP server in both environments, submit the same query, execute the MCP tool calls, and capture the retrieved content and final responses.

**VERIFY:**

Inspect the MCP tool calls and retrieved documentation. Compare the information in the final answers with the official LangChain Agents documentation.

**EXPLAIN:**

A possible grounding risk is that an assistant may generate a plausible answer from its existing knowledge without actually retrieving the relevant source. Inspecting the tool call and retrieved content helps identify this problem.

## 9. Conclusion

This exercise demonstrated how MCP allows AI assistants to connect to external documentation and retrieve information through a standardised protocol.

Both Codex and Claude's web interface successfully connected to the LangChain documentation MCP server and were tested using the same question.

The screenshots provide evidence of the configurations, tool interactions and retrieved documentation.

Although Claude Code itself was not tested because of the access limitation, the alternative Claude web interface allowed the MCP integration to be evaluated successfully.