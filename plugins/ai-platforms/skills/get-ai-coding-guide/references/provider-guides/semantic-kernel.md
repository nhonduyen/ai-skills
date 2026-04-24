# Semantic Kernel Integration Guide (.NET)

Semantic Kernel is Microsoft's SDK for orchestrating AI in .NET (and Python). It supports OpenAI, Azure OpenAI, Anthropic, Gemini, and Hugging Face. Use it for .NET enterprise apps, AI agents, planners, and memory.

## Setup

```bash
dotnet add package Microsoft.SemanticKernel
dotnet add package Microsoft.SemanticKernel.Connectors.OpenAI   # for OpenAI / Azure OpenAI
dotnet add package Microsoft.SemanticKernel.Connectors.Anthropic # for Claude
dotnet add package Microsoft.SemanticKernel.Connectors.Google    # for Gemini
```

---

## Kernel Setup (provider-switchable)

```csharp
using Microsoft.SemanticKernel;

// OpenAI
var kernel = Kernel.CreateBuilder()
    .AddOpenAIChatCompletion(
        modelId: "gpt-4o-2024-11-20",
        apiKey: Environment.GetEnvironmentVariable("OPENAI_API_KEY")!)
    .Build();

// Azure OpenAI (GitHub Copilot / enterprise)
var kernel = Kernel.CreateBuilder()
    .AddAzureOpenAIChatCompletion(
        deploymentName: "gpt-4o",
        endpoint: Environment.GetEnvironmentVariable("AZURE_OPENAI_ENDPOINT")!,
        apiKey: Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")!)
    .Build();

// Anthropic / Claude
var kernel = Kernel.CreateBuilder()
    .AddAnthropicChatCompletion(
        modelId: "claude-sonnet-4-6",
        apiKey: Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY")!)
    .Build();

// Google Gemini
var kernel = Kernel.CreateBuilder()
    .AddGoogleAIGeminiChatCompletion(
        modelId: "gemini-2.0-flash",
        apiKey: Environment.GetEnvironmentVariable("GEMINI_API_KEY")!)
    .Build();
```

Register in ASP.NET Core DI:
```csharp
// Program.cs
builder.Services.AddKernel()
    .AddOpenAIChatCompletion("gpt-4o-2024-11-20", builder.Configuration["OpenAI:ApiKey"]!);
```

---

## Basic Chat Completion

```csharp
using Microsoft.SemanticKernel.ChatCompletion;

var chatService = kernel.GetRequiredService<IChatCompletionService>();

var history = new ChatHistory();
history.AddSystemMessage("You are a helpful assistant.");
history.AddUserMessage("Explain recursion.");

var response = await chatService.GetChatMessageContentAsync(
    history,
    new OpenAIPromptExecutionSettings { MaxTokens = 1024 },
    kernel);

Console.WriteLine(response.Content);
```

---

## Streaming

```csharp
var stream = chatService.GetStreamingChatMessageContentsAsync(
    history,
    new OpenAIPromptExecutionSettings { MaxTokens = 1024 },
    kernel);

await foreach (var chunk in stream)
{
    Console.Write(chunk.Content);
}
```

---

## Semantic Functions (Prompt Templates)

```csharp
// Define a prompt as a KernelFunction
var summarize = kernel.CreateFunctionFromPrompt(
    """
    Summarize the following text in {{$language}}:

    {{$text}}
    """,
    new OpenAIPromptExecutionSettings { MaxTokens = 512 }
);

var result = await kernel.InvokeAsync(summarize, new KernelArguments
{
    { "text", longArticleText },
    { "language", "English" },
});

Console.WriteLine(result);
```

---

## Native Functions (C# as AI Tools)

```csharp
public class WeatherPlugin
{
    [KernelFunction, Description("Get the current weather for a city.")]
    public async Task<string> GetWeatherAsync(
        [Description("The name of the city")] string city,
        CancellationToken cancellationToken = default)
    {
        var weather = await _weatherApi.GetAsync(city, cancellationToken);
        return $"The weather in {city} is {weather.Temp}°C and {weather.Condition}.";
    }
}

// Register plugin
kernel.Plugins.AddFromObject(new WeatherPlugin());

// Enable auto-invocation — model can call the function automatically
var executionSettings = new OpenAIPromptExecutionSettings
{
    ToolCallBehavior = ToolCallBehavior.AutoInvokeKernelFunctions,
};

var history = new ChatHistory("You are a weather assistant.");
history.AddUserMessage("What is the weather in London?");

var result = await chatService.GetChatMessageContentAsync(history, executionSettings, kernel);
Console.WriteLine(result.Content);
```

