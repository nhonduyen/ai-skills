# Template: RAG Pipeline (Retrieval-Augmented Generation)

RAG grounds AI responses in your own documents: ingest → chunk → embed → store → retrieve → generate.

---

## Architecture

```
Documents → Chunker → Embedder → Vector Store
                                       ↓
User Query → Embedder → Retriever → Relevant Chunks → LLM → Answer
```

---

## TypeScript — LangChain RAG (provider-agnostic)

```typescript
import { RecursiveCharacterTextSplitter } from 'langchain/text_splitter';
import { OpenAIEmbeddings } from '@langchain/openai';
import { MemoryVectorStore } from 'langchain/vectorstores/memory';
import { ChatAnthropic } from '@langchain/anthropic';
import { ChatPromptTemplate } from '@langchain/core/prompts';
import { createStuffDocumentsChain } from 'langchain/chains/combine_documents';
import { createRetrievalChain } from 'langchain/chains/retrieval';
import { Document } from '@langchain/core/documents';

// ── 1. Ingest and chunk ──────────────────────────────────────────────────────
const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,    // tokens per chunk — tune based on embedding model context
  chunkOverlap: 200,  // overlap prevents losing context at chunk boundaries
});

const rawDocuments = [
  { text: documentText, metadata: { source: 'policy.pdf', page: 1 } },
];

const chunks: Document[] = [];
for (const doc of rawDocuments) {
  const split = await splitter.createDocuments(
    [doc.text],
    [doc.metadata]
  );
  chunks.push(...split);
}

// ── 2. Embed and store ───────────────────────────────────────────────────────
const embeddings = new OpenAIEmbeddings({
  model: 'text-embedding-3-small',
  apiKey: process.env.OPENAI_API_KEY,
});

// In-memory for dev — replace with Pinecone, Qdrant, pgvector, etc. for production
const vectorStore = await MemoryVectorStore.fromDocuments(chunks, embeddings);

// ── 3. Build retrieval + generation chain ────────────────────────────────────
const llm = new ChatAnthropic({
  model: 'claude-sonnet-4-6',
  maxTokens: 1024,
});

const ragPrompt = ChatPromptTemplate.fromMessages([
  [
    'system',
    `You are a helpful assistant. Answer the question using ONLY the context below.
If the answer is not in the context, say "I don't have that information."

Context:
{context}`,
  ],
  ['human', '{input}'],
]);

const combineDocsChain = await createStuffDocumentsChain({ llm, prompt: ragPrompt });
const retriever = vectorStore.asRetriever({ k: 5 }); // retrieve top-5 chunks

const ragChain = createRetrievalChain({ retriever, combineDocsChain });

// ── 4. Query ─────────────────────────────────────────────────────────────────
const result = await ragChain.invoke({ input: 'What are the refund conditions?' });
console.log(result.answer);
console.log('Sources:', result.context.map(d => d.metadata.source));
```

---

## TypeScript — RAG with Streaming

```typescript
const streamingRagChain = createRetrievalChain({
  retriever,
  combineDocsChain: await createStuffDocumentsChain({ llm, prompt: ragPrompt }),
});

const stream = await streamingRagChain.stream({ input: 'What are the refund conditions?' });

for await (const chunk of stream) {
  if (chunk.answer) process.stdout.write(chunk.answer);
}
```

---

## C# — RAG with Semantic Kernel + pgvector

```csharp
// 1. Setup vector store (pgvector)
using Microsoft.SemanticKernel.Memory;
using Microsoft.SemanticKernel.Connectors.Postgres;

var memory = new MemoryBuilder()
    .WithOpenAITextEmbeddingGeneration("text-embedding-3-small", openAiApiKey)
    .WithPostgresMemoryStore(connectionString, vectorSize: 1536, schema: "public")
    .Build();

// 2. Ingest documents
async Task IngestDocumentAsync(string documentId, string content, string source)
{
    // Chunk the document
    var chunks = ChunkText(content, chunkSize: 1000, overlap: 200);

    for (int i = 0; i < chunks.Length; i++)
    {
        await memory.SaveInformationAsync(
            collection: "documents",
            text: chunks[i],
            id: $"{documentId}_{i}",
            additionalMetadata: source);
    }
}

// 3. Retrieve relevant context
async Task<string> RetrieveContextAsync(string query, int topK = 5)
{
    var results = memory.SearchAsync("documents", query, limit: topK, minRelevanceScore: 0.7);
    var chunks = new List<string>();
    await foreach (var result in results)
        chunks.Add(result.Metadata.Text);

    return string.Join("\n\n---\n\n", chunks);
}

// 4. Generate with context
async Task<string> AskAsync(string question, CancellationToken ct = default)
{
    var context = await RetrieveContextAsync(question);

    var ragFunction = kernel.CreateFunctionFromPrompt(
        $"""
        Answer the question using ONLY the context below.
        If the answer is not in the context, say "I don't have that information."

        Context:
        {context}

        Question: {{{{$question}}}}
        """,
        new OpenAIPromptExecutionSettings { MaxTokens = 1024 }
    );

    var result = await kernel.InvokeAsync(ragFunction,
        new KernelArguments { { "question", question } }, ct);

    return result.ToString();
}
```

---

## Production Vector Store Options

| Store | Language | Best for |
|---|---|---|
| `pgvector` | Any (Postgres extension) | Teams already on Postgres, SQL access needed |
| `Pinecone` | Any (REST / SDK) | Managed, serverless, production scale |
| `Qdrant` | Any (REST / SDK) | Self-hosted, open-source, high perf |
| `Chroma` | Python, TS | Local dev, embedded, easy to start |
| `Azure AI Search` | Any | Azure ecosystem, hybrid keyword+vector |
| `Weaviate` | Any | GraphQL-based, rich filtering |
| `Redis` (RediSearch) | Any | Low latency, in-memory |

---

## Chunking Strategy Guidelines

| Content type | Chunk size | Overlap | Strategy |
|---|---|---|---|
| General prose | 500–1000 tokens | 100–200 | Recursive character split |
| Legal / technical docs | 1000–2000 tokens | 300–500 | Paragraph / section split |
| Code | per function/class | 0 | AST-based split |
| Markdown | per heading section | 100 | Header-aware split |
| Q&A / FAQ | 1 Q+A pair | 0 | Fixed unit split |

---

## RAG Quality Improvements

- **Hybrid search** — combine vector similarity with keyword (BM25) search for better recall
- **Re-ranking** — use a cross-encoder model to re-rank retrieved chunks before sending to LLM
- **Metadata filtering** — filter by document type, date, or source before vector search
- **Query expansion** — generate multiple phrasings of the question to improve retrieval
- **Cite sources** — return source metadata with the answer so users can verify

```typescript
// Hybrid search example with LangChain + Pinecone
import { PineconeStore } from '@langchain/pinecone';
import { EnsembleRetriever } from 'langchain/retrievers/ensemble';
import { BM25Retriever } from '@langchain/community/retrievers/bm25';

const vectorRetriever = vectorStore.asRetriever({ k: 10 });
const bm25Retriever = BM25Retriever.fromDocuments(chunks, { k: 10 });

// Ensemble: 60% vector, 40% keyword
const hybridRetriever = new EnsembleRetriever({
  retrievers: [vectorRetriever, bm25Retriever],
  weights: [0.6, 0.4],
});
```
