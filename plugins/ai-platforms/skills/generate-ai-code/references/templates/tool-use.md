# Template: Tool / Function Calling (All Platforms)

Tool calling lets the model invoke application functions to fetch data, perform actions, or compute values. All major platforms support it with minor API differences.

---

## Cross-Platform Agentic Loop Pattern

```typescript
// TypeScript — provider-agnostic via the AiChatClient abstraction
// Define tools once in a canonical format, adapt per provider in the client implementations

interface Tool {
  name: string;
  description: string;
  parameters: JSONSchema;
  execute: (args: Record<string, unknown>) => Promise<unknown>;
}

const executeAgentLoop = async (
  ai: AiChatClient,
  systemPrompt: string,
  userMessage: string,
  tools: Tool[]
): Promise<string> => {
  const messages: ChatMessage[] = [{ role: 'user', content: userMessage }];

  for (let turn = 0; turn < 10; turn++) { // limit turns to prevent infinite loops
    const response = await ai.chat({ systemPrompt, messages, tools, maxTokens: 1024 });

    if (response.stopReason === 'end_turn' || !response.toolCalls?.length) {
      return response.content;
    }

    messages.push({ role: 'assistant', content: response.content });

    for (const toolCall of response.toolCalls) {
      const tool = tools.find(t => t.name === toolCall.name);
      const result = tool ? await tool.execute(toolCall.arguments) : { error: 'Tool not found' };

      messages.push({
        role: 'user', // tool result format varies — client implementation handles it
        content: JSON.stringify({ toolCallId: toolCall.id, result }),
      });
    }
  }

  throw new Error('Agent exceeded maximum turns');
};
```

---

## Anthropic Tool Use (TypeScript)

```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

const tools: Anthropic.Tool[] = [
  {
    name: 'search_products',
    description: 'Search the product catalog by keyword.',
    input_schema: {
      type: 'object',
      properties: {
        query: { type: 'string', description: 'Search term' },
        maxResults: { type: 'number', description: 'Maximum results to return', default: 5 },
      },
      required: ['query'],
    },
  },
];

const toolImplementations: Record<string, (args: any) => Promise<unknown>> = {
  search_products: async ({ query, maxResults = 5 }) =>
    productService.search(query, maxResults),
};

const messages: Anthropic.MessageParam[] = [
  { role: 'user', content: 'Find me wireless headphones under $100.' },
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
    console.log(text?.type === 'text' ? text.text : '');
    break;
  }

  messages.push({ role: 'assistant', content: response.content });

  const toolResults: Anthropic.ToolResultBlockParam[] = [];
  for (const block of response.content) {
    if (block.type === 'tool_use') {
      const fn = toolImplementations[block.name];
      const result = fn ? await fn(block.input) : { error: `Unknown tool: ${block.name}` };
      toolResults.push({
        type: 'tool_result',
        tool_use_id: block.id,
        content: JSON.stringify(result),
      });
    }
  }
  messages.push({ role: 'user', content: toolResults });
}
```

---

## OpenAI Tool Use (TypeScript)

```typescript
import OpenAI from 'openai';

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

const tools: OpenAI.ChatCompletionTool[] = [
  {
    type: 'function',
    function: {
      name: 'search_products',
      description: 'Search the product catalog by keyword.',
      parameters: {
        type: 'object',
        properties: {
          query: { type: 'string' },
          maxResults: { type: 'number', default: 5 },
        },
        required: ['query'],
      },
    },
  },
];

const messages: OpenAI.ChatCompletionMessageParam[] = [
  { role: 'user', content: 'Find me wireless headphones under $100.' },
];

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

  for (const toolCall of choice.message.tool_calls ?? []) {
    const args = JSON.parse(toolCall.function.arguments);
    const result = await toolImplementations[toolCall.function.name](args);
    messages.push({
      role: 'tool',
      tool_call_id: toolCall.id,
      content: JSON.stringify(result),
    });
  }
}
```

---

## LangChain Tool Use (TypeScript)

```typescript
import { tool } from '@langchain/core/tools';
import { createToolCallingAgent, AgentExecutor } from 'langchain/agents';
import { ChatPromptTemplate, MessagesPlaceholder } from '@langchain/core/prompts';
import { ChatAnthropic } from '@langchain/anthropic';
import { z } from 'zod';

const searchProductsTool = tool(
  async ({ query, maxResults }) => {
    const results = await productService.search(query, maxResults);
    return JSON.stringify(results);
  },
  {
    name: 'search_products',
    description: 'Search the product catalog by keyword.',
    schema: z.object({
      query: z.string().describe('Search term'),
      maxResults: z.number().optional().default(5),
    }),
  }
);

const model = new ChatAnthropic({ model: 'claude-sonnet-4-6' });

const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'You are a helpful product assistant. Use tools when needed.'],
  ['human', '{input}'],
  new MessagesPlaceholder('agent_scratchpad'),
]);

const agent = createToolCallingAgent({ llm: model, tools: [searchProductsTool], prompt });
const executor = new AgentExecutor({ agent, tools: [searchProductsTool], verbose: false });

const result = await executor.invoke({ input: 'Find me wireless headphones under $100.' });
console.log(result.output);
```

---

## Semantic Kernel Tool Use (C#)

```csharp
using Microsoft.SemanticKernel;

// Define native functions as a plugin
public class ProductPlugin(IProductService productService)
{
    [KernelFunction, Description("Search the product catalog by keyword.")]
    public async Task<string> SearchProductsAsync(
        [Description("Search term")] string query,
        [Description("Maximum results")] int maxResults = 5,
        CancellationToken cancellationToken = default)
    {
        var results = await productService.SearchAsync(query, maxResults, cancellationToken);
        return JsonSerializer.Serialize(results);
    }
}

// Register and use
kernel.Plugins.AddFromObject(new ProductPlugin(productService));

var history = new ChatHistory("You are a helpful product assistant. Use tools when needed.");
history.AddUserMessage("Find me wireless headphones under $100.");

var settings = new OpenAIPromptExecutionSettings
{
    ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions, // auto-call tools
};

var response = await chatService.GetChatMessageContentAsync(history, settings, kernel);
Console.WriteLine(response.Content);
```

---

## Gemini Tool Use (TypeScript)

```typescript
import { GoogleGenerativeAI, FunctionDeclarationSchemaType, Tool } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY!);

const tools: Tool[] = [{
  functionDeclarations: [{
    name: 'search_products',
    description: 'Search the product catalog by keyword.',
    parameters: {
      type: FunctionDeclarationSchemaType.OBJECT,
      properties: {
        query: { type: FunctionDeclarationSchemaType.STRING, description: 'Search term' },
        maxResults: { type: FunctionDeclarationSchemaType.NUMBER },
      },
      required: ['query'],
    },
  }],
}];

const model = genAI.getGenerativeModel({ model: 'gemini-2.0-flash', tools });
const chat = model.startChat();

let result = await chat.sendMessage('Find me wireless headphones under $100.');

// Handle function calls
while (true) {
  const functionCall = result.response.candidates?.[0].content.parts
    .find(p => p.functionCall)?.functionCall;

  if (!functionCall) {
    console.log(result.response.text());
    break;
  }

  const toolResult = await toolImplementations[functionCall.name](functionCall.args);

  result = await chat.sendMessage([{
    functionResponse: {
      name: functionCall.name,
      response: { result: toolResult },
    },
  }]);
}
```
