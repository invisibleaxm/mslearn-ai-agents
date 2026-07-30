# MCP Integration — Code Walkthrough

This file explains `server.py` and `client.py` in plain English, and covers your options for building production-grade MCP servers.

---

# Part 1: `server.py` — The MCP Server

## What Is a Server in This Context?

In normal web development, a "server" listens on a port and responds to HTTP requests. An MCP server is similar in concept but simpler in this lab — it exposes **named tools** (functions) that an AI agent can discover and call. The agent doesn't call your Python functions directly; it asks the MCP server to call them on its behalf.

## How `server.py` Works

### The framework: FastMCP

```python
from fastmcp import FastMCP
mcp = FastMCP(name="Inventory")
```

`FastMCP` is a lightweight Python library that handles all the MCP protocol plumbing for you. Creating an instance with a name is all you need to get a working server skeleton. Under the hood it manages:
- Tool discovery (answering `list_tools` requests from the client)
- Tool dispatch (receiving a `call_tool` request and routing it to the right Python function)
- Serializing results back to JSON for the client

### Registering a tool with `@mcp.tool()`

```python
@mcp.tool()
def get_inventory_levels() -> dict:
    """Returns current inventory for all products."""
    return { "Moisturizer": 6, "Shampoo": 8, ... }
```

The `@mcp.tool()` line is a **decorator** — a Python shorthand that wraps your function with extra behaviour. Here it registers `get_inventory_levels` with the MCP server so it becomes discoverable and callable by clients. Three things get picked up automatically:

| Thing | Where it comes from |
|-------|---------------------|
| Tool name | The function name (`get_inventory_levels`) |
| Tool description | The docstring (`"""Returns current..."""`) |
| Input/output schema | Python type hints (`-> dict`) |

This is why the docstring matters — it's what the Azure AI agent reads to decide *when* to call this tool. Write it like you're explaining it to a non-technical person, because the LLM is reading it.

### Running the server

```python
mcp.run(show_banner=False)
```

This starts the event loop and begins listening for requests. In this lab it uses **stdio transport** (standard input/output pipes), which is why `client.py` launches `server.py` as a subprocess and pipes data to/from it. `show_banner=False` just suppresses a startup message.

### Adding your own tool — the pattern

Any function you want the agent to be able to call follows this template:

```python
@mcp.tool()
def your_tool_name(param1: str, param2: int) -> dict:
    """One clear sentence describing what this tool does and when to use it."""
    # your logic here — call a database, an API, a file, anything
    return {"result": "some value"}
```

The type hints (`str`, `int`, `dict`) matter — FastMCP uses them to generate a JSON schema that tells the agent what arguments to pass.

---

# Part 2: `client.py` — The MCP Client

This file explains `client.py` in plain English, section by section.

---

## The Big Picture

This file does three things:
1. **Starts a local MCP server** (`server.py`) as a subprocess
2. **Connects to it** to discover what tools it offers
3. **Creates an Azure AI agent** that can call those tools when answering your questions

Think of it like hiring an assistant (the agent) who has access to a toolbox (the MCP server). You ask a question, the assistant decides which tool to use, fetches the data, and gives you an answer.

---

## Imports

```python
import asyncio   # lets Python run things concurrently (without blocking)
import json      # reads/writes JSON-formatted data
```

- `async`/`await` is Python's way of saying "do this, but don't freeze the whole program while waiting." It's used throughout because network calls take time.
- `AsyncExitStack` is a Python helper that ensures resources (like the server process and network session) are properly closed even if something crashes.

---

## `connect_to_server()`

This function starts `server.py` as a **child process** and opens a communication channel to it.

```python
server_params = StdioServerParameters(command="python", args=["server.py"])
```

- "stdio" = standard input/output — basically a pipe where the client types into one end and `server.py` reads from the other.

```python
stdio_transport = await exit_stack.enter_async_context(stdio_client(server_params))
stdio, write = stdio_transport
```

- `stdio` = the pipe to **read** from `server.py`
- `write` = the pipe to **write** to `server.py`
- `exit_stack` tracks this connection so it gets cleaned up later automatically.

```python
session = await exit_stack.enter_async_context(ClientSession(stdio, write))
await session.initialize()
```

- `ClientSession` wraps those pipes into a proper MCP conversation.
- `initialize()` does the handshake — "hello server, what tools do you have?"

```python
response = await session.list_tools()
```

Asks the server for its tool list. `server.py` replies with `get_inventory_levels` and `get_weekly_sales`.

---

## `chat_loop()`

