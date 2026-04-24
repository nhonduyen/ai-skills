---
name: get-ai-coding-guide
description: "Provides cross-platform AI integration guidelines for Claude/Anthropic, OpenAI, Google Gemini, LangChain, Semantic Kernel, and GitHub Copilot. Use when building any AI-powered feature, picking a provider, or asking about prompt engineering, tool use, RAG, streaming, cost management, or provider-agnostic abstraction. Trigger when user says 'how do I call the AI API', 'should I use OpenAI or Claude', 'how do I implement RAG', 'how do I use tool calling', 'how do I stream responses', or asks about any AI integration."
---

# Cross-Platform AI Integration Guide

This skill provides coding guidelines for integrating AI capabilities into applications, covering multiple providers with a focus on abstraction, correctness, cost efficiency, and testability.

## Workflow

### Step 1: Identify the provider and concern

| Provider | Language / Runtime | When to use |
|---|---|---|
| **Anthropic / Claude** | Any (REST), JS/TS SDK, Python SDK | Long context, extended thinking, prompt caching, code/analysis tasks |
| **OpenAI** | Any (REST), JS/TS SDK, Python SDK | GPT-4o, embeddings, DALL-E, Assistants API, Realtime API |
| **Google Gemini** | Any (REST), JS/TS SDK, Python SDK | Multimodal (vision/audio/video), long context (1M tokens), Google ecosystem |
| **LangChain** | JS/TS, Python | Chain orchestration, agents, RAG pipelines, provider-agnostic apps |
| **Semantic Kernel** | .NET (C#), Python | .NET enterprise apps, AI plugins, planners, Microsoft ecosystem |
| **GitHub Copilot / Azure OpenAI** | Any | Enterprise Azure-hosted models, corporate compliance, Copilot extensions |

| Concern | Reference to load |
|---|---|
| Cross-platform patterns, abstraction, cost | [references/general-guidelines.md](references/general-guidelines.md) |
| Anthropic / Claude | [references/provider-guides/anthropic-claude.md](references/provider-guides/anthropic-claude.md) |
| OpenAI | [references/provider-guides/openai.md](references/provider-guides/openai.md) |
| Google Gemini | [references/provider-guides/google-gemini.md](references/provider-guides/google-gemini.md) |
| LangChain | [references/provider-guides/langchain.md](references/provider-guides/langchain.md) |
| Semantic Kernel | [references/provider-guides/semantic-kernel.md](references/provider-guides/semantic-kernel.md) |

### Step 2: Load relevant guidelines

Always read [references/general-guidelines.md](references/general-guidelines.md) first — it covers cross-platform abstractions, error handling, cost management, and testing that apply regardless of provider.

Then load the provider-specific guide for the platform(s) in use.

### Step 3: Apply and explain

1. Surface only rules relevant to the current task
2. Show concrete code examples in the language the user is working in
3. When multiple providers could solve the problem, explain the trade-offs
4. Flag cost or latency implications of the approach

### Step 4: Checklist before writing any AI integration code

**Cross-platform**
- [ ] AI provider is accessed through an abstraction interface — not called directly in business logic
- [ ] API keys loaded from environment variables / secrets — never hardcoded
- [ ] Errors handled with retry + exponential backoff for rate limits and transient failures
- [ ] Streaming used for user-facing responses (not waiting for full completion)
- [ ] Token/cost implications considered — prompt caching enabled where supported
- [ ] `CancellationToken` / `AbortController` propagated for user-cancellable requests
- [ ] AI responses validated before trusting — structured output or schema validation applied
- [ ] Sensitive data redacted from prompts and logs

**Provider-specific**
- [ ] Model pinned to a specific version (not `latest`) to prevent silent behavior changes
- [ ] Max tokens set explicitly to prevent runaway costs
- [ ] System prompt separated from user prompt correctly
- [ ] Tool/function schemas are accurate and minimal (only fields the model needs)
