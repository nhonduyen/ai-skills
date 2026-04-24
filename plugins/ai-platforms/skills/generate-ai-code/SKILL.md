---
name: generate-ai-code
description: "Generates production-ready AI integration code for Claude/Anthropic, OpenAI, Google Gemini, LangChain, Semantic Kernel, and GitHub Copilot. Covers chat completion, streaming, tool/function calling, RAG pipelines, embeddings, and provider-agnostic abstractions. Use when the user asks to add any AI feature to their application. Trigger when user says 'generate code to call OpenAI', 'add Claude to my app', 'implement RAG', 'add tool calling', 'stream AI responses', or asks to scaffold any AI integration."
---

# Generate AI Integration Code

This skill generates production-ready AI integration code for any supported provider, following cross-platform best practices: provider abstraction, error handling, streaming, tool use, and cost management.

## Workflow

### Step 1: Identify what to generate

| Output | When to use |
|---|---|
| **Provider abstraction layer** | First step for any new AI feature — abstract the provider behind an interface |
| **Chat completion** | Basic single-turn or multi-turn conversation |
| **Streaming response** | User-facing chat (never wait for full completion) |
| **Tool / function calling** | Let the model invoke app functions (search, calculate, fetch data) |
| **Embeddings + vector search** | Semantic search, similarity, RAG retrieval step |
| **RAG pipeline** | Full retrieval-augmented generation: ingest → embed → retrieve → generate |
| **Structured output** | Parse AI response into a typed schema |
| **Multi-provider fallback** | Failover between providers transparently |

### Step 2: Gather requirements

Ask only what is missing.

- **Provider** — which AI platform? (Claude, OpenAI, Gemini, LangChain, Semantic Kernel, Azure OpenAI)
- **Language / runtime** — TypeScript, Python, C#, etc.
- **Task type** — chat, summarize, classify, extract, generate, search
- **Streaming needed?** — yes for user-facing, no for background jobs
- **Tools needed?** — which functions should the model be able to call?
- **Context size** — small (single prompt) or large (documents, history)?

### Step 3: Load templates

Pick the matching template from [references/templates/](references/templates/):

| Need | Template |
|---|---|
| Abstract interface first | [references/templates/provider-abstraction.md](references/templates/provider-abstraction.md) |
| Basic chat (any provider) | [references/templates/chat-completion.md](references/templates/chat-completion.md) |
| Streaming responses | [references/templates/streaming.md](references/templates/streaming.md) |
| Tool / function calling | [references/templates/tool-use.md](references/templates/tool-use.md) |
| RAG pipeline | [references/templates/rag-pipeline.md](references/templates/rag-pipeline.md) |
| Structured output / JSON mode | [references/templates/structured-output.md](references/templates/structured-output.md) |

Also read the provider guide from [../get-ai-coding-guide/references/provider-guides/](../get-ai-coding-guide/references/provider-guides/).

### Step 4: Generate the scaffold

Output:
1. **The generated code** — complete, typed, production-ready
2. **Required packages** — install commands
3. **Environment variables needed** — what to add to `.env`
4. **Integration steps** — how to wire into the existing app

### Step 5: Checklist before outputting

- [ ] Provider accessed via interface, not directly in business logic
- [ ] API key from environment variable — never a string literal
- [ ] Model version pinned (e.g. `claude-sonnet-4-6`, `gpt-4o-2024-11-20`)
- [ ] `maxTokens` / `max_tokens` set explicitly
- [ ] Error handling covers: rate limit (429), timeout, network failure — with retry
- [ ] Streaming used for user-facing output
- [ ] Cancellation signal propagated
- [ ] Tool schemas validated against actual function signatures
- [ ] Response validated / parsed before use
