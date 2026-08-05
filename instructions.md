# Wire your IDE to the protocol era

> **How you'll submit this lab**
>
> This repo is your lab. Fork it, do the work described below in your fork, then open a pull
> request back into this repository. An AI reviewer will check your PR against `rubric.md` and
> leave feedback directly on the PR. See `README.md` for the full workflow.

## Learning Goal

You will build or evaluate one Context path and prove the answer is grounded in inspectable evidence.

## Working Context

This lab focuses on the chain between source material, tool behavior, and final answer.
You keep the system small enough to trace one query, one retrieval or tool step, and one final output.
The proof should show grounding, not just a successful response.

## Proof of Learning

Submit one `lab_proof.md` with the code or workflow, one query, retrieved or tool evidence, final output, and one failure or limitation.

## Pseudocode

```text
INPUT: source documents, tool result, or user query
DECIDE: retrieval, tool, agent, or guardrail path
BUILD: prepare source -> run path -> capture output
VERIFY: inspect evidence that supports the answer
EXPLAIN: identify one grounding risk or failure mode
```

## Prompt Discipline

Use AI for review, debugging, or critique. Do not ask it to produce the final artifact or final answer.

```text
Role: Retrieval or agent reviewer
Task: Review my plan for grounding and verification.
Inputs: source material, query, tool path, and proof evidence.
Constraints: Do not produce the final answer. Identify weak grounding and missing traces.
Output format: three grounding risks, two trace checks, and one simplification.
Verification: Name the evidence that ties the answer to the source.
```

## Build

This lab gives you practical experience with Model Context Protocol. You will apply the related lesson ideas in a hands-on workflow, produce evidence of your results, and connect the work to a realistic AI consulting or automation task.

> **New concept: Model Context Protocol**
> Model Context Protocol is a standard way for AI tools to connect to external tools, resources, and services.


## [LAB] LAB | MCP Setup in Codex and Claude Code (VS Code)

### Scenario
You are preparing your AI workflow for RAG and agent work in VS Code. In this lab, you will connect both Codex and Claude Code to the LangChain documentation MCP server, then validate that both assistants can use it.

### Lesson Alignment
- **This lab practices:** configuring and validating MCP integrations for coding assistants.
- **You will use concepts from today’s lesson:** MCP basics, server configuration, and tool validation.

### Prior Learning Context
By the end of this lab, students can:
- Configure MCP in Codex inside VS Code using official documentation.
- Configure MCP in Claude Code inside VS Code using official documentation.
- Verify that LangChain docs MCP is reachable and usable from both tools.

**Estimated Time:** 30-45 minutes

### Prerequisites
- VS Code installed.
- Codex and Claude Code available in VS Code.
- Access to settings files in VS Code.

### Resources
- Codex MCP docs: [Model Context Protocol: Codex](https://developers.openai.com/codex/mcp)
- Claude Code MCP docs: [MCP in Claude Code](https://code.claude.com/docs/en/mcp)
- LangChain docs MCP page: [Use docs programmatically](https://docs.langchain.com/use-these-docs)
- LangChain MCP endpoint: `https://docs.langchain.com/mcp`

---

## Instructions

Inside VS Code:
1. Open Codex MCP settings.
2. Add the LangChain server endpoint: `https://docs.langchain.com/mcp`.
3. Save settings and refresh/reload if prompted.

Verify: the `langchain-docs` (or equivalent named) server appears as active/available in Codex MCP settings.

---

##  Checkpoints

### 1) Recognize
- Open the three official docs above.
- Identify where each doc explains server configuration and validation steps in editor settings (which one is appliable to you?)

### 2) Apply
- Follow the official Codex guide to configure LangChain MCP in VS Code.
- Follow the official Claude Code guide to configure LangChain MCP in VS Code.

### 3) Integrate
- In Codex, ask one LangChain documentation question using MCP.
- In Claude Code, ask the same question using MCP.
- Compare response quality in 3-5 bullet points.

### 4) Verify
- Capture proof that both clients show LangChain MCP configured (settings panel or extension status view screenshot).
- Write a short explanation (3-5 sentences) of why your setup is correct.

### 5) Stretch (optional)
- Add one more MCP server from official docs and validate it in one client.

---

## Core Tasks
1. Configure LangChain MCP in Codex by following the official Codex MCP docs.
2. Configure LangChain MCP in Claude Code by following the official Claude Code MCP docs.
3. Validate connectivity in both tools with one documentation query each.
4. Record evidence and short notes in your repo.

## Verify

The reviewer can trace one answer back to retrieved content, tool output, or guardrail evidence.

## Explain

Where could the system produce a plausible but unsupported answer?

## Submission Sanity Check

Before you submit:
- Keep only files for this lab.
- Name files clearly.
- Remove secrets, API keys, tokens, and unrelated data.
- Make `lab_proof.md` the entry point for the reviewer.

## Optional Stretch

- Add one targeted improvement: better chunking, reranking, a guardrail, a trace view, or a failure-case test.
- Create a small demo UI with vibecoding only if it helps inspect sources and answers. Deploy only if it can run safely without exposed secrets.
