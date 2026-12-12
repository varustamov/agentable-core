# agentable-core

<img src="assets/banner.svg" width="100%" alt="agentable — agent-readiness auditing"/>

Python SDK and MCP server for [seo4agent.com](https://seo4agent.com) — agent-readiness auditing.

## Install

<img src="assets/mcp-demo.svg" width="100%" alt="MCP server demo"/>

```bash
pip install agentable-core
```

## MCP Server (Claude Desktop / Cursor / Windsurf)

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "agentable": {
      "command": "agentable-mcp",
      "env": {
        "AGENTABLE_TOKEN": "your_api_key"
      }
    }
  }
}
```

Create an API key at [seo4agent.com](https://seo4agent.com) → Settings. Audits are free for every signed-in user.

### Available MCP tools

| Tool | Description |
|------|-------------|
| `audit_url` | Audit a single URL for agent readiness |
| `bulk_audit` | Audit up to 50 URLs in parallel |
| `compare_urls` | Compare up to 8 URLs side by side |
| `get_leaderboard` | Public leaderboard of top agent-ready sites |

## Python SDK

```python
import asyncio
from agentable import AgentableClient

async def main():
    client = AgentableClient(token="your_api_key")
    
    # Single audit
    result = await client.audit("https://example.com")
    print(f"Level {result['level']} — {result['score_pct']}%")
    
    # Bulk audit
    results = await client.bulk_audit([
        "https://site1.com",
        "https://site2.com",
    ])
    
    # Compare
    comparison = await client.compare([
        "https://openai.com",
        "https://anthropic.com",
    ])

asyncio.run(main())
```

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `AGENTABLE_TOKEN` | — | API key from seo4agent.com → Settings |
| `AGENTABLE_BASE_URL` | `https://seo4agent.com` | API base URL |