This is the main logic. It runs inside a `with` block that acts like an automatic "close everything when done" wrapper.

### Building tool wrappers

```python
def make_tool_func(tool_name):
    async def tool_func(**kwargs):
        result = await session.call_tool(tool_name, kwargs)
        return result
    tool_func.__name__ = tool_name
    return tool_func
```

This is a **factory function** — a function that creates other functions. For each tool the server has, it generates a Python async function that, when called, sends a request to `server.py` and returns the result. `**kwargs` means "accept any keyword arguments."

```python
functions_dict = {tool.name: make_tool_func(tool.name) for tool in tools}
```

Builds a dictionary like `{"get_inventory_levels": <function>, "get_weekly_sales": <function>}` so you can look up the right function by name later.

### Registering tools with the agent

```python
function_tool = FunctionTool(name=tool.name, description=tool.description, ...)
```

This tells the Azure AI agent *what tools exist and what they do*. The agent uses the `description` to decide when to call each tool — it doesn't see the actual Python code, just the metadata.

### Creating the agent

```python
agent = project_client.agents.create_version(
    agent_name="inventory-agent",
    definition=PromptAgentDefinition(
        model=model_deployment,
        instructions="...Recommend restock if inventory < 10 and weekly sales > 15...",
        tools=mcp_function_tools
    )
)
```

- `model_deployment` is the LLM (e.g., GPT-4o) that powers the agent's reasoning.
- `instructions` is the system prompt — the "rules of engagement" baked in before any user messages.
- `tools` is the list of `FunctionTool` objects so the agent knows what it can call.

### The conversation loop

```python
while True:
    user_input = input("USER: ")
```

Loops forever asking for input. Type `quit` to break out.

```python
openai_client.conversations.items.create(...)  # adds your message to the thread
response = openai_client.responses.create(...)  # asks the agent to respond
```

The agent may not answer directly. Instead it might reply with a **function call** — saying "I need to call `get_inventory_levels` before I can answer."

```python
for item in response.output:
    if item.type == "function_call":
        function_name = item.name
        kwargs = json.loads(item.arguments)         # parse the args the agent wants to pass
        required_function = functions_dict.get(function_name)
        output = await required_function(**kwargs)  # actually call server.py
        input_list.append(FunctionCallOutput(..., output=output.content[0].text))
```

This loop:
1. Finds every function call the agent requested
2. Executes the real function (which calls `server.py` via MCP)
3. Packages the result into `input_list` to send back

```python
if input_list:
    response = openai_client.responses.create(input=input_list, previous_response_id=response.id, ...)
print(f"Agent response: {response.output_text}")
```

Sends the tool results back to the agent so it can compose the final human-readable answer. `previous_response_id` links this reply to the prior exchange so the agent has full context.

---

## `main()` and the entry point

```python
async def main():
    exit_stack = AsyncExitStack()
    try:
        session = await connect_to_server(exit_stack)
        await chat_loop(session)
    finally:
        await exit_stack.aclose()   # always clean up, even on error

if __name__ == "__main__":
    asyncio.run(main())
```

