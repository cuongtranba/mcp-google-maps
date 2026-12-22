# @cuongtran001/mcp-google-maps

An MCP server for [google.com](https://www.google.com/maps), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It works through **your own logged-in browser session**, in your installed Chrome.

> ⚠️ Automating a website with your own account may break its terms of service and can get your account restricted. This is a personal, local tool: it acts as you at human speed and stops at the first security challenge. Your cookies never leave your machine.

## Requirements

- [Bun](https://bun.sh) ≥ 1.5
- Google Chrome, or another Chromium-based browser (tools use it on a separate empty profile, never your own)
- Only to change the tools: [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser`)

## Install

Until this package is on npm, run it from GitHub with bun:

```sh
claude mcp add mcp-google-maps -- bunx github:cuongtranba/mcp-google-maps serve   # Claude Code; other clients: command "bunx", args ["github:cuongtranba/mcp-google-maps", "serve"]
bunx github:cuongtranba/mcp-google-maps eval                                  # prove the tools work on your account (--writes also posts and cleans up)
bunx github:cuongtranba/mcp-google-maps doctor                                # check Chrome, the keychain and saved state
```

Once it is published as `@cuongtran001/mcp-google-maps`, `bunx @cuongtran001/mcp-google-maps install --client claude-code` (or `claude-desktop`, `cursor`, `print`) adds it for you.

### Over HTTP

To run one server that several clients share, serve it over MCP Streamable HTTP (protocol 2026-07-28, older clients too) and sign clients in with OAuth:

```sh
bunx github:cuongtranba/mcp-google-maps serve --http --port 7343
claude mcp add --transport http mcp-google-maps http://127.0.0.1:7343/mcp
```

The first time a client connects, your browser shows a consent page: press **Allow**. A client that asked only for `read` is asked again for `write` the first time it posts or deletes. `bunx github:cuongtranba/mcp-google-maps clients` lists approved clients; `clients revoke all` ends their access. The server listens on 127.0.0.1 only and refuses web pages from other origins.

### As one executable

From a checkout, build a single file that runs without Bun and starts faster:

```sh
bun install && bun run compile
./dist/mcp-google-maps install --client claude-code   # or claude-desktop, cursor, print
```

It runs only on the kind of machine you built it on. On macOS, choose **Always Allow** when the keychain asks about it.

## Tools

| Tool | Effect | What it does |
| --- | --- | --- |
| `google_maps_search_places` | read | Search for places (signed out: no reviews or personal lists). |
| `google_maps_get_place` | read | A place's category, rating, address, phone, website and plus code. |

Read-only, and no login: importing a Google login did not sign Maps in during development, so saving places is left out.

This package replaces the Google Maps manifest bundled in mcp-anything 0.1.0. Your saved Google Maps login (`~/.mcp-anything`) carries over.

## Development

This repository is a site package: `manifest.json` describes the site and mcp-anything does the rest. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0
