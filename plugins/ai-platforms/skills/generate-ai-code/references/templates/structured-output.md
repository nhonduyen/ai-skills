# Template: Structured Output / JSON Mode

Force the AI to return a specific JSON schema. Use when you need to parse AI output into typed objects.

---

## Anthropic (TypeScript)

```typescript
import Anthropic from '@anthropic-ai/sdk';
import { z } from 'zod';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

// Define schema with Zod
const ExtractedContactSchema = z.object({
  name: z.string(),
  email: z.string().email().optional(),
  company: z.string().optional(),
  phone: z.string().optional(),
});
type ExtractedContact = z.infer<typeof ExtractedContactSchema>;

const extractContact = async (text: string): Promise<ExtractedContact> => {
  const response = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 500,
    system: `Extract contact information from the text and respond with ONLY valid JSON.
Schema: { "name": string, "email"?: string, "company"?: string, "phone"?: string }`,
    messages: [{ role: 'user', content: text }],
  });

  const content = response.content[0];
  if (content.type !== 'text') throw new Error('Expected text response');

  // Strip markdown code fences if present
  const json = content.text.replace(/^```json\s*|\s*```$/g, '').trim();
  const parsed = JSON.parse(json);
  return ExtractedContactSchema.parse(parsed); // validate schema
};
```

---

## OpenAI Structured Output (TypeScript) — enforced schema

```typescript
import OpenAI from 'openai';
import { z } from 'zod';
import { zodResponseFormat } from 'openai/helpers/zod';

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const ExtractedContactSchema = z.object({
  name: z.string(),
  email: z.string().email().optional(),
  company: z.string().optional(),
  phone: z.string().optional(),
});

const extractContact = async (text: string) => {
  const completion = await client.beta.chat.completions.parse({
    model: 'gpt-4o-2024-11-20',
    messages: [
      { role: 'system', content: 'Extract contact information from the text.' },
      { role: 'user', content: text },
    ],
    response_format: zodResponseFormat(ExtractedContactSchema, 'contact'),
  });

  return completion.choices[0].message.parsed; // typed as ExtractedContact — no JSON.parse needed
};
```

---

## Google Gemini Structured Output (TypeScript)

```typescript
import { GoogleGenerativeAI, SchemaType } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);

const model = genAI.getGenerativeModel({
  model: 'gemini-2.0-flash',
  generationConfig: {
    responseMimeType: 'application/json',
    responseSchema: {
      type: SchemaType.OBJECT,
      properties: {
        name: { type: SchemaType.STRING },
        email: { type: SchemaType.STRING },
        company: { type: SchemaType.STRING },
      },
      required: ['name'],
    },
  },
});

const result = await model.generateContent(`Extract contact info from: "${text}"`);
const contact = JSON.parse(result.response.text());
```

---

## LangChain Structured Output (TypeScript)

```typescript
import { ChatAnthropic } from '@langchain/anthropic';
import { z } from 'zod';
import { ChatPromptTemplate } from '@langchain/core/prompts';

const model = new ChatAnthropic({ model: 'claude-sonnet-4-6' });

const SentimentAnalysisSchema = z.object({
  label: z.enum(['positive', 'neutral', 'negative']),
  confidence: z.number().min(0).max(1),
  keywords: z.array(z.string()),
  reasoning: z.string(),
});

// withStructuredOutput works across all LangChain-supported providers
const structuredModel = model.withStructuredOutput(SentimentAnalysisSchema);

const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'Analyze the sentiment of the given text.'],
  ['human', '{text}'],
]);

const chain = prompt.pipe(structuredModel);
const result = await chain.invoke({ text: 'I love this product! Works perfectly.' });
// result is fully typed: { label, confidence, keywords, reasoning }
```

---

## Semantic Kernel Structured Output (C#)

```csharp
using System.Text.Json;
using Microsoft.SemanticKernel;

// Prompt instructs JSON output, then deserialize
var extractFunction = kernel.CreateFunctionFromPrompt(
    """
    Extract contact information from the text below.
    Respond with ONLY valid JSON: { "name": string, "email": string?, "company": string? }

    Text: {{$input}}
    """,
    new OpenAIPromptExecutionSettings
    {
        ResponseFormat = "json_object",
        MaxTokens = 300,
    }
);

var result = await kernel.InvokeAsync(extractFunction, new KernelArguments { { "input", text } });
var json = result.ToString();
var contact = JsonSerializer.Deserialize<ExtractedContact>(json, JsonOptions.Web);
```

---

## Python — Multi-Platform Structured Output

```python
# Anthropic (Python) — prompt-based JSON
import json
import anthropic
from pydantic import BaseModel

class SentimentResult(BaseModel):
    label: str  # positive | neutral | negative
    confidence: float
    reasoning: str

client = anthropic.Anthropic()

def analyze_sentiment(text: str) -> SentimentResult:
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=300,
        system='Respond with ONLY valid JSON: { "label": "positive"|"neutral"|"negative", "confidence": 0-1, "reasoning": string }',
        messages=[{"role": "user", "content": text}],
    )
    raw = response.content[0].text.strip().removeprefix("```json").removesuffix("```").strip()
    return SentimentResult(**json.loads(raw))


# OpenAI (Python) — enforced schema via Pydantic
from openai import OpenAI
from pydantic import BaseModel

client = OpenAI()

class SentimentResult(BaseModel):
    label: str
    confidence: float
    reasoning: str

def analyze_sentiment_openai(text: str) -> SentimentResult:
    completion = client.beta.chat.completions.parse(
        model="gpt-4o-2024-11-20",
        messages=[
            {"role": "system", "content": "Analyze sentiment."},
            {"role": "user", "content": text},
        ],
        response_format=SentimentResult,
    )
    return completion.choices[0].message.parsed
```

---

## Validation Best Practices

```typescript
// Always validate — even with enforced JSON mode, models can deviate
const safeParseAiJson = <T>(
  schema: z.ZodSchema<T>,
  rawText: string,
  context: string
): T => {
  try {
    const cleaned = rawText.replace(/^```json\s*|\s*```$/g, '').trim();
    const parsed = JSON.parse(cleaned);
    return schema.parse(parsed);
  } catch (err) {
    throw new Error(`AI returned invalid JSON for ${context}: ${err}`);
  }
};
```
