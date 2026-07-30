# MCP Integration with Azure AI Agents

This lab demonstrates two Model Context Protocol (MCP) integration patterns with Azure AI Agents.

## Project Overview

**MCP** is a standard for connecting AI models to external tools and resources via a client-server architecture. This project shows:

1. **Local MCP Server** (`Python/server.py`) - Exposes inventory management tools via MCP
2. **MCP Client Integration** (`Python/client.py`) - Connects to a local MCP server and uses tools with an Azure agent
3. **Remote MCP Tools** (`Python/agent.py`) - Configures an agent to use external MCP tools (e.g., from Microsoft Learn API)

## Directory Structure

```
Python/
├── server.py           # MCP server exposing inventory tools (get_inventory_levels, get_weekly_sales)
├── client.py           # MCP client connecting to server and orchestrating with Azure AI agent
├── agent.py            # Agent configuration using external/remote MCP tools
└── requirements.txt    # Dependencies
```

## Setup & Environment

### Prerequisites
- Azure AI project with PROJECT_ENDPOINT and MODEL_DEPLOYMENT_NAME in `.env`
- Python 3.8+
- Azure credentials (DefaultAzureCredential)

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Environment Variables
Create a `.env` file in the Python directory:
```
PROJECT_ENDPOINT=https://<region>.api.cognitive.microsoft.com
MODEL_DEPLOYMENT_NAME=<your-deployment>
```

## Running Each Component

### 1. Local MCP Server + Client (client.py)
```bash
# Terminal 1: Start the MCP server
python server.py

# Terminal 2: Run the client (connects to server via stdio)
python client.py
```
The client connects to the local server, retrieves available tools, and creates an agent to interact with inventory data.

### 2. Remote MCP Tools Agent (agent.py)
```bash
python agent.py
```
Creates an agent configured to use external MCP tools (e.g., `api-specs` from Microsoft Learn).

## Key Concepts

### MCP Tools
- **server.py** exposes two tools:
  - `get_inventory_levels()` → Returns stock levels for 10 products
  - `get_weekly_sales()` → Returns unit sales for each product

### Agent Patterns
- **PromptAgentDefinition** - Used to configure agents with instructions and tools
- **MCPTool** - Specifies an external MCP tool by server label/URL
- **FunctionTool** - Wraps functions discovered from an MCP server into agent tools

### Conversation Flow
1. Create agent with tool definitions
2. Create conversation thread
3. Send user input → agent processes with tool calls
4. Process tool call results
5. Return response to user

## Common Development Tasks

- **Add a new MCP tool**: Define function in `server.py`, then expose via `@mcp.tool()` decorator
- **Change agent instructions**: Modify the `instructions` field in `PromptAgentDefinition`
- **Switch MCP server URL**: Update `server_url` in `MCPTool` configuration
- **Handle tool approvals**: Process `McpApprovalResponse` items in the response stream
- **Debug tool calls**: Check agent response status and error details

## Dependencies

| Package | Purpose |
|---------|---------|
| `azure-ai-projects` | Azure AI Agents SDK |
| `azure-identity` | Azure authentication |
| `openai` | OpenAI client (Agents API) |
| `mcp` | Model Context Protocol support |
| `fastmcp` | Simplified MCP server framework |
| `uvicorn` | ASGI server (if using HTTP-based MCP) |
| `python-dotenv` | Environment configuration |

## Next Steps

- Extend the inventory MCP server with additional tools
- Create a multi-turn conversation loop in `agent.py`
- Integrate with CI/CD for agent versioning
