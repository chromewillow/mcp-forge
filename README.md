# MCP Forge

A powerful MCP server generator for Smithery with Cursor IDE integration.

<a href="https://glama.ai/mcp/servers/@chromewillow/mcp-forge">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@chromewillow/mcp-forge/badge" alt="Forge MCP server" />
</a>

## Features

- Generate new MCP servers from templates
- Get Cursor IDE integration configurations
- Get deployment instructions for Smithery

## Templates

- **Basic**: Simple MCP server with an example tool
- **Web Search**: MCP server with web search capabilities
- **Database**: MCP server with PostgreSQL database interaction

## Installation

```bash
npm install
```

## Usage

```bash
npm start
```

## Integration with Cursor IDE

To integrate this MCP server with Cursor IDE, add the following configuration to your `~/.cursor/mcp.json` file:

```json
{
  "mcpServers": {
    "mcp-forge": {
      "command": "npx",
      "args": [
        "-y",
        "@smithery/cli@latest",
        "run",
        "@your-username/mcp-forge",
        "--config",
        "{}"
      ]
    }
  }
}
```

## Tools

### 1. Generate MCP Server

Generates a new MCP server with the specified configuration.

### 2. Get Cursor Integration

Provides integration code for Cursor IDE.

### 3. Deploy to Smithery

Gives instructions for deploying to Smithery.

## License

MIT