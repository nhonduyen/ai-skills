# OpenAI Integration Guide

## Setup

```bash
npm install openai          # TypeScript/JS
pip install openai          # Python
```

```typescript
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

```python
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
```

---

## Models (pin to a specific version)

| Model | ID | Best for |
|---|---|---|
| GPT-4o | `gpt-4o-2024-11-20` | Best balance — vision, code, analysis |
| GPT-4o mini | `gpt-4o-mini-2024-07-18` | Fast / cheap — classification, simple tasks |
| o1 | `o1-2024-12-17` | Advanced reasoning, math, hard coding |
| o1-mini | `o1-mini-2024-09-12` | Cheaper reasoning tasks |
| text-embedding-3-small | `text-embedding-3-small` | Embeddings (cost-efficient) |
| text-embedding-3-large | `text-embedding-3-large` | Embeddings (highest quality) |

---

## Basic Chat Completion

```typescript
const completion = await client.chat.completions.create({
  model: 'gpt-4o-2024-11-20',
  max_tokens: 1024,
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Explain recursion.' },
  ],
});

console.log(completion.choices[0].message.content);
```

```python
completion = client.chat.completions.create(
    model="gpt-4o-2024-11-20",
    max_tokens=1024,
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain recursion."},
    ],
)
print(completion.choices[0].message.content)
```

---

## Streaming

```typescript
const stream = await client.chat.completions.create({
  model: 'gpt-4o-2024-11-20',
  max_tokens: 1024,
  stream: true,
  messages: [{ role: 'user', content: 'Write a story.' }],
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? '');
}
```

```python
with client.chat.completions.create(
    model="gpt-4o-2024-11-20",
    max_tokens=1024,
    stream=True,
    messages=[{"role": "user", "content": "Write a story."}],
) as stream:
    for chunk in stream:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
```

---

## Prompt Caching (Automatic)

OpenAI automatically caches prompts longer than 1024 tokens. Cached prefix tokens are billed at 50%. No code changes needed — just ensure your stable prefix (system prompt + context) appears first and doesn't change between calls.

```typescript
// Cache-friendly structure — stable prefix first, variable content last
const messages = [
  { role: 'system', content: LARGE_STABLE_SYSTEM_PROMPT }, // cached automatically
  { role: 'user', content: variableUserQuestion },          // not cached
];
```

Check cache hits via `usage.prompt_tokens_details`:
```typescript
console.log(completion.usage?.prompt_tokens_details?.cached_tokens); // > 0 = cache hit
```

---

## Function Calling / Tool Use

```typescript
const tools: OpenAI.ChatCompletionTool[] = [
  {
    type: 'function',
    function: {
      name: 'get_weather',
      description: 'Get current weather for a city.',
      parameters: {
        type: 'object',
        properties: {
          city: { type: 'string' },
          unit: { type: 'string', enum: ['celsius', 'fahrenheit'] },
        },
        required: ['city'],
      },
    },
  },
];

const messages: OpenAI.ChatCompletionMessageParam[] = [
  { role: 'user', content: 'What is the weather in London?' },
];

// Agentic loop
while (true) {
  const response = await client.chat.completions.create({
    model: 'gpt-4o-2024-11-20',
    tools,
    messages,
  });

  const choice = response.choices[0];
  messages.push(choice.message);

  if (choice.finish_reason === 'stop') {
    console.log(choice.message.content);
    break;
  }

  if (choice.finish_reason === 'tool_calls') {
    for (const toolCall of choice.message.tool_calls ?? []) {
      const result = await executeTool(
        toolCall.function.name,
        JSON.parse(toolCall.function.arguments)
      );
      messages.push({
        role: 'tool',
        tool_call_id: toolCall.id,
        content: JSON.stringify(result),
      });
    }
  }
}
```

---

## Structured Output (JSON Schema enforcement)

```typescript
import { z } from 'zod';
import { zodResponseFormat } from 'openai/helpers/zod';

const SentimentSchema = z.object({
  label: z.enum(['positive', 'neutral', 'negative']),
  confidence: z.number(),
  reasoning: z.string(),
});

const completion = await client.beta.chat.completions.parse({
  model: 'gpt-4o-2024-11-20',
  messages: [{ role: 'user', content: `Analyze sentiment: "${text}"` }],
  response_format: zodResponseFormat(SentimentSchema, 'sentiment'),
});

const sentiment = completion.choices[0].message.parsed; // typed Sentiment
```

---

## Embeddings

```typescript
const response = await client.embeddings.create({
  model: 'text-embedding-3-small',
  input: 'The quick brown fox jumps over the lazy dog',
  encoding_format: 'float',
});

const vector = response.data[0].embedding; // number[]
```

---

## Vision

```typescript
const response = await client.chat.completions.create({
  model: 'gpt-4o-2024-11-20',
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What is in this image?' },
        {
          type: 'image_url',
          image_url: {
            url: `data:image/jpeg;base64,${imageBase64}`,
            detail: 'auto', // 'low' | 'high' | 'auto'
          },
        },
      ],
    },
  ],
});
```

---

## Error Handling

```typescript
import OpenAI from 'openai';

try {
  const response = await client.chat.completions.create({ ... });
} catch (err) {
  if (err instanceof OpenAI.RateLimitError) {
    // 429 — retry with backoff
  } else if (err instanceof OpenAI.APIStatusError) {
    // err.status, err.message
  } else if (err instanceof OpenAI.APIConnectionError) {
    // Network failure
  }
}
```
