---
title: "Model Provider Options"
description: "Configuration options for different model providers"
topic-path: "typescript-sdk/models"
---

# Model Provider Options

## Provider Options

Inkeep Agents supports all [Vercel AI SDK provider options](https://ai-sdk.dev/providers/ai-sdk-providers/).

### How providerOptions works

`providerOptions` accepts two types of values:

* **Scalars** (`temperature`, `topP`, `maxOutputTokens`, `seed`, `maxDuration`) — standard generation parameters applied to every call
* **Objects** (`anthropic: {}`, `openai: {}`, `gateway: {}`, etc.) — provider-specific options for that provider

This means you can mix them freely:

```typescript
providerOptions: {
  temperature: 0.7,            // generation param
  anthropic: {                 // Anthropic-specific options
    thinking: { type: 'enabled', budgetTokens: 8000 }
  }
}
```

<Note>
  Constructor-level config (`baseURL`, `headers`, `resourceName`, `apiVersion`) is always specified at the top level of `providerOptions`, not nested under a provider key.
</Note>

### Complete Examples

**Basic configuration:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "anthropic/claude-sonnet-4-6",
        providerOptions: {
          maxOutputTokens: 4096,
          temperature: 0.7,
          topP: 0.95,
          seed: 12345,
          maxDuration: 30,
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "maxOutputTokens": 4096,
      "temperature": 0.7,
      "topP": 0.95,
      "seed": 12345,
      "maxDuration": 30
    }
    ```
  </Tab>
</Tabs>

**OpenAI with reasoning:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "openai/o1-preview",
        providerOptions: {
          openai: { reasoningEffort: 'medium' }, // 'low' | 'medium' | 'high'
          maxOutputTokens: 4096
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "openai": { "reasoningEffort": "medium" },
      "maxOutputTokens": 4096
    }
    ```
  </Tab>
</Tabs>

**Anthropic with thinking:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "anthropic/claude-sonnet-4-6",
        providerOptions: {
          anthropic: {
            thinking: { type: "adaptive" }
          }
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "anthropic": {
        "thinking": { "type": "adaptive" }
      }
    }
    ```
  </Tab>
</Tabs>

**Google with thinking:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "google/gemini-2.5-flash",
        providerOptions: {
          google: {
            thinkingConfig: { thinkingBudget: 8192, includeThoughts: true }
          },
          temperature: 0.7
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "google": {
        "thinkingConfig": { "thinkingBudget": 8192, "includeThoughts": true }
      },
      "temperature": 0.7
    }
    ```
  </Tab>
</Tabs>

**Controlling reasoning:**

Each provider exposes reasoning through `providerOptions` (see the examples above):

* **Anthropic** — `anthropic.thinking`
* **OpenAI** — `openai.reasoningEffort`
* **Google** — `google.thinkingConfig.thinkingBudget`

Default reasoning behavior varies by model. Claude 5 models and GPT-6.2 Sol reason by default. To reduce reasoning on GPT-6.2 Sol, set `providerOptions.openai.reasoningEffort` to `'low'`. Sol rejects `'none'`. See [Tuning Agents](/guides/agent-engineering/tuning-agents#control-reasoning) and the provider guides for [Anthropic](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), [OpenAI](https://developers.openai.com/api/docs/guides/reasoning), and [Google](https://ai.google.dev/gemini-api/docs/thinking).

**Vercel AI Gateway:**

When `AI_GATEWAY_API_KEY` is set, Anthropic, OpenAI, and Google models are automatically routed through [Vercel AI Gateway](https://ai-sdk.dev/providers/ai-sdk-providers/ai-gateway) for per-request cost tracking. No configuration changes are needed — your existing model strings work as-is. See [AI Gateway](#ai-gateway) below for fallback models, allowed providers, and advanced gateway configuration.

**Azure OpenAI:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "azure/my-gpt4-deployment",
        providerOptions: {
          resourceName: "my-azure-openai-resource",  // Required
          apiVersion: "2024-10-21",  // Optional
          temperature: 0.7
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "resourceName": "my-azure-openai-resource",
      "apiVersion": "2024-10-21",
      "temperature": 0.7
    }
    ```
  </Tab>
</Tabs>

<Note>
  Azure OpenAI **requires** either `resourceName` (for standard Azure OpenAI deployments) or `baseURL` (for custom endpoints) in `providerOptions`. The `AZURE_API_KEY` environment variable must be set for authentication. Note that only one Azure OpenAI resource can be used at a time since authentication is handled via a single environment variable.
</Note>

**Custom OpenAI-compatible provider:**

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "custom/my-custom-model",
        providerOptions: {
          baseURL: "https://api.example.com/v1",  // Required
          temperature: 0.7
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "baseUrl": "http://127.0.0.1:8090/v1",
      "temperature": 0.7
    }
    ```
  </Tab>
</Tabs>

<Note>
  Custom OpenAI-compatible providers **require** a base URL to be specified in `providerOptions.baseURL` or `providerOptions.baseUrl`. The `CUSTOM_LLM_API_KEY` environment variable will be automatically used for authentication if present.
</Note>

### Context Window Override

Inkeep uses a built-in input token limit for supported models. Set `providerOptions.contextWindowSize` to specify the input token limit for a custom model or override a built-in limit.

<Tabs>
  <Tab title="TypeScript">
    ```typescript
    models: {
      base: {
        model: "custom/my-model",
        providerOptions: {
          contextWindowSize: 100000,  // Maximum input tokens
          baseURL: "https://api.example.com/v1"
        }
      }
    }
    ```
  </Tab>

  <Tab title="JSON">
    ```json
    {
      "contextWindowSize": 100000,
      "baseUrl": "https://api.example.com/v1"
    }
    ```
  </Tab>
</Tabs>

<Note>
  Automatic compression uses the smaller of the input token limit, including any override, and a fixed 300,000-token budget. An artifact is oversized when it exceeds 30% of the model's input token limit. See [Conversation Memory](/typescript-sdk/memory#how-compression-works) for compression triggers and fallback settings.
</Note>

Anthropic charges higher rates for [Claude Haiku 5.5 prompts over 100,000 tokens](https://platform.claude.com/docs/en/about-claude/pricing#long-context-pricing). Set `contextWindowSize` to `100000` on that model to start compression sooner.
