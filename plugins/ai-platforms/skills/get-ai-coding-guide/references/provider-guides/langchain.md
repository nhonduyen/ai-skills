# LangChain Integration Guide

LangChain provides a provider-agnostic abstraction layer, chain composition, agents, and RAG tooling. Use it when you need to orchestrate multiple AI components, swap providers easily, or build complex pipelines.

## Setup

```bash
# LangChain JS/TS
npm install langchain @langchain/core
npm install @langchain/anthropic     # for Claude
npm install @langchain/openai        # for OpenAI
npm install @langchain/google-genai  # for Gemini

# LangChain Python
pip install langchain langchain-anthropic langchain-openai langchain-google-genai
```

---

## Model Initialization (provider-swappable)

```typescript
import { ChatAnthropic } from '@langchain/anthropic';
import { ChatOpenAI } from '@langchain/openai';
import { ChatGoogleGenerativeAI } from '@langchain/google-genai';
import { BaseChatModel } from '@langchain/core/language_models/chat_models';

// All share the same BaseChatModel interface — swap without changing the chain
const claudeModel = new ChatAnthropic({
  model: 'claude-sonnet-4-6',
  maxTokens: 1024,
  apiKey: process.env.ANTHROPIC_API_KEY,
});

const openaiModel = new ChatOpenAI({
  model: 'gpt-4o-2024-11-20',
  maxTokens: 1024,
  apiKey: process.env.OPENAI_API_KEY,
});

const geminiModel = new ChatGoogleGenerativeAI({
  model: 'gemini-2.0-flash',
  maxOutputTokens: 1024,
  apiKey: process.env.GEMINI_API_KEY,
});
```

```python
from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI
from langchain_google_genai import ChatGoogleGenerativeAI

model = ChatAnthropic(model="claude-sonnet-4-6", max_tokens=1024)
# or: model = ChatOpenAI(model="gpt-4o-2024-11-20")
# or: model = ChatGoogleGenerativeAI(model="gemini-2.0-flash")
```

---

## LangChain Expression Language (LCEL) — Chain Composition

```typescript
import { ChatPromptTemplate } from '@langchain/core/prompts';
import { StringOutputParser } from '@langchain/core/output_parsers';

// Build a chain: prompt | model | parser
const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'You are a helpful assistant that {tone}.'],
  ['human', '{question}'],
]);

const chain = prompt.pipe(claudeModel).pipe(new StringOutputParser());

const answer = await chain.invoke({
  tone: 'explains things simply',
  question: 'What is machine learning?',
});
```

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant that {tone}."),
    ("human", "{question}"),
])

chain = prompt | model | StrOutputParser()

answer = chain.invoke({"tone": "explains simply", "question": "What is ML?"})
```

---

## Streaming with LCEL

```typescript
const stream = await chain.stream({
  tone: 'explains things simply',
  question: 'Write a short poem about the ocean.',
});

for await (const chunk of stream) {
  process.stdout.write(chunk);
}
```

---

## Structured Output

```typescript
import { z } from 'zod';

const SentimentSchema = z.object({
  label: z.enum(['positive', 'neutral', 'negative']),
  confidence: z.number().min(0).max(1),
  reasoning: z.string(),
});

const structuredModel = claudeModel.withStructuredOutput(SentimentSchema);

const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'Analyze the sentiment of the given text.'],
  ['human', '{text}'],
]);

const chain = prompt.pipe(structuredModel);
const result = await chain.invoke({ text: 'I love this product!' });
// result is typed as { label, confidence, reasoning }
```

---

## Tool / Function Calling

```typescript
import { tool } from '@langchain/core/tools';
import { z } from 'zod';
import { createToolCallingAgent, AgentExecutor } from 'langchain/agents';
import { ChatPromptTemplate, MessagesPlaceholder } from '@langchain/core/prompts';

const getWeatherTool = tool(
  async ({ city }) => {
    const weather = await fetchWeatherApi(city);
    return `The weather in ${city} is ${weather.temp}°C and ${weather.condition}.`;
  },
  {
    name: 'get_weather',
    description: 'Get current weather for a city.',
    schema: z.object({ city: z.string().describe('City name') }),
  }
);

const agentPrompt = ChatPromptTemplate.fromMessages([
  ['system', 'You are a helpful assistant with access to tools.'],
  ['human', '{input}'],
  new MessagesPlaceholder('agent_scratchpad'),
]);

const agent = createToolCallingAgent({
  llm: claudeModel,
  tools: [getWeatherTool],
  prompt: agentPrompt,
});

const executor = new AgentExecutor({ agent, tools: [getWeatherTool] });
const result = await executor.invoke({ input: 'What is the weather in London?' });
console.log(result.output);
```

---

## RAG Pipeline with LangChain

```typescript
import { RecursiveCharacterTextSplitter } from 'langchain/text_splitter';
import { MemoryVectorStore } from 'langchain/vectorstores/memory';
import { OpenAIEmbeddings } from '@langchain/openai';
import { createStuffDocumentsChain } from 'langchain/chains/combine_documents';
import { createRetrievalChain } from 'langchain/chains/retrieval';

// 1. Ingest and split documents
const splitter = new RecursiveCharacterTextSplitter({ chunkSize: 1000, chunkOverlap: 200 });
const docs = await splitter.createDocuments([documentText]);

// 2. Embed and store
const vectorStore = await MemoryVectorStore.fromDocuments(
  docs,
  new OpenAIEmbeddings({ model: 'text-embedding-3-small' })
);

// 3. Build retrieval + generation chain
const questionAnswerPrompt = ChatPromptTemplate.fromMessages([
  ['system', 'Answer the question using only the context below.\n\nContext:\n{context}'],
  ['human', '{input}'],
]);

const combineDocsChain = await createStuffDocumentsChain({
  llm: claudeModel,
  prompt: questionAnswerPrompt,
});

const ragChain = createRetrievalChain({
  retriever: vectorStore.asRetriever({ k: 4 }),
  combineDocsChain,
});

// 4. Query
const result = await ragChain.invoke({ input: 'What are the payment terms?' });
console.log(result.answer);
```

---

## Caching LLM Calls

```typescript
import { InMemoryCache } from '@langchain/core/caches';

const cachedModel = new ChatAnthropic({
  model: 'claude-sonnet-4-6',
  cache: new InMemoryCache(), // or RedisCache, SQLiteCache
});

// Same input → cached response (no API call)
const r1 = await cachedModel.invoke('What is 2+2?');
const r2 = await cachedModel.invoke('What is 2+2?'); // from cache
```

---

## Callbacks and Observability

```typescript
import { ConsoleCallbackHandler } from '@langchain/core/tracers/console';

const chain = prompt.pipe(claudeModel).pipe(new StringOutputParser());

// Log every step to console (or replace with LangSmith tracing)
const result = await chain.invoke(
  { question: 'Explain recursion' },
  { callbacks: [new ConsoleCallbackHandler()] }
);
```

For production: use **LangSmith** for tracing, debugging, and evaluation.

```typescript
// Set env vars for automatic LangSmith tracing
// LANGCHAIN_TRACING_V2=true
// LANGCHAIN_API_KEY=ls__...
// LANGCHAIN_PROJECT=my-project
```
