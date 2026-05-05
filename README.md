# Pricing Advisor Skill

AI pricing strategist for Claude Code, backed by live data from 146 SaaS companies via the [Tanso Data Lab](https://data.tansohq.com) MCP server.

## Install

```bash
mkdir -p ~/.claude/skills/pricing-advisor && curl -sL https://data.tansohq.com/pricing-advisor.md -o ~/.claude/skills/pricing-advisor/SKILL.md
```

Then use `/pricing-advisor` in Claude Code.

## MCP Server (recommended)

For live pricing data, add the Data Lab MCP server to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "pricing-data-lab": {
      "type": "url",
      "url": "https://data.tansohq.com/api/mcp"
    }
  }
}
```

No authentication required.

## What it does

- Design pricing models for new products
- Run competitive analysis against 146 tracked companies
- Audit existing pricing for gaps and opportunities
- Research pricing patterns by category, model type, or AI packaging strategy

## Links

- [Data Lab](https://data.tansohq.com)
- [Tanso](https://tansohq.com)
