# AI Integration Code Review Checklist

---

## Security

- [ ] API keys are loaded from environment variables — no hardcoded keys, no keys in config files committed to git
- [ ] API keys are never sent to the browser/client — all AI calls go through a backend endpoint
- [ ] User input is not directly interpolated into system prompts (prompt injection risk)
- [ ] User-supplied documents or data in prompts are clearly delimited (wrapped in XML tags or similar) so the model treats them as data, not instructions
- [ ] Sensitive PII is not logged — AI request/response logging strips personal data
- [ ] AI responses containing user-controlled content are not rendered as raw HTML (XSS via AI output)
- [ ] Authorization enforced on AI endpoints — anonymous users cannot call AI features directly
- [ ] Azure content filters / provider safety settings not disabled without justification

## Cost & Efficiency

- [ ] Model is pinned to a specific version — not `latest` or `gpt-4` (which changes silently)
- [ ] `max_tokens` / `maxOutputTokens` set explicitly — no unbounded completions
- [ ] The right model tier used for the task: cheapest model that meets quality bar (Haiku/Flash/mini for simple tasks, Sonnet/4o for complex)
- [ ] Prompt caching used for large stable prompts (Anthropic `cache_control`, OpenAI automatic, Gemini `caches.create`)
- [ ] Token usage logged per request for cost tracking and alerting
- [ ] Identical requests not re-hitting the API — application-level caching (LangChain `LLMCache`, Redis, etc.) where applicable
- [ ] Streaming used for user-facing responses (not full-completion blocking calls)
- [ ] Embeddings model is `text-embedding-3-small` (not `text-embedding-ada-002`) unless large model quality is required

## Error Handling

- [ ] Rate limit errors (429) handled with exponential backoff and retry
- [ ] Transient server errors (5xx) retried — not surfaced directly to users
- [ ] Timeout set on AI calls — not relying on provider's default indefinite wait
- [ ] Network errors handled — `APIConnectionError`, `ECONNREFUSED`, etc.
- [ ] Error messages shown to users do not expose raw provider error details (which may leak model info or prompt content)
- [ ] Azure content filter errors (content_filter code) handled distinctly — not retried, request is rejected

## Abstraction & Testability

- [ ] AI provider SDK called through an application-defined interface (`IAiChatClient`, `AiChatClient`) — not directly in business logic
- [ ] No `new AnthropicClient()` / `new OpenAI()` inside service/handler classes — injected via DI
- [ ] Unit tests mock the AI interface — no live API calls in unit test suite
- [ ] Integration tests that use real APIs are in a separate test project / marked with a trait/tag
- [ ] Swapping provider requires changing only the DI registration, not business logic

## Streaming

- [ ] User-facing text generation uses streaming — not `await completion` followed by display
- [ ] Streaming response is flushed incrementally — not buffered server-side before sending to client
- [ ] `AbortController` / `CancellationToken` propagated so user can cancel an in-progress stream
- [ ] Client handles stream errors mid-stream — not just happy path
- [ ] Server-side streaming endpoint sets correct headers (`Content-Type: text/plain`, `X-Accel-Buffering: no`)

## Prompt Quality

- [ ] System prompt and user message are clearly separated (not concatenated into one string)
- [ ] System prompt is concise and task-focused — not a wall of vague instructions
- [ ] Prompt does not ask for multiple unrelated tasks in a single request (split into separate calls)
- [ ] Few-shot examples (if used) cover edge cases and negative examples, not just happy path
- [ ] Temperature is appropriate: 0 for deterministic/extraction tasks, 0.3–0.7 for creative tasks
- [ ] Prompt does not include unnecessary boilerplate that wastes tokens
- [ ] Output format instructions are explicit (e.g., "Respond with ONLY valid JSON")

## Tool / Function Calling

- [ ] Tool schemas are minimal — only include parameters the model genuinely needs
- [ ] Tool descriptions are clear and unambiguous — model must understand when to call vs. not call
- [ ] Tool execution results validated before passing back to the model
- [ ] Agentic loops have a maximum turn limit (prevent infinite loops)
- [ ] Dangerous tools (delete, send email, mutate data) require explicit confirmation step before execution
- [ ] Tool errors returned as structured tool results — not thrown as exceptions that break the loop

## Output Handling

- [ ] AI output parsed and validated against a schema (Zod, Pydantic, System.Text.Json schema) before use
- [ ] Fallback behavior defined when AI returns unexpected format (retry, default value, user error)
- [ ] Hallucination risk addressed: AI-generated facts that matter are verified against a source or limited to RAG-grounded context
- [ ] Citations / sources returned to users when using RAG — not just the AI's answer
- [ ] AI-generated content marked as AI-generated where legally/ethically required

## RAG-Specific (if applicable)

- [ ] Chunk size and overlap tuned to the embedding model's optimal input length
- [ ] Retrieval uses cosine similarity threshold (not just top-K) — low-relevance chunks filtered out
- [ ] Retrieved context does not exceed the model's context window when combined with the prompt
- [ ] Prompt instructs the model to answer from context only — not from training knowledge
- [ ] Metadata (source, page, date) returned alongside the answer for traceability
- [ ] Ingestion pipeline idempotent — re-indexing the same document doesn't create duplicate chunks
