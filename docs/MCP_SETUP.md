# MCP Server Setup

This repo ships a project-scoped [`.mcp.json`](../.mcp.json) that wires up five
Model Context Protocol (MCP) servers for Claude Code (and any other MCP client
that reads project config):

| Server | Package / binary | What it does | API key |
| --- | --- | --- | --- |
| **Firecrawl** | `firecrawl-mcp` (npx) | Scrape, crawl, map, and search live web pages | `FIRECRAWL_API_KEY` |
| **Playwright** | `@playwright/mcp` (npx) | Browser automation via accessibility snapshots (no vision model needed) | — |
| **Perplexity** | `@perplexity-ai/mcp-server` (npx) | Real-time web search, ask, and deep research (Sonar models) | `PERPLEXITY_API_KEY` |
| **Glyph** | `glyph` (Go binary) | Map your codebase with symbol outlines (Tree-sitter) | — |
| **Chrome DevTools** | `chrome-devtools-mcp` (npx) | Drive/debug Chrome — DOM, network, performance traces, console | — |

> **On "MCP builder":** These are existing, published MCP servers, so setting
> them up means **configuring** them (this file + `.mcp.json`), not authoring new
> servers. The `mcp-builder` skill is for *writing your own* MCP server from
> scratch — not needed here.

---

## Prerequisites

- **Node.js LTS** (v18+; v20+ recommended) — provides `npx` for Firecrawl,
  Playwright, Perplexity, and Chrome DevTools.
- **Google Chrome** (current stable) — for the Chrome DevTools server.
- **Go 1.21+** — only needed for the Glyph server (it's a compiled Go binary).
- **Claude Code CLI** — `npm install -g @anthropic-ai/claude-code`.

Check what you have:

```bash
node --version      # v20.x
npx --version
go version           # go1.21+  (only for Glyph)
claude --version
```

---

## 1. Get your API keys

Two of the five servers need a key. The other three need nothing.

- **Firecrawl** → https://www.firecrawl.dev/app/api-keys (keys start with `fc-`)
- **Perplexity** → https://www.perplexity.ai/settings/api (keys start with `pplx-`)

Copy the template and paste your keys in:

```bash
cp .env.example .env
# edit .env, paste your fc-... and pplx-... keys
```

`.env` is gitignored — never commit it.

---

## 2. Install the Glyph binary (the only non-npx server)

The npx-based servers download themselves on first run. Glyph is a Go binary you
install once so that `glyph` is on your `PATH`:

```bash
# installs to $(go env GOPATH)/bin — make sure that's on your PATH
go install github.com/benmyles/glyph@latest

# confirm it resolves
glyph --help
```

If `glyph` is not found afterward, add Go's bin dir to your PATH:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"   # add to ~/.zshrc or ~/.bashrc
```

> Prefer a fixed location? Install with
> `GOBIN=/usr/local/bin go install github.com/benmyles/glyph@latest` and change
> the `glyph` server's `command` in `.mcp.json` to `/usr/local/bin/glyph`.

---

## 3. Load the keys, then start Claude Code

Claude Code expands `${FIRECRAWL_API_KEY}` / `${PERPLEXITY_API_KEY}` in
`.mcp.json` from the environment, so export them (or source `.env`) in the shell
you launch `claude` from:

```bash
set -a; source .env; set +a   # export every var from .env
claude                        # launch Claude Code in this repo
```

The first time Claude Code sees a project `.mcp.json`, it asks you to **approve
the servers** (a security prompt, since project config can run commands). Approve
them, then verify:

```
/mcp          # inside Claude Code — shows each server + connection status
```

You want all five showing **connected**. (`firecrawl`, `playwright`,
`perplexity`, `glyph`, `chrome-devtools`.)

---

## Alternative: install with the Claude CLI instead of `.mcp.json`

If you'd rather register the servers via the CLI (writes to `~/.claude.json`),
these commands are equivalent to the committed `.mcp.json`. `--scope project`
keeps them in this repo's config; drop it for a user-global install.

```bash
# Firecrawl (needs key)
claude mcp add firecrawl --scope project \
  --env FIRECRAWL_API_KEY="$FIRECRAWL_API_KEY" \
  -- npx -y firecrawl-mcp

# Playwright
claude mcp add playwright --scope project \
  -- npx -y @playwright/mcp@latest

# Perplexity (needs key)
claude mcp add perplexity --scope project \
  --env PERPLEXITY_API_KEY="$PERPLEXITY_API_KEY" \
  -- npx -y @perplexity-ai/mcp-server

# Glyph (local Go binary — no key)
claude mcp add glyph --scope project -- glyph mcp

# Chrome DevTools
claude mcp add chrome-devtools --scope project \
  -- npx -y chrome-devtools-mcp@latest

# review
claude mcp list
```

---

## Per-server notes

### Firecrawl
- Default is the hosted cloud API (needs `FIRECRAWL_API_KEY`).
- Self-hosting? Set `FIRECRAWL_API_URL` to your instance; the key becomes
  optional. Retries/timeouts are tunable via `FIRECRAWL_RETRY_*` env vars.
- Docs: https://github.com/firecrawl/firecrawl-mcp-server

### Playwright
- Downloads a browser on first use. Run `npx playwright install chromium` once
  if you hit a "browser not found" error.
- Headless by default. Add `--headed` to the args to watch it run, or
  `--browser chrome` to use your installed Chrome channel instead of the bundled
  Chromium.
- Docs: https://github.com/microsoft/playwright-mcp

### Perplexity
- Tools: `perplexity_search`, `perplexity_ask`, `perplexity_research`.
- Usage is billed against your Perplexity API account.
- Docs: https://github.com/perplexityai/modelcontextprotocol

### Glyph
- 100% local — no network, no key. Parses your source with Tree-sitter to give
  Claude a symbol map of the codebase (great for large repos).
- Docs: https://github.com/benmyles/glyph

### Chrome DevTools
- Launches/attaches to Chrome for real DOM, network, console, and performance
  tracing. Needs a Chrome install it can control.
- Docs: https://github.com/ChromeDevTools/chrome-devtools-mcp

---

## Troubleshooting

- **Server shows "failed"/"disconnected" in `/mcp`** — run the server's command
  manually to see the real error, e.g. `npx -y firecrawl-mcp` or `glyph mcp`.
- **`${FIRECRAWL_API_KEY}` shows up literally / auth fails** — the var wasn't
  exported in the shell that launched `claude`. Re-run `set -a; source .env; set +a`.
- **`glyph: command not found`** — Go's bin dir isn't on your `PATH` (see step 2),
  or use an absolute path in `.mcp.json`.
- **`npx` prompts to install a package** — pass `-y` (already in the config) or
  pre-install globally.
- **Playwright/Chrome can't find a browser** — install one: Playwright →
  `npx playwright install chromium`; Chrome DevTools → install Google Chrome.
- **Project server not trusted** — Claude Code prompts once per project to
  approve `.mcp.json` servers; approve it, or reset with
  `claude mcp reset-project-choices`.
