---
title: "Supported Models Reference"
description: "List of supported model providers and their API keys"
topic-path: "typescript-sdk/models"
---

# Supported Models Reference

## Supported Models

| Provider                     | Example Models                                                                                                                                                                                                                                                                                                                                     | API Key                        |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| **Anthropic**                | `anthropic/claude-opus-5-5`<br />`anthropic/claude-sonnet-5-5`<br />`anthropic/claude-haiku-5-5`<br />`anthropic/claude-sonnet-4-6`<br />`anthropic/claude-opus-4-8`<br />`anthropic/claude-opus-4-7`<br />`anthropic/claude-opus-4-6`<br />`anthropic/claude-haiku-4-5`                                                                           | `ANTHROPIC_API_KEY`            |
| **OpenAI**                   | `openai/gpt-6.2-sol`<br />`openai/gpt-6.1-terra`<br />`openai/gpt-6-luna`<br />`openai/gpt-5.5-pro`<br />`openai/gpt-5.5`<br />`openai/gpt-5.4-pro`<br />`openai/gpt-5.4`<br />`openai/gpt-5.4-mini`<br />`openai/gpt-5.4-nano`<br />`openai/gpt-5.2`<br />`openai/gpt-5.1`<br />`openai/gpt-4.1`<br />`openai/gpt-4.1-mini`<br />`openai/gpt-5`\* | `OPENAI_API_KEY`               |
| **Azure OpenAI**             | `azure/my-gpt4-deployment`<br />`azure/my-gpt35-deployment`                                                                                                                                                                                                                                                                                        | `AZURE_API_KEY`                |
| **Google**                   | `google/gemini-4-hydrogen`<br />`google/gemini-4-neon`<br />`google/gemini-3.5-flash-lite`<br />`google/gemini-3.1-pro-preview`<br />`google/gemini-3.5-flash`<br />`google/gemini-3.1-flash-lite`<br />`google/gemini-2.5-pro`<br />`google/gemini-2.5-flash`<br />`google/gemini-2.5-flash-lite`                                                 | `GOOGLE_GENERATIVE_AI_API_KEY` |
| **OpenRouter**               | `openrouter/anthropic/claude-sonnet-4-0`<br />`openrouter/meta-llama/llama-3.1-405b`                                                                                                                                                                                                                                                               | `OPENROUTER_API_KEY`           |
| **Gateway**                  | `gateway/openai/gpt-4.1-mini`                                                                                                                                                                                                                                                                                                                      | `AI_GATEWAY_API_KEY`           |
| **NVIDIA NIM**               | `nim/nvidia/llama-3.3-nemotron-super-49b-v1.5`<br />`nim/nvidia/nemotron-4-340b-instruct`                                                                                                                                                                                                                                                          | `NIM_API_KEY`                  |
| **Custom OpenAI-compatible** | `custom/my-custom-model`<br />`custom/llama-3-custom`                                                                                                                                                                                                                                                                                              | `CUSTOM_LLM_API_KEY`           |
| **Mock**                     | `mock/default`                                                                                                                                                                                                                                                                                                                                     | None required                  |

<Note>\*`openai/gpt-5`, `openai/gpt-5-mini`, and `openai/gpt-5-nano` require a verified OpenAI organization. If your organization is not yet verified, these models will not be available.</Note>

### Pinned vs Unpinned Models

A dated model ID such as `openai/gpt-5.5-2026-04-23` pins an exact version. A provider alias such as `openai/gpt-5.5` can point to a different version over time. Providers publish the available aliases and versions.

The TypeScript SDK also provides constants for common models:

```typescript
import { OPENAI_MODELS } from "@inkeep/agents-sdk";

models: {
  base: {
    model: OPENAI_MODELS.GPT_6_2_SOL,
  }
}
```
