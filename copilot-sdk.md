# GitHub Copilot SDK - Complete Documentation

> **Status**: Technical Preview
> **Repository**: [github/copilot-sdk](https://github.com/github/copilot-sdk)
> **License**: MIT

---

## Overview

The GitHub Copilot SDK is a multi-platform SDK that exposes the same agentic engine behind Copilot CLI as a programmable interface. It enables developers to embed Copilot's agentic workflows directly into their applications.

```
Agents for every app.
Embed Copilot's agentic workflows in your application.
```

### Key Capabilities

- **Production-tested agent runtime** - The same engine powering Copilot CLI
- **No orchestration needed** - Copilot handles planning, tool invocation, and file edits
- **Multi-language support** - Available for TypeScript/Node.js, Python, Go, and .NET
- **Custom tools** - Define your own tools that Copilot can invoke
- **MCP integration** - Connect to Model Context Protocol servers for extended capabilities
- **Streaming** - Real-time response streaming support

---

## Architecture

All SDKs communicate with the Copilot CLI server via JSON-RPC:

```
┌─────────────────────┐
│  Your Application   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│     SDK Client      │
└──────────┬──────────┘
           │ JSON-RPC
           ▼
┌─────────────────────┐
│  Copilot CLI        │
│  (server mode)      │
└─────────────────────┘
```

The SDK manages the CLI process lifecycle automatically. You can also connect to an external CLI server for more control.

---

## Installation

### Prerequisites

- **GitHub Copilot CLI** installed and authenticated ([Installation Guide](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli))
- **GitHub Copilot subscription** (required for API access)

Verify CLI installation:

```bash
copilot --version
```

### Node.js / TypeScript

```bash
npm install @github/copilot-sdk
```

### Python

```bash
pip install github-copilot-sdk
```

### Go

```bash
go get github.com/github/copilot-sdk/go
```

### .NET

```bash
dotnet add package GitHub.Copilot.SDK
```

---

## Quick Start

### Step 1: Send Your First Message

**TypeScript:**

```typescript
import { CopilotClient } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({ model: "gpt-4.1" });

const response = await session.sendAndWait({ prompt: "What is 2 + 2?" });
console.log(response?.data.content);

await client.stop();
process.exit(0);
```

**Python:**

```python
import asyncio
from copilot import CopilotClient

async def main():
    client = CopilotClient()
    await client.start()

    session = await client.create_session({"model": "gpt-4.1"})
    response = await session.send_and_wait({"prompt": "What is 2 + 2?"})

    print(response.data.content)

    await client.stop()

asyncio.run(main())
```

**Go:**

```go
package main

import (
    "fmt"
    "log"
    "os"

    copilot "github.com/github/copilot-sdk/go"
)

func main() {
    client := copilot.NewClient(nil)
    if err := client.Start(); err != nil {
        log.Fatal(err)
    }
    defer client.Stop()

    session, err := client.CreateSession(&copilot.SessionConfig{Model: "gpt-4.1"})
    if err != nil {
        log.Fatal(err)
    }

    response, err := session.SendAndWait(copilot.MessageOptions{Prompt: "What is 2 + 2?"}, 0)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Println(*response.Data.Content)
    os.Exit(0)
}
```

**.NET:**

```csharp
using GitHub.Copilot.SDK;

await using var client = new CopilotClient();
await using var session = await client.CreateSessionAsync(new SessionConfig { Model = "gpt-4.1" });

var response = await session.SendAndWaitAsync(new MessageOptions { Prompt = "What is 2 + 2?" });
Console.WriteLine(response?.Data.Content);
```

---

## Core Concepts

### CopilotClient

The main entry point for all SDK operations. Manages the connection to the Copilot CLI server.

```typescript
import { CopilotClient } from "@github/copilot-sdk";

// Default configuration - automatically manages CLI process
const client = new CopilotClient();

// Or connect to external CLI server
const client = new CopilotClient({
    cliUrl: "localhost:4321"
});
```

### Sessions

Sessions represent independent conversations with context and history.

```typescript
// Create a new session
const session = await client.createSession({
    model: "gpt-4.1",
    streaming: true,
    sessionId: "user-123-chat" // Optional custom ID
});

// Use the session
const response = await session.sendAndWait({ prompt: "Hello!" });

// Destroy when done
await session.destroy();
```

### Supported Models

All models available via Copilot CLI are supported. The SDK also exposes a method to query available models at runtime.

Common models include:
- `gpt-4.1`
- `gpt-5`
- `claude-sonnet-4.5`

---

## Streaming Responses

Enable real-time response streaming for better user experience:

```typescript
import { CopilotClient, SessionEvent } from "@github/copilot-sdk";

const client = new CopilotClient();
const session = await client.createSession({
    model: "gpt-4.1",
    streaming: true,
});

// Listen for response chunks
session.on((event: SessionEvent) => {
    if (event.type === "assistant.message_delta") {
        process.stdout.write(event.data.deltaContent);
    }
    if (event.type === "session.idle") {
        console.log(); // New line when done
    }
});

await session.sendAndWait({ prompt: "Tell me a short joke" });

await client.stop();
```

### Event Types

| Event Type | Description |
|------------|-------------|
| `assistant.message_delta` | Partial response content |
| `assistant.message` | Complete message |
| `session.idle` | Session finished processing |
| `tool.execution_start` | Tool invocation started |
| `tool.execution_complete` | Tool invocation completed |

---

## Custom Tools

Define tools that Copilot can call to extend its capabilities:

### TypeScript

```typescript
import { CopilotClient, defineTool, SessionEvent } from "@github/copilot-sdk";

// Define a tool
const getWeather = defineTool("get_weather", {
    description: "Get the current weather for a city",
    parameters: {
        type: "object",
        properties: {
            city: { type: "string", description: "The city name" },
        },
        required: ["city"],
    },
    handler: async (args: { city: string }) => {
        const { city } = args;
        // Your implementation here
        const temp = Math.floor(Math.random() * 30) + 50;
        return { city, temperature: `${temp}°F`, condition: "sunny" };
    },
});

// Use tools in a session
const session = await client.createSession({
    model: "gpt-4.1",
    tools: [getWeather],
});
```

### Python

```python
from copilot.tools import define_tool

@define_tool(description="Get the current weather for a city")
async def get_weather(params: dict) -> dict:
    city = params["city"]
    temp = random.randint(50, 80)
    return {"city": city, "temperature": f"{temp}°F", "condition": "sunny"}

session = await client.create_session({
    "model": "gpt-4.1",
    "tools": [get_weather],
})
```

### Go

```go
type WeatherParams struct {
    City string `json:"city" jsonschema:"The city name"`
}

type WeatherResult struct {
    City        string `json:"city"`
    Temperature string `json:"temperature"`
    Condition   string `json:"condition"`
}

getWeather := copilot.DefineTool(
    "get_weather",
    "Get the current weather for a city",
    func(params WeatherParams, inv copilot.ToolInvocation) (WeatherResult, error) {
        temp := rand.Intn(30) + 50
        return WeatherResult{
            City:        params.City,
            Temperature: fmt.Sprintf("%d°F", temp),
            Condition:   "sunny",
        }, nil
    },
)
```

### How Tools Work

1. **What the tool does** (description)
2. **What parameters it needs** (schema)
3. **What code to run** (handler)

When Copilot calls your tool:
1. Copilot sends a tool call request with the parameters
2. The SDK runs your handler function
3. The result is sent back to Copilot
4. Copilot incorporates the result into its response

---

## MCP Server Integration

Connect to Model Context Protocol servers for pre-built tool capabilities:

```typescript
const session = await client.createSession({
    mcpServers: {
        github: {
            type: "http",
            url: "https://api.githubcopilot.com/mcp/",
        },
    },
});
```

### GitHub MCP Server

The GitHub MCP Server provides access to:
- Repository information
- Issues and pull requests
- File operations
- Git operations

Learn more: [GitHub MCP Server Documentation](https://github.com/github/github-mcp-server)

---

## Custom Agents

Define specialized AI personas for specific tasks:

```typescript
const session = await client.createSession({
    customAgents: [{
        name: "pr-reviewer",
        displayName: "PR Reviewer",
        description: "Reviews pull requests for best practices",
        prompt: "You are an expert code reviewer. Focus on security, performance, and maintainability.",
    }],
});
```

---

## System Message Customization

Control the AI's behavior and personality:

```typescript
const session = await client.createSession({
    systemMessage: {
        content: "You are a helpful assistant for our engineering team. Always be concise.",
    },
});
```

---

## Session Management

### Multiple Sessions

Run multiple independent conversations simultaneously:

```typescript
const client = new CopilotClient();
await client.start();

// Create multiple sessions with different models
const session1 = await client.createSession({ model: "gpt-5" });
const session2 = await client.createSession({ model: "claude-sonnet-4.5" });

// Each maintains its own context
await session1.sendAndWait({ prompt: "You are helping with Python" });
await session2.sendAndWait({ prompt: "You are helping with TypeScript" });

// Clean up
await session1.destroy();
await session2.destroy();
await client.stop();
```

### Session Persistence

Save and restore sessions across application restarts:

```typescript
// Create with custom ID
const session = await client.createSession({
    sessionId: "user-123-conversation",
    model: "gpt-5",
});

await session.sendAndWait({ prompt: "Let's discuss TypeScript generics" });
await session.destroy();

// Later, resume the session
const resumedSession = await client.resumeSession("user-123-conversation");
await resumedSession.sendAndWait({ prompt: "What were we discussing?" });
// AI remembers the previous context
```

### Listing & Deleting Sessions

```typescript
// List all sessions
const sessions = await client.listSessions();
console.log(sessions);
// [{ sessionId: "user-123-conversation", ... }, ...]

// Delete a specific session
await client.deleteSession("user-123-conversation");
```

### Getting Session History

```typescript
const messages = await session.getMessages();
for (const msg of messages) {
    console.log(`[${msg.type}]`, msg.data);
}
```

---

## Error Handling

### Basic Pattern

```typescript
const client = new CopilotClient();

try {
    await client.start();
    const session = await client.createSession({ model: "gpt-5" });

    const response = await session.sendAndWait({ prompt: "Hello!" });
    console.log(response?.data.content);

    await session.destroy();
} catch (error) {
    console.error("Error:", error.message);
} finally {
    await client.stop();
}
```

### Handling Specific Errors

```typescript
try {
    await client.start();
} catch (error) {
    if (error.message.includes("ENOENT")) {
        console.error("Copilot CLI not found. Please install it first.");
    } else if (error.message.includes("ECONNREFUSED")) {
        console.error("Could not connect to Copilot CLI server.");
    } else {
        console.error("Unexpected error:", error.message);
    }
}
```

### Timeout Handling

```typescript
try {
    // sendAndWait with timeout (in milliseconds)
    const response = await session.sendAndWait(
        { prompt: "Complex question..." },
        30000 // 30 second timeout
    );
} catch (error) {
    if (error.message.includes("timeout")) {
        console.error("Request timed out");
    }
}
```

### Aborting Requests

```typescript
// Start a request
session.send({ prompt: "Write a very long story..." });

// Abort it after some condition
setTimeout(async () => {
    await session.abort();
    console.log("Request aborted");
}, 5000);
```

### Graceful Shutdown

```typescript
process.on("SIGINT", async () => {
    console.log("Shutting down...");

    const errors = await client.stop();
    if (errors.length > 0) {
        console.error("Cleanup errors:", errors);
    }

    process.exit(0);
});
```

### Force Stop

```typescript
const stopPromise = client.stop();
const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("Timeout")), 5000)
);

try {
    await Promise.race([stopPromise, timeout]);
} catch {
    console.log("Forcing stop...");
    await client.forceStop();
}
```

---

## External CLI Server Mode

For debugging, resource sharing, or custom environments:

### Running the CLI in Server Mode

```bash
copilot --server --port 4321
```

### Connecting from SDK

```typescript
const client = new CopilotClient({
    cliUrl: "localhost:4321"
});

// Use the client normally
const session = await client.createSession();
```

> **Note:** When `cliUrl` is provided, the SDK will not spawn or manage a CLI process—it will only connect to the existing server.

---

## Default Tool Configuration

By default, the SDK operates with `--allow-all` enabled, granting access to:
- File system operations
- Git operations
- Web requests
- All first-party tools

You can customize tool availability through SDK client options.

---

## Billing & Subscription

| Question | Answer |
|----------|--------|
| **Subscription required?** | Yes, a GitHub Copilot subscription is required |
| **Billing model** | Same as Copilot CLI - based on premium request quota |
| **BYOK support** | Yes, you can configure your own encryption keys |

See: [GitHub Copilot pricing](https://github.com/features/copilot#pricing) and [Copilot requests documentation](https://docs.github.com/en/copilot/concepts/billing/copilot-requests)

---

## Practical Recipes

### Managing Local Files

Use Copilot to organize files by metadata:

```typescript
const session = await client.createSession({ model: "gpt-5" });

session.on((event) => {
    switch (event.type) {
        case "assistant.message":
            console.log(`\nCopilot: ${event.data.content}`);
            break;
        case "tool.execution_start":
            console.log(`  → Running: ${event.data.toolName}`);
            break;
    }
});

await session.sendAndWait({
    prompt: `
Analyze the files in "${targetFolder}" and organize them into subfolders.
1. First, list all files and their metadata
2. Preview grouping by file extension
3. Create appropriate subfolders
4. Move each file to its appropriate subfolder

Please confirm before moving any files.
`,
});
```

### PR Visualization

Generate charts from GitHub PR data:

```typescript
const session = await client.createSession({
    model: "gpt-5",
    systemMessage: {
        content: `
You are analyzing pull requests for: ${owner}/${repoName}
Use the GitHub MCP Server tools to fetch PR data.
Save any generated images to the current directory.
`,
    },
});

await session.sendAndWait({
    prompt: `
Fetch the open pull requests for ${owner}/${repoName}.
Calculate the age of each PR in days.
Generate a bar chart showing the distribution of PR ages.
Save the chart as "pr-age-chart.png".
`,
});
```

---

## Integration with YouCode IDE

The Copilot SDK is an excellent foundation for building AI-powered IDE features. Key integration points for YouCode:

### Editor Integration

```typescript
// Create a dedicated session for the IDE
const ideSession = await client.createSession({
    model: "gpt-4.1",
    streaming: true,
    systemMessage: {
        content: "You are an AI coding assistant integrated into the YouCode IDE. Help users with code completion, refactoring, and debugging.",
    },
});
```

### Custom IDE Tools

```typescript
// Define IDE-specific tools
const openFile = defineTool("open_file", {
    description: "Open a file in the editor",
    parameters: {
        type: "object",
        properties: {
            path: { type: "string", description: "File path to open" },
            line: { type: "number", description: "Line number to jump to" },
        },
        required: ["path"],
    },
    handler: async ({ path, line }) => {
        // Integrate with YouCode editor API
        await youCodeEditor.openFile(path, line);
        return { success: true };
    },
});

const runTests = defineTool("run_tests", {
    description: "Run unit tests for the current project",
    parameters: {
        type: "object",
        properties: {
            pattern: { type: "string", description: "Test file pattern" },
        },
    },
    handler: async ({ pattern }) => {
        const results = await youCodeTestRunner.run(pattern);
        return results;
    },
});
```

### Workbench Integration

Following VS Code's architecture patterns:
- Use dependency injection for services
- Contribute to registries and extension points
- Follow the layered architecture (base → platform → editor → workbench)

---

## Resources

- **[Getting Started Guide](https://github.com/github/copilot-sdk/blob/main/docs/getting-started.md)** - Full tutorial
- **[Cookbook](https://github.com/github/copilot-sdk/blob/main/cookbook/README.md)** - Practical recipes
- **[Samples](https://github.com/github/copilot-sdk/blob/main/samples/README.md)** - Video walkthroughs
- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** - GitHub integration
- **[MCP Servers Directory](https://github.com/modelcontextprotocol/servers)** - More MCP servers
- **[Copilot SDK Custom Instructions](https://github.com/github/awesome-copilot/blob/main/collections/copilot-sdk.md)** - Speed up SDK development

---

## FAQ

**Is the SDK production-ready?**
The SDK is currently in Technical Preview. It's functional for development and testing but may not be suitable for production use.

**How do I report issues?**
Use the [GitHub Issues](https://github.com/github/copilot-sdk/issues) page.

---

> **YouCode Vision**: This SDK documentation serves as the foundation for integrating Copilot's agentic capabilities into the YouCode IDE, enabling a next-generation AI-powered development experience.