- `if __name__ == "__main__"` — Python only runs this block when you directly execute the file (not when it's imported by something else).
- `asyncio.run(main())` — kicks off the async machinery. Think of it as "start the engine."
- The `try/finally` guarantees the server subprocess and MCP session are shut down even if an exception is thrown.

---

## Data Flow Summary

```
You type a question
    → added to the Azure conversation thread
    → Azure agent (LLM) reasons about it
    → agent issues a function_call (e.g. get_inventory_levels)
    → client.py calls server.py via MCP
    → server.py returns the data
    → client.py sends that data back to the agent
    → agent composes a final answer using the data
    → printed to your terminal
```

---

# Part 3: Taking MCP to Production

The lab uses **stdio transport** — the client and server run on the same machine and talk through pipes. That works for local dev but doesn't scale. In production you need the server to be a standalone service reachable over HTTP. Here's how to think about your options.

---

## Transport: stdio vs HTTP (SSE / Streamable HTTP)

| Transport | What it means | When to use it |
|-----------|--------------|----------------|
| **stdio** | Client spawns the server as a subprocess; they share stdin/stdout | Local dev and labs only |
| **SSE (Server-Sent Events)** | Server runs as an HTTP service; client connects over the network | Production — any hosted platform |
| **Streamable HTTP** | Newer MCP spec; bidirectional over HTTP | Production — same as SSE but more capable |

Switching FastMCP from stdio to HTTP is one line:

```python
# Instead of: mcp.run()
mcp.run(transport="sse", host="0.0.0.0", port=8000)
```

Your `MCPTool` in `agent.py` already shows this pattern — it points at a URL (`https://learn.microsoft.com/api/mcp`) rather than spawning a process. That's the production model.

---

## Option 1: Azure Container Apps (Recommended starting point)

**Best for**: a custom Python/FastMCP server you want to host cheaply and scale automatically.

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install fastmcp uvicorn
COPY server.py .
CMD ["python", "server.py"]
```

```python
# server.py — production mode
mcp.run(transport="sse", host="0.0.0.0", port=8000)
```

Deploy with:
```bash
az containerapp up --name my-mcp-server --source . --ingress external --target-port 8000
```

**Why Container Apps**: scales to zero (free when idle), no infra to manage, built-in HTTPS, easy managed identity support for calling other Azure services from inside your tools.

---

## Option 2: Azure Functions (Python)

**Best for**: event-driven or infrequently called tools where you want pay-per-execution pricing.

Azure Functions doesn't have a native MCP host, but you can run FastMCP inside a Function using its HTTP trigger:

```python
# function_app.py
import azure.functions as func
from fastmcp import FastMCP

app = func.FunctionApp()
mcp = FastMCP(name="MyTools")

@mcp.tool()
def my_tool() -> dict:
    return {"value": 42}

@app.function_name("mcp")
@app.route(route="mcp/{*path}", methods=["GET", "POST"])
async def mcp_handler(req: func.HttpRequest) -> func.HttpResponse:
    # delegate to FastMCP's ASGI handler
    ...
```

This is more involved to wire up — Container Apps is easier unless you already have a Functions codebase.

**Can you write it in PowerShell?** Yes — Azure Functions supports PowerShell. However, FastMCP and all MCP SDKs are Python/TypeScript/Go only today. In PowerShell you would need to manually implement the MCP JSON-RPC protocol, which is significant work. Stick to Python or Node.js for MCP servers.

---

## Option 3: Azure AI Foundry (Hosted Agent Tools)

**Best for**: tools that are tightly coupled to an AI Foundry project — e.g., tools that query your own vector indexes, grounding data, or evaluation pipelines.

Foundry lets you attach tools directly to an agent definition without running your own MCP server. The trade-off is that you're inside the Foundry ecosystem rather than the open MCP standard. For tools that need to reach *external* systems (databases, APIs, SaaS), a standalone MCP server (Container Apps or Functions) is more flexible.

---

## Option 4: Node.js / TypeScript MCP Server

**Best for**: teams who prefer TypeScript, or tools that need to integrate with the npm ecosystem.

The official MCP TypeScript SDK (`@modelcontextprotocol/sdk`) is the reference implementation:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new McpServer({ name: "MyServer", version: "1.0.0" });

server.tool("get_data", "Fetches data from our system", {}, async () => {
    return { content: [{ type: "text", text: JSON.stringify({ value: 42 }) }] };
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

Swap `StdioServerTransport` for `SSEServerTransport` to go HTTP. Deploy as a Container App the same way as above.

---

## Security Considerations for Production MCP Servers

When your MCP server is publicly reachable, treat it like any other API:

- **Authentication**: require a bearer token or API key on every request; the MCP spec supports passing headers from the client. In Azure, use **Managed Identity** so your server can call downstream services (SQL, Key Vault, etc.) without storing secrets.
- **Authorization**: validate that the calling agent is allowed to invoke a given tool — don't expose admin tools to all callers.
- **Input validation**: the LLM constructs the arguments your tool receives. Treat all inputs as untrusted. Validate types and ranges before passing them to a database or API.
- **`require_approval`**: as shown in `agent.py`, set `require_approval="always"` for any tool with side effects (writes, deletes, sends). This forces a human confirmation step before the tool runs.
- **Limit tool surface area**: expose only what the agent actually needs. Fewer tools = smaller attack surface and more predictable agent behaviour.

---

## Choosing a Platform — Quick Decision Guide

```
Does your tool need to run longer than 10 minutes?
  → YES → Container Apps
  → NO  → Azure Functions (cheaper for infrequent calls)

Do you need to scale to zero completely (zero cost when idle)?
  → YES → Azure Functions or Container Apps (with scale-to-zero enabled)

Are you already in the Foundry/AI Studio ecosystem?
  → YES → consider Foundry-native tools first, MCP for external integrations

Do you need tight integration with npm / Node packages?
  → YES → TypeScript MCP server on Container Apps

Everything else?
  → Python + FastMCP + Container Apps is the simplest path
```
