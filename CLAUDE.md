# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

Liquor-Delivery-Hub — see [README.md](README.md). Mirror of
https://replit.com/@patsfan612/Liquor-Delivery-Hub.

## MCP servers available

Five MCP servers are configured in [`.mcp.json`](.mcp.json). Setup, keys, and
verification live in [docs/MCP_SETUP.md](docs/MCP_SETUP.md). Reach for them as
follows — prefer the built-in tools first, and use an MCP server when it's
clearly the better fit for the job.

### Firecrawl — live web content
Use when you need the **actual contents** of web pages: scraping a page,
crawling a site, mapping its URLs, or extracting structured data from HTML.
- Good for: pulling product/menu/pricing pages, competitor sites, supplier
  catalogs, or any page whose text/data you need to read or extract.
- Not for: open-ended "what's the current state of X" questions — use Perplexity.

### Perplexity — real-time research & search
Use when you need **synthesized, up-to-date answers with citations** rather than
one specific page: current facts, comparisons, "how do people do X in 2026",
regulations, or anything past the training cutoff.
- Tools: `perplexity_search` (quick), `perplexity_ask` (Q&A with live context),
  `perplexity_research` (deep, multi-source).
- Good for: alcohol-delivery laws by state, delivery-platform comparisons,
  market/vendor research.
- Not for: fetching one known URL's contents — use Firecrawl.

### Playwright — browser automation
Use to **drive a browser** end to end: navigate, fill forms, click, and assert
via accessibility snapshots (no screenshots/vision needed).
- Good for: E2E testing of the delivery UI, reproducing a user flow, verifying a
  change actually works in the running app, automating a checkout path.
- Prefer this for scripted, deterministic browser flows and testing.

### Chrome DevTools — inspect & debug a real browser
Use when you need to **debug** what a page is actually doing: network requests,
console errors, DOM state, or performance traces on a live Chrome instance.
- Good for: diagnosing why a page is slow, why a request fails, or what the
  console/network shows during a bug repro.
- Playwright = drive a flow; Chrome DevTools = inspect/measure/debug it.

### Glyph — codebase symbol map
Use to **orient in the code fast**: get symbol outlines (functions, classes,
types) across the repo via Tree-sitter, especially as this project grows.
- Good for: "where is X defined", surveying structure before a change, finding
  all definitions of a symbol.
- 100% local, no key, no network.

## Conventions

- **Never commit secrets.** API keys live in `.env` (gitignored). `.mcp.json`
  references them as `${FIRECRAWL_API_KEY}` / `${PERPLEXITY_API_KEY}` — keep it
  that way; don't hard-code keys.
- Keep `.env.example` in sync when adding a new secret-backed server.
