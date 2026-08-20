# Liquor-Delivery-Hub
Repository for https://replit.com/@patsfan612/Liquor-Delivery-Hub

## MCP servers

This repo is configured with five MCP servers for Claude Code via
[`.mcp.json`](.mcp.json): **Firecrawl**, **Playwright**, **Perplexity**,
**Glyph**, and **Chrome DevTools**.

See **[docs/MCP_SETUP.md](docs/MCP_SETUP.md)** for prerequisites, API keys, the
Glyph binary install, and how to verify everything is connected.

Quick start:

```bash
cp .env.example .env          # paste your Firecrawl + Perplexity keys
go install github.com/benmyles/glyph@latest   # one-time, for the Glyph server
set -a; source .env; set +a   # export keys
claude                        # launch, approve the servers, run /mcp to verify
```
