# Template: Streaming Responses (All Platforms)

Always stream user-facing AI responses. Never make users wait for the full completion.

---

## React + Any Provider (TypeScript)

```typescript
// Hook to stream AI responses into a React component
import { useState, useCallback, useRef } from 'react';

interface UseAiStreamResult {
  text: string;
  isStreaming: boolean;
  error: string | null;
  stream: (prompt: string) => Promise<void>;
  cancel: () => void;
}

export const useAiStream = (systemPrompt?: string): UseAiStreamResult => {
  const [text, setText] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const abortRef = useRef<AbortController | null>(null);

  const stream = useCallback(async (prompt: string) => {
    abortRef.current?.abort();
    abortRef.current = new AbortController();

    setText('');
    setError(null);
    setIsStreaming(true);

    try {
      // Call your backend streaming endpoint — never expose API keys to the browser
      const response = await fetch('/api/ai/stream', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt, systemPrompt }),
        signal: abortRef.current.signal,
      });

      if (!response.ok) throw new Error(`Server error: ${response.status}`);
      if (!response.body) throw new Error('No response body');

      const reader = response.body.getReader();
      const decoder = new TextDecoder();

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        setText(prev => prev + decoder.decode(value, { stream: true }));
      }
    } catch (err) {
      if ((err as Error).name !== 'AbortError') {
        setError((err as Error).message);
      }
    } finally {
      setIsStreaming(false);
    }
  }, [systemPrompt]);

  const cancel = useCallback(() => {
    abortRef.current?.abort();
    setIsStreaming(false);
  }, []);

  return { text, isStreaming, error, stream, cancel };
};

// Component usage
const AiChat = () => {
  const { text, isStreaming, error, stream, cancel } = useAiStream('You are a helpful assistant.');
  const [input, setInput] = useState('');

  return (
    <div>
      <textarea value={input} onChange={e => setInput(e.target.value)} />
      <button onClick={() => stream(input)} disabled={isStreaming}>Send</button>
      {isStreaming && <button onClick={cancel}>Stop</button>}
      <div>{text}</div>
      {error && <p style={{ color: 'red' }}>{error}</p>}
    </div>
  );
};
```

---

## Backend SSE Streaming Endpoint (Express / Node.js)

```typescript
// Express route — streams AI response as Server-Sent Events
import express from 'express';
import Anthropic from '@anthropic-ai/sdk';

const router = express.Router();
const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

router.post('/api/ai/stream', async (req, res) => {
  const { prompt, systemPrompt } = req.body as { prompt: string; systemPrompt?: string };

  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  res.setHeader('Transfer-Encoding', 'chunked');
  res.setHeader('X-Accel-Buffering', 'no'); // disable nginx buffering

  try {
    const stream = client.messages.stream({
      model: 'claude-sonnet-4-6',
      max_tokens: 2048,
      system: systemPrompt,
      messages: [{ role: 'user', content: prompt }],
    });

    for await (const event of stream) {
      if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
        res.write(event.delta.text);
      }
    }

    res.end();
  } catch (err) {
    if (!res.headersSent) {
      res.status(500).json({ error: (err as Error).message });
    } else {
      res.end();
    }
  }
});
```

---

## ASP.NET Core Streaming Endpoint (C#)

```csharp
// Controller action — streams AI tokens as plain text chunks
[HttpPost("stream")]
public async Task StreamAsync(
    [FromBody] StreamRequest request,
    CancellationToken cancellationToken)
{
    Response.ContentType = "text/plain; charset=utf-8";
    Response.Headers["X-Accel-Buffering"] = "no";

    await foreach (var token in _aiClient.StreamAsync(
        new ChatRequest(
            Messages: [new ChatMessage("user", request.Prompt)],
            SystemPrompt: request.SystemPrompt,
            MaxTokens: 2048
        ),
        cancellationToken))
    {
        await Response.WriteAsync(token, cancellationToken);
        await Response.Body.FlushAsync(cancellationToken);
    }
}
```

---

## Anthropic Streaming (TypeScript — direct)

```typescript
const stream = client.messages.stream({
  model: 'claude-sonnet-4-6',
  max_tokens: 1024,
  messages: [{ role: 'user', content: prompt }],
});

for await (const event of stream) {
  if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
    process.stdout.write(event.delta.text);
  }
}

// Final message with usage stats
const finalMessage = await stream.finalMessage();
console.log('\nTokens:', finalMessage.usage);
```

---

## OpenAI Streaming (TypeScript — direct)

```typescript
const stream = await client.chat.completions.create({
  model: 'gpt-4o-2024-11-20',
  max_tokens: 1024,
  stream: true,
  stream_options: { include_usage: true }, // get token counts at end
  messages: [{ role: 'user', content: prompt }],
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? '');
  if (chunk.usage) console.log('\nTokens:', chunk.usage);
}
```

---

## Gemini Streaming (TypeScript — direct)

```typescript
const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash' });
const result = await model.generateContentStream(prompt);

for await (const chunk of result.stream) {
  process.stdout.write(chunk.text());
}

const finalResponse = await result.response;
console.log('\nTokens:', finalResponse.usageMetadata);
```

---

## LangChain Streaming (TypeScript)

```typescript
const stream = await chain.stream({ question: prompt });

for await (const chunk of stream) {
  process.stdout.write(chunk);
}
```

---

## Semantic Kernel Streaming (C#)

```csharp
await foreach (var chunk in chatService.GetStreamingChatMessageContentsAsync(
    history,
    cancellationToken: cancellationToken))
{
    Console.Write(chunk.Content);
    await Response.Body.FlushAsync(cancellationToken); // flush for HTTP streaming
}
```
