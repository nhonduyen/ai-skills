# Anthropic / Claude Integration Guide

## Setup

```bash
npm install @anthropic-ai/sdk          # TypeScript/JS
pip install anthropic                   # Python
```

```typescript
// TypeScript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});
```

```python
# Python
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
```

---

## Models (pin to a specific version)

| Model | ID | Best for |
|---|---|---|
| Claude Opus 4.7 | `claude-opus-4-7` | Most capable — complex reasoning, research |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Best balance — coding, analysis, production default |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fastest/cheapest — classification, simple tasks |

---

## Basic Chat Completion

```typescript
const message = await client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  system: 'You are a helpful assistant.',
  messages: [{ role: 'user', content: 'Explain recursion.' }],
});

console.log(message.content[0].type === 'text' ? message.content[0].text : '');
```

```python
message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system="You are a helpful assistant.",
    messages=[{"role": "user", "content": "Explain recursion."}],
)
print(message.content[0].text)
```

---

## Streaming

```typescript
const stream = client.messages.stream({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Write a story.' }],
});

for await (const event of stream) {
  if (
    event.type === 'content_block_delta' &&
    event.delta.type === 'text_delta'
  ) {
    process.stdout.write(event.delta.text);
  }
}
```

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a story."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

---

## Prompt Caching (reduce costs on repeated large prompts)

Cache stable, large sections (system prompts, documents, few-shot examples). Cached input tokens cost ~10% of normal. Cache TTL is 5 minutes (refreshed on each hit).

```typescript
const message = await client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  system: [
    {
      type: 'text',
      text: 'You are a legal document analyst.',
      // Mark stable system instructions for caching
      cache_control: { type: 'ephemeral' },
    },
  ],
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'text',
          // Cache the large document (stable across requests)
          text: largeLegalDocument,
          cache_control: { type: 'ephemeral' },
        },
        {
          type: 'text',
          text: 'Summarize the key obligations in section 3.',
          // User question — NOT cached (changes each request)
        },
      ],
    },
  ],
  betas: ['prompt-caching-2024-07-31'],
});

// Check cache hit
console.log(message.usage.cache_read_input_tokens);  // > 0 means cache hit
console.log(message.usage.cache_creation_input_tokens); // > 0 means cache miss (first call)
```

---

## Tool Use (Function Calling)

```typescript
const tools: Anthropic.Tool[] = [
  {
    name: 'get_weather',
    description: 'Get current weather for a city.',
    input_schema: {
      type: 'object',
      properties: {
        city: { type: 'string', description: 'City name' },
        unit: { type: 'string', enum: ['celsius', 'fahrenheit'] },
      },
      required: ['city'],
    },
  },
];

// Agentic loop
const messages: Anthropic.MessageParam[] = [
  { role: 'user', content: 'What is the weather in London?' },
];

while (true) {
  const response = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 1024,
    tools,
    messages,
  });

  if (response.stop_reason === 'end_turn') {
    const text = response.content.find(b => b.type === 'text');
    console.log(text?.text);
    break;
  }

  if (response.stop_reason === 'tool_use') {
    messages.push({ role: 'assistant', content: response.content });

    const toolResults: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type === 'tool_use') {
        const result = await executeTool(block.name, block.input);
        toolResults.push({
          type: 'tool_result',
          tool_use_id: block.id,
          content: JSON.stringify(result),
        });
      }
    }
    messages.push({ role: 'user', content: toolResults });
  }
}
```

---

## Extended Thinking (for complex reasoning)

```typescript
const response = await client.messages.create({
  model: 'claude-opus-4-7',         // Opus supports extended thinking
  max_tokens: 16000,
  thinking: {
    type: 'enabled',
    budget_tokens: 10000,           // thinking budget (internal chain-of-thought)
  },
  messages: [{ role: 'user', content: 'Solve this complex math problem...' }],
});

// Thinking blocks appear before text blocks
const thinking = response.content.filter(b => b.type === 'thinking');
const text = response.content.filter(b => b.type === 'text');
```

---

## Vision (Image Input)

```typescript
const response = await client.messages.create({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  messages: [
    {
      role: 'user',
      content: [
        {
          type: 'image',
          source: {
            type: 'base64',
            media_type: 'image/jpeg',
            data: imageBase64,
          },
        },
        { type: 'text', text: 'What is in this image?' },
      ],
    },
  ],
});
```

---

## Error Handling

```typescript
import Anthropic from '@anthropic-ai/sdk';

try {
  const response = await client.messages.create({ ... });
} catch (err) {
  if (err instanceof Anthropic.RateLimitError) {
    // 429 — back off and retry
  } else if (err instanceof Anthropic.APIStatusError) {
    // 4xx/5xx with details in err.status and err.message
  } else if (err instanceof Anthropic.APIConnectionError) {
    // Network failure
  }
}
```
