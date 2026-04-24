# GitHub Copilot / Azure OpenAI Integration Guide

## When to Use

- Enterprise apps requiring Azure compliance (HIPAA, SOC2, data residency)
- Teams already on Microsoft/Azure stack
- GitHub Copilot Extensions (extending Copilot in VS Code / GitHub.com)
- Azure-hosted model deployments (OpenAI models + Llama, Mistral via Azure AI Foundry)

---

## Azure OpenAI Setup

```bash
npm install openai          # TypeScript/JS (same SDK, different base URL)
pip install openai          # Python (same SDK)
dotnet add package Azure.AI.OpenAI   # C# (Azure-specific SDK)
```

```typescript
import OpenAI from 'openai';
import { AzureOpenAI } from 'openai';

// Azure OpenAI — same openai package, different client
const client = new AzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,  // https://<resource>.openai.azure.com/
  apiKey: process.env.AZURE_OPENAI_API_KEY!,
  apiVersion: '2024-10-21',                       // pin API version
  deployment: process.env.AZURE_OPENAI_DEPLOYMENT!, // deployment name, e.g. "gpt-4o"
});
```

```python
from openai import AzureOpenAI

client = AzureOpenAI(
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    api_version="2024-10-21",
)
```

```csharp
// C# — Azure.AI.OpenAI
using Azure.AI.OpenAI;
using Azure;

var client = new AzureOpenAIClient(
    new Uri(Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")!),
    new AzureKeyCredential(Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")!));

var chatClient = client.GetChatClient(
    deploymentName: Environment.GetEnvironmentVariable("AZURE_OPENAI_DEPLOYMENT")!);
```

---

## Azure OpenAI Chat Completion

```typescript
const completion = await client.chat.completions.create({
  model: process.env.AZURE_OPENAI_DEPLOYMENT!, // deployment name, not model name
  max_tokens: 1024,
  messages: [
    { role: 'system', content: 'You are a helpful assistant.' },
    { role: 'user', content: 'Explain recursion.' },
  ],
});

console.log(completion.choices[0].message.content);
```

```csharp
// C# with Azure.AI.OpenAI
var response = await chatClient.CompleteChatAsync(
    [
        new SystemChatMessage("You are a helpful assistant."),
        new UserChatMessage("Explain recursion."),
    ],
    new ChatCompletionOptions { MaxOutputTokenCount = 1024 });

Console.WriteLine(response.Value.Content[0].Text);
```

---

## Managed Identity (no API key — recommended for Azure)

```typescript
import { AzureOpenAI } from 'openai';
import { DefaultAzureCredential, getBearerTokenProvider } from '@azure/identity';

const credential = new DefaultAzureCredential();
const scope = 'https://cognitiveservices.azure.com/.default';
const tokenProvider = getBearerTokenProvider(credential, scope);

const client = new AzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT!,
  azureADTokenProvider: tokenProvider,
  apiVersion: '2024-10-21',
  deployment: process.env.AZURE_OPENAI_DEPLOYMENT!,
});
```

```csharp
// C# Managed Identity — no secrets in config
using Azure.Identity;

var client = new AzureOpenAIClient(
    new Uri(Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")!),
    new DefaultAzureCredential()); // uses managed identity / workload identity in Azure
```

---

## GitHub Copilot Extension (Copilot for VS Code / GitHub.com)

Copilot Extensions let you build a custom AI agent integrated directly into GitHub Copilot.

```typescript
// GitHub Copilot Extension agent — receives Copilot chat messages
// Deployed as a GitHub App with Copilot Extension permissions

import { Octokit } from '@octokit/rest';

// The extension receives a payload with messages from Copilot
interface CopilotExtensionPayload {
  messages: Array<{ role: string; content: string }>;
  copilot_references: CopilotReference[];
  copilot_confirmations?: CopilotConfirmation[];
}

// Call GitHub Models endpoint (free tier, OpenAI-compatible)
const response = await fetch('https://models.inference.ai.azure.com/chat/completions', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.GITHUB_TOKEN}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'gpt-4o',
    messages: payload.messages,
    stream: true,
    max_tokens: 1024,
  }),
});

// Stream the response back to Copilot using SSE
// Copilot expects the OpenAI streaming format
for await (const chunk of parseSSEStream(response.body!)) {
  res.write(`data: ${JSON.stringify(chunk)}\n\n`);
}
res.write('data: [DONE]\n\n');
```

---

## GitHub Models (free OpenAI-compatible API for prototyping)

```typescript
import OpenAI from 'openai';

// GitHub Models endpoint — uses your GITHUB_TOKEN, OpenAI-compatible
const client = new OpenAI({
  baseURL: 'https://models.inference.ai.azure.com',
  apiKey: process.env.GITHUB_TOKEN, // GitHub personal access token
});

const completion = await client.chat.completions.create({
  model: 'gpt-4o',      // or 'claude-3-5-sonnet', 'meta-llama-3-70b-instruct', etc.
  max_tokens: 1024,
  messages: [{ role: 'user', content: 'Hello!' }],
});
```

Available models on GitHub Models: OpenAI GPT-4o, Anthropic Claude, Meta Llama, Mistral, Phi — all via the same OpenAI-compatible API.

---

## Multi-Provider Fallback Pattern

```typescript
// Fallback from Azure OpenAI → OpenAI direct if Azure is down
const azureClient = new AzureOpenAI({ ... });
const openaiClient = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const chatWithFallback = async (messages: ChatMessage[]): Promise<string> => {
  try {
    const res = await azureClient.chat.completions.create({
      model: process.env.AZURE_OPENAI_DEPLOYMENT!,
      messages,
      max_tokens: 1024,
    });
    return res.choices[0].message.content ?? '';
  } catch (err: any) {
    if (err.status >= 500 || err.code === 'ECONNREFUSED') {
      // Fall back to direct OpenAI
      const res = await openaiClient.chat.completions.create({
        model: 'gpt-4o-2024-11-20',
        messages,
        max_tokens: 1024,
      });
      return res.choices[0].message.content ?? '';
    }
    throw err;
  }
};
```

---

## Content Filtering (Azure-specific)

Azure OpenAI applies content filters that can reject prompts or responses. Always handle `ContentFilterError`.

```typescript
try {
  const result = await client.chat.completions.create({ ... });
} catch (err: any) {
  if (err.code === 'content_filter') {
    // Prompt or completion was blocked by Azure content policy
    // Do not retry — rephrase or reject the request
    throw new Error('Content policy violation: request cannot be processed.');
  }
}
```

```csharp
// C#
try
{
    var response = await chatClient.CompleteChatAsync(messages);
}
catch (RequestFailedException ex) when (ex.ErrorCode == "content_filter")
{
    // Content filtered by Azure policy
    throw new AiContentPolicyException("Request blocked by content filter.", ex);
}
```
