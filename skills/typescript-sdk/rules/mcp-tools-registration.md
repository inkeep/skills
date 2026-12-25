---
title: "Registering MCP Servers as Tools"
description: "How to register and configure MCP tools for your agents"
topic-path: "typescript-sdk/tools/mcp-tools"
---

# Registering MCP Servers as Tools

MCP tools connect to external MCP servers, enabling integration with a wide ecosystem of tools and services. Registering them as tools is a two step process:

### Step 1: Get an MCP server URL

You need access to an MCP server before you can use its tools. Learn about connecting to Native servers, using Composio, using Gram, or building Custom servers in the [MCP Servers tutorial](/guides/mcp-servers/overview).

Set `serverUrl` to the final endpoint. Use HTTPS for remote servers. A local development server can use HTTP on `localhost`. To protect credentials, Streamable HTTP and SSE clients refuse redirects to a different host or port.

### Step 2: Register the MCP server as a tool in your agent

```typescript
import { subAgent, mcpTool } from "@inkeep/agents-sdk";

// Register an existing MCP server as a tool
const knowledgeBaseTool = mcpTool({
  id: "knowledge-base-tool",
  name: "knowledge_base",
  description: "Search the company knowledge base for information",
  serverUrl: "https://kb.yourcompany.com/mcp", // URL of your deployed MCP server
});

const qaAgent = subAgent({
  id: "qa-agent",
  name: "QA Agent",
  description: "Responsible for answering questions about the company knowledge base.",
  prompt: `You are a Question-Answer agent that can answer questions about the company knowledge base. You have access to the knowledge base tool to search for information.`,
  canUse: () => [knowledgeBaseTool],
});
```

## Custom Usage Instructions

You can provide custom instructions for how agents should use tools from an MCP server by adding a `prompt` field:

```typescript
import { mcpTool } from "@inkeep/agents-sdk";

const weatherTool = mcpTool({
  id: "weather-tool",
  name: "weather_api",
  description: "Get current weather information",
  serverUrl: "https://weather.example.com/mcp",
  prompt: `When using weather tools, always ask for the user's location first if not provided. 
           Format temperature responses in both Celsius and Fahrenheit for better user experience.
           Include weather alerts if any severe conditions are detected.`,
});
```

The custom prompt is provided to agents as usage guidelines for all tools from this server, helping them understand the specific context and best practices for using these tools.

## Tool Output Pipelines

MCP tool outputs can be passed directly as inputs to subsequent tools — including other MCP tools or function tools — without creating an artifact in between. Agents handle this automatically when tools are designed for sequential use.

For example, a search MCP tool's results can be passed directly into a content extraction MCP tool, with the intermediate data never surfacing to the user. See [Function Tools — Tool Output Pipelines](/typescript-sdk/tools/function-tools#tool-output-pipelines) for more detail on designing pipeline-friendly tools.
