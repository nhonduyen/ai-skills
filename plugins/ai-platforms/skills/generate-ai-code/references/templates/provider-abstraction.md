# Template: Provider Abstraction Layer

Always build this first. All AI calls in business logic go through this interface.

---

## TypeScript

```typescript
// src/ai/types.ts
export interface ChatMessage {
  role: 'system' | 'user' | 'assistant';
  content: string;
}

export interface ToolDefinition {
  name: string;
  description: string;
  parameters: Record<string, unknown>; // JSON Schema object
}

export interface ToolCall {
  id: string;
  name: string;
  arguments: Record<string, unknown>;
}

export interface ChatRequest {
  messages: ChatMessage[];
  systemPrompt?: string;
  maxTokens?: number;
  temperature?: number;
  tools?: ToolDefinition[];
  stream?: boolean;
}

export interface ChatResponse {
  content: string;
  inputTokens: number;
  outputTokens: number;
  stopReason: 'end_turn' | 'tool_use' | 'max_tokens' | 'stop';
  toolCalls?: ToolCall[];
  model: string;
}

export interface AiChatClient {
  chat(request: ChatRequest, signal?: AbortSignal): Promise<ChatResponse>;
  stream(request: ChatRequest, signal?: AbortSignal): AsyncIterable<string>;
}
```

```typescript
// src/ai/anthropic-client.ts
import Anthropic from '@anthropic-ai/sdk';
import type { AiChatClient, ChatRequest, ChatResponse } from './types';

export class AnthropicChatClient implements AiChatClient {
  private readonly client: Anthropic;
  private readonly model: string;

  constructor(model = 'claude-sonnet-4-6') {
    this.client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });
    this.model = model;
  }

  async chat(request: ChatRequest, signal?: AbortSignal): Promise<ChatResponse> {
    const response = await this.client.messages.create(
      {
        model: this.model,
        max_tokens: request.maxTokens ?? 1024,
        system: request.systemPrompt,
        messages: request.messages
          .filter(m => m.role !== 'system')
          .map(m => ({ role: m.role as 'user' | 'assistant', content: m.content })),
        temperature: request.temperature,
      },
      { signal }
    );

    const textBlock = response.content.find(b => b.type === 'text');
    return {
      content: textBlock?.type === 'text' ? textBlock.text : '',
      inputTokens: response.usage.input_tokens,
      outputTokens: response.usage.output_tokens,
      stopReason: response.stop_reason === 'end_turn' ? 'end_turn'
        : response.stop_reason === 'tool_use' ? 'tool_use' : 'max_tokens',
      model: response.model,
    };
  }

  async *stream(request: ChatRequest, signal?: AbortSignal): AsyncIterable<string> {
    const stream = this.client.messages.stream(
      {
        model: this.model,
        max_tokens: request.maxTokens ?? 1024,
        system: request.systemPrompt,
        messages: request.messages
          .filter(m => m.role !== 'system')
          .map(m => ({ role: m.role as 'user' | 'assistant', content: m.content })),
      },
      { signal }
    );

    for await (const event of stream) {
      if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
        yield event.delta.text;
      }
    }
  }
}
```

```typescript
// src/ai/openai-client.ts
import OpenAI from 'openai';
import type { AiChatClient, ChatRequest, ChatResponse } from './types';

export class OpenAIChatClient implements AiChatClient {
  private readonly client: OpenAI;
  private readonly model: string;

  constructor(model = 'gpt-4o-2024-11-20') {
    this.client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
    this.model = model;
  }

  async chat(request: ChatRequest, signal?: AbortSignal): Promise<ChatResponse> {
    const messages: OpenAI.ChatCompletionMessageParam[] = request.systemPrompt
      ? [{ role: 'system', content: request.systemPrompt }, ...request.messages]
      : request.messages;

    const response = await this.client.chat.completions.create(
      { model: this.model, max_tokens: request.maxTokens ?? 1024, messages },
      { signal }
    );

    return {
      content: response.choices[0].message.content ?? '',
      inputTokens: response.usage?.prompt_tokens ?? 0,
      outputTokens: response.usage?.completion_tokens ?? 0,
      stopReason: response.choices[0].finish_reason === 'tool_calls' ? 'tool_use' : 'end_turn',
      model: response.model,
    };
  }

  async *stream(request: ChatRequest, signal?: AbortSignal): AsyncIterable<string> {
    const messages: OpenAI.ChatCompletionMessageParam[] = request.systemPrompt
      ? [{ role: 'system', content: request.systemPrompt }, ...request.messages]
      : request.messages;

    const stream = await this.client.chat.completions.create(
      { model: this.model, max_tokens: request.maxTokens ?? 1024, stream: true, messages },
      { signal }
    );

    for await (const chunk of stream) {
      yield chunk.choices[0]?.delta?.content ?? '';
    }
  }
}
```

