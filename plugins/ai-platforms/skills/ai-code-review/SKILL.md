---
name: ai-code-review
description: "Reviews AI integration code against cross-platform best practices: provider abstraction, error handling, cost management, security, streaming, and correctness. Works for Claude, OpenAI, Gemini, LangChain, Semantic Kernel, and GitHub Copilot integrations. Trigger when user says 'review my AI code', 'check my OpenAI integration', 'review this LangChain chain', 'is my prompt safe', 'am I handling errors correctly', or asks to review any AI feature."
---

# AI Integration Code Review

This skill reviews AI integration code against cross-platform best practices, identifying security issues, cost traps, missing error handling, poor abstractions, and prompt engineering problems.

## Workflow

### Step 1: Identify the provider(s) in scope

Detect which provider SDK(s) the code uses:
- `@anthropic-ai/sdk` / `import anthropic` → Anthropic/Claude
- `openai` / `from openai import` → OpenAI
- `@google/generative-ai` / `google.generativeai` → Gemini
- `langchain` → LangChain
- `Microsoft.SemanticKernel` → Semantic Kernel
- `@azure/openai` / Azure endpoint → Azure OpenAI / Copilot

### Step 2: Load checklists

Read [references/checklist.md](references/checklist.md) — organized by concern. Load the provider-specific section matching the detected provider(s).

### Step 3: Review by category

For each file or diff, check:
1. **Security** — API keys, prompt injection, data leakage
2. **Cost & efficiency** — model choice, token waste, missing caching
3. **Error handling** — rate limits, timeouts, retry logic
4. **Abstraction** — provider lock-in, testability
5. **Streaming** — user-facing calls that block instead of stream
6. **Prompt quality** — clarity, injection resistance, system/user separation
7. **Tool use** — schema accuracy, result validation
8. **Output handling** — parsing, validation, hallucination guard

### Step 4: Produce the report

```
## AI Code Review: `<scope>`

### Summary
<1-2 sentences: providers detected, overall impression>

### Files Reviewed
- [x] [src/services/aiService.ts](...)
- [x] [src/chains/ragChain.ts](...)

### Findings

#### Critical — <Short title>
- **File**: [aiService.ts:23](aiService.ts#L23)
- **Category**: Security
- **Issue**: <what's wrong and why it matters>
- **Fix**:
  ```typescript
  // corrected code
  ```

#### Warning — <Short title>
...

#### Suggestion — <Short title>
...

### Checklist Summary
| Category | Result |
|---|---|
| Security | 1 critical |
| Cost & Efficiency | 1 warning |
| Error Handling | Pass |
| Abstraction | 1 suggestion |
| Streaming | Pass |
| Prompt Quality | Pass |
| Tool Use | N/A |
| Output Handling | Pass |

### Verdict
<Approve / Approve with suggestions / Request changes>
```

### Severity levels

| Level | Meaning |
|---|---|
| **Critical** | Security vulnerability (key leak, prompt injection), data privacy breach, will cause production failure |
| **Warning** | Cost trap (wrong model, missing caching, unbounded tokens), missing retry, provider lock-in |
| **Suggestion** | Better prompt, cleaner abstraction, minor improvement |

### Important behaviors

- **Every finding needs a file and line number** — `[file.ts:42](file.ts#L42)`
- Be specific about *why* a prompt engineering choice is problematic — don't just say "bad prompt"
- Flag hidden cost traps explicitly with estimated token impact
- If the code is clean, say so — don't invent problems
