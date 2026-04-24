# Google Gemini Integration Guide

## Setup

```bash
npm install @google/generative-ai          # TypeScript/JS
pip install google-generativeai            # Python
```

```typescript
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);
```

```python
import google.generativeai as genai

genai.configure(api_key=os.environ["GEMINI_API_KEY"])
```

---

## Models (pin to a specific version)

| Model | ID | Best for |
|---|---|---|
| Gemini 2.0 Flash | `gemini-2.0-flash` | Best balance — fast, multimodal, production default |
| Gemini 2.0 Flash Lite | `gemini-2.0-flash-lite` | Cheapest / fastest — simple tasks |
| Gemini 1.5 Pro | `gemini-1.5-pro` | Long context (1M tokens), complex reasoning |
| Gemini 1.5 Flash | `gemini-1.5-flash` | Fast long-context tasks |
| `text-embedding-004` | `text-embedding-004` | Embeddings |

---

## Basic Chat Completion

```typescript
const model = genAI.getGenerativeModel({
  model: 'gemini-2.0-flash',
  systemInstruction: 'You are a helpful assistant.',
  generationConfig: { maxOutputTokens: 1024 },
});

const result = await model.generateContent('Explain recursion.');
console.log(result.response.text());
```

```python
model = genai.GenerativeModel(
    model_name="gemini-2.0-flash",
    system_instruction="You are a helpful assistant.",
    generation_config=genai.GenerationConfig(max_output_tokens=1024),
)
response = model.generate_content("Explain recursion.")
print(response.text)
```

---

## Multi-Turn Chat

```typescript
const chat = model.startChat({
  history: [
    { role: 'user', parts: [{ text: 'Hello!' }] },
    { role: 'model', parts: [{ text: 'Hi! How can I help?' }] },
  ],
});

const result = await chat.sendMessage('What is machine learning?');
console.log(result.response.text());
```

```python
chat = model.start_chat(history=[
    {"role": "user", "parts": ["Hello!"]},
    {"role": "model", "parts": ["Hi! How can I help?"]},
])
response = chat.send_message("What is machine learning?")
print(response.text)
```

---

## Streaming

```typescript
const stream = await model.generateContentStream('Write a story.');

for await (const chunk of stream.stream) {
  process.stdout.write(chunk.text());
}
```

```python
response = model.generate_content("Write a story.", stream=True)
for chunk in response:
    print(chunk.text, end="", flush=True)
```

---

## Context Caching (large stable content)

```typescript
import { GoogleAICacheManager } from '@google/generative-ai/server';

const cacheManager = new GoogleAICacheManager(process.env.GEMINI_API_KEY!);

// Create cache with large stable document
const cache = await cacheManager.create({
  model: 'models/gemini-1.5-pro-001',
  displayName: 'legal-document-cache',
  systemInstruction: 'You are a legal document analyst.',
  contents: [{ role: 'user', parts: [{ text: largeDocument }] }],
  ttlSeconds: 3600, // 1 hour
});

// Use cached context — queries against the same document are cheaper
const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);
const model = genAI.getGenerativeModelFromCachedContent(cache);

const result = await model.generateContent('What are the payment terms?');
```

---

## Function Calling / Tool Use

```typescript
import { FunctionDeclarationSchemaType, Tool } from '@google/generative-ai';

const tools: Tool[] = [
  {
    functionDeclarations: [
      {
        name: 'get_weather',
        description: 'Get current weather for a city.',
        parameters: {
          type: FunctionDeclarationSchemaType.OBJECT,
          properties: {
            city: {
              type: FunctionDeclarationSchemaType.STRING,
              description: 'City name',
            },
          },
          required: ['city'],
        },
      },
    ],
  },
];

const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash', tools });
const chat = model.startChat();

const result = await chat.sendMessage('What is the weather in London?');
const response = result.response;

// Check for function call
const functionCall = response.candidates?.[0].content.parts
  .find(p => p.functionCall)?.functionCall;

if (functionCall) {
  const toolResult = await executeTool(functionCall.name, functionCall.args);

  // Send result back
  const finalResult = await chat.sendMessage([
    {
      functionResponse: {
        name: functionCall.name,
        response: { result: toolResult },
      },
    },
  ]);
  console.log(finalResult.response.text());
}
```

---

## Structured Output (JSON mode)

```typescript
import { SchemaType } from '@google/generative-ai';

const model = genAI.getGenerativeModel({
  model: 'gemini-2.0-flash',
  generationConfig: {
    responseMimeType: 'application/json',
    responseSchema: {
      type: SchemaType.OBJECT,
      properties: {
        label: { type: SchemaType.STRING },
        confidence: { type: SchemaType.NUMBER },
      },
      required: ['label', 'confidence'],
    },
  },
});

const result = await model.generateContent(`Classify sentiment: "${text}"`);
const parsed = JSON.parse(result.response.text());
```

---

## Vision (Multimodal)

```typescript
import { Part } from '@google/generative-ai';

const imagePart: Part = {
  inlineData: {
    mimeType: 'image/jpeg',
    data: imageBase64,
  },
};

const result = await model.generateContent([imagePart, 'What is in this image?']);
console.log(result.response.text());

// URL-based image
const urlImagePart: Part = {
  fileData: {
    mimeType: 'image/jpeg',
    fileUri: 'https://example.com/image.jpg', // must be publicly accessible
  },
};
```

---

## Embeddings

```typescript
const embeddingModel = genAI.getGenerativeModel({ model: 'text-embedding-004' });

const result = await embeddingModel.embedContent('The quick brown fox');
const vector = result.embedding.values; // number[]
```

---

## Error Handling

```typescript
try {
  const result = await model.generateContent(prompt);
} catch (err: any) {
  if (err.status === 429) {
    // Rate limit — retry with backoff
  } else if (err.status === 400) {
    // Invalid request — check safety filters or prompt
    console.error(err.message);
  } else if (err.status >= 500) {
    // Server error — retry
  }
}
```

**Safety filters**: Gemini may block content via `response.candidates[0].finishReason === 'SAFETY'`. Always check before accessing `.text()`.

```typescript
const candidate = result.response.candidates?.[0];
if (candidate?.finishReason === 'SAFETY') {
  throw new Error('Response blocked by safety filters.');
}
```