---

## Planner (Auto-orchestrate multi-step tasks)

```csharp
using Microsoft.SemanticKernel.Planning.Handlebars;

// Register multiple plugins
kernel.Plugins.AddFromObject(new WeatherPlugin());
kernel.Plugins.AddFromObject(new CalendarPlugin());
kernel.Plugins.AddFromObject(new EmailPlugin());

var planner = new HandlebarsPlanner();

var plan = await planner.CreatePlanAsync(
    kernel,
    "Get tomorrow's weather in London and email the forecast to john@example.com");

var result = await plan.InvokeAsync(kernel);
Console.WriteLine(result);
```

---

## Memory and Vector Search

```csharp
using Microsoft.SemanticKernel.Memory;
using Microsoft.SemanticKernel.Connectors.OpenAI;

var memory = new MemoryBuilder()
    .WithOpenAITextEmbeddingGeneration("text-embedding-3-small", apiKey)
    .WithMemoryStore(new VolatileMemoryStore()) // or: SqlServerMemoryStore, QdrantMemoryStore
    .Build();

// Save documents to memory
await memory.SaveInformationAsync(
    collection: "documents",
    text: documentContent,
    id: documentId);

// Retrieve relevant context
var results = memory.SearchAsync(
    collection: "documents",
    query: "What are the payment terms?",
    limit: 5,
    minRelevanceScore: 0.7);

await foreach (var result in results)
{
    Console.WriteLine($"{result.Relevance:P0}: {result.Metadata.Text}");
}
```

---

## Structured Output

```csharp
// Use JSON mode or parse from the response
var extractFunction = kernel.CreateFunctionFromPrompt(
    """
    Extract the following from the text and respond with JSON only:
    { "name": string, "email": string, "company": string }

    Text: {{$input}}
    """,
    new OpenAIPromptExecutionSettings
    {
        ResponseFormat = "json_object",
        MaxTokens = 200,
    }
);

var result = await kernel.InvokeAsync(extractFunction, new KernelArguments { { "input", text } });
var contact = JsonSerializer.Deserialize<ContactInfo>(result.ToString());
```

---

## Dependency Injection Pattern (Clean Architecture)

```csharp
// Application layer — depends on abstraction, not SK directly
public interface IAiService
{
    Task<string> SummarizeAsync(string text, CancellationToken ct = default);
    IAsyncEnumerable<string> StreamAsync(string prompt, CancellationToken ct = default);
}

// Infrastructure layer — SK implementation
public class SemanticKernelAiService(Kernel kernel) : IAiService
{
    private readonly IChatCompletionService _chat =
        kernel.GetRequiredService<IChatCompletionService>();

    public async Task<string> SummarizeAsync(string text, CancellationToken ct = default)
    {
        var history = new ChatHistory("Summarize the given text concisely.");
        history.AddUserMessage(text);
        var result = await _chat.GetChatMessageContentAsync(history, cancellationToken: ct);
        return result.Content ?? string.Empty;
    }

    public async IAsyncEnumerable<string> StreamAsync(
        string prompt,
        [EnumeratorCancellation] CancellationToken ct = default)
    {
        var history = new ChatHistory();
        history.AddUserMessage(prompt);
        await foreach (var chunk in _chat.GetStreamingChatMessageContentsAsync(history, cancellationToken: ct))
            yield return chunk.Content ?? string.Empty;
    }
}

// DI registration
services.AddSingleton<IAiService, SemanticKernelAiService>();
```

---

## Error Handling

```csharp
try
{
    var result = await kernel.InvokeAsync(function, arguments);
}
catch (HttpOperationException ex) when (ex.StatusCode == HttpStatusCode.TooManyRequests)
{
    // 429 — retry with backoff (use Polly)
}
catch (HttpOperationException ex) when ((int?)ex.StatusCode >= 500)
{
    // Server error — retry
}
catch (KernelException ex)
{
    // SK-level error (planning failure, function not found, etc.)
    logger.LogError(ex, "Kernel error: {Message}", ex.Message);
}
```