```typescript
// src/ai/index.ts — factory (swap provider via env var)
import type { AiChatClient } from './types';
import { AnthropicChatClient } from './anthropic-client';
import { OpenAIChatClient } from './openai-client';

export const createAiClient = (): AiChatClient => {
  const provider = process.env.AI_PROVIDER ?? 'anthropic';
  switch (provider) {
    case 'anthropic': return new AnthropicChatClient(process.env.AI_MODEL);
    case 'openai':    return new OpenAIChatClient(process.env.AI_MODEL);
    default: throw new Error(`Unknown AI provider: ${provider}`);
  }
};
```

---

## C# (.NET / Semantic Kernel)

```csharp
// Application/Interfaces/IAiChatClient.cs
public interface IAiChatClient
{
    Task<ChatResponse> ChatAsync(ChatRequest request, CancellationToken ct = default);
    IAsyncEnumerable<string> StreamAsync(ChatRequest request, CancellationToken ct = default);
}

public record ChatRequest(
    IReadOnlyList<ChatMessage> Messages,
    string? SystemPrompt = null,
    int MaxTokens = 1024,
    float Temperature = 0.7f,
    IReadOnlyList<ToolDefinition>? Tools = null
);

public record ChatResponse(
    string Content,
    int InputTokens,
    int OutputTokens,
    string StopReason,
    string Model
);

public record ChatMessage(string Role, string Content);
```

```csharp
// Infrastructure/Ai/SemanticKernelChatClient.cs
using Microsoft.SemanticKernel;
using Microsoft.SemanticKernel.ChatCompletion;

public class SemanticKernelChatClient(Kernel kernel) : IAiChatClient
{
    private readonly IChatCompletionService _chat =
        kernel.GetRequiredService<IChatCompletionService>();

    public async Task<ChatResponse> ChatAsync(ChatRequest request, CancellationToken ct = default)
    {
        var history = BuildHistory(request);
        var settings = new PromptExecutionSettings { ModelId = null }; // use kernel's default

        var result = await _chat.GetChatMessageContentAsync(history, settings, kernel, ct);

        return new ChatResponse(
            result.Content ?? string.Empty,
            0, 0, // SK doesn't always expose token counts directly
            result.Metadata?.GetValueOrDefault("FinishReason")?.ToString() ?? "end_turn",
            result.ModelId ?? string.Empty
        );
    }

    public async IAsyncEnumerable<string> StreamAsync(
        ChatRequest request,
        [EnumeratorCancellation] CancellationToken ct = default)
    {
        var history = BuildHistory(request);
        await foreach (var chunk in _chat.GetStreamingChatMessageContentsAsync(history, cancellationToken: ct))
            yield return chunk.Content ?? string.Empty;
    }

    private static ChatHistory BuildHistory(ChatRequest request)
    {
        var history = new ChatHistory(request.SystemPrompt);
        foreach (var msg in request.Messages)
        {
            if (msg.Role == "user") history.AddUserMessage(msg.Content);
            else if (msg.Role == "assistant") history.AddAssistantMessage(msg.Content);
        }
        return history;
    }
}
```

```csharp
// DI registration (swap provider via configuration)
var provider = builder.Configuration["Ai:Provider"]; // "openai" | "anthropic" | "azure"
var kernelBuilder = builder.Services.AddKernel();

switch (provider)
{
    case "openai":
        kernelBuilder.AddOpenAIChatCompletion(
            builder.Configuration["Ai:Model"]!,
            builder.Configuration["Ai:ApiKey"]!);
        break;
    case "anthropic":
        kernelBuilder.AddAnthropicChatCompletion(
            builder.Configuration["Ai:Model"]!,
            builder.Configuration["Ai:ApiKey"]!);
        break;
    case "azure":
        kernelBuilder.AddAzureOpenAIChatCompletion(
            builder.Configuration["Ai:Deployment"]!,
            builder.Configuration["Ai:Endpoint"]!,
            new DefaultAzureCredential());
        break;
}

builder.Services.AddScoped<IAiChatClient, SemanticKernelChatClient>();
```
