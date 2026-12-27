# Inventory AI Assistant

The Inventory AI Assistant is an optional, **read-only** chat assistant inside the MVC application. It answers natural-language questions about inventory data and cannot create, update, or delete records.

## Runtime

- Provider: Google Gemini API
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/`
- SDK: none. The assistant calls `models/{model}:generateContent` over `HttpClient` with function declarations.
- Models, in the order they are tried (from `appsettings.json`):

| Setting | Default | Role |
| --- | --- | --- |
| `Gemini:Model` | `gemini-3.1-flash-lite` | first attempt |
| `Gemini:FallbackModel` | `gemini-3.5-flash-lite` | used when the first model is unavailable or overloaded |
| `Gemini:BackupModel` | `gemini-3.8-flash` | last attempt before the assistant answers from the local forecast only |

## Configuration

The key is read from `Gemini:ApiKey` in configuration, or from the `GEMINI_API_KEY` environment variable when that setting is empty. Never commit the key.

```bash
dotnet user-secrets set "Gemini:ApiKey" "YOUR_GEMINI_API_KEY" --project InventoryManagementSystem/InventoryManagementSystem.csproj
```

For a container, pass it as an environment variable:

```bash
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
docker compose up --build
```

Without a key the assistant still renders, but it reports that it is not configured and answers from the local data it can reach without a model. The rest of the application is unaffected.

## Where it appears

- Route: `/InventoryAi`
- Access: users in the **Admin** or **Manager** role. Employees do not see it.
- The page posts the conversation to `InventoryAiController.Ask` with an antiforgery token and keeps the last few messages as context.

## What it can answer

The assistant exposes read-only functions over the existing services and repositories:

- low-stock products and their thresholds
- current stock for a named product
- sales summaries for a number of days
- purchase summaries for a number of days
- recent stock movements
- suppliers, customers and categories

Every function reads through `IUnitOfWork`; none of them writes. The assistant is instructed to answer only from the returned data and to say when a question is outside inventory.

## Failure behaviour

- If the primary model returns an error or times out, the request moves to the fallback and then the backup model.
- If all three fail, the assistant returns a local answer built from the ML.NET forecast summarizer and the low-stock data, and says the model was unavailable.
- Requests are cancelled with the page request; a cancelled request falls back to the same local answer instead of failing.

## Data sent to Gemini

Only the user's question, the last few messages of the conversation, and the data returned by the read-only functions are sent. No credentials, connection strings, or user records beyond what a question asks for are included.
