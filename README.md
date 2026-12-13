# @cuongtran001/mcp-google-maps

An MCP server for [google.com](https://www.google.com/maps), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It works through **your own logged-in browser session**, driven by [agent-browser](https://github.com/vercel-labs/agent-browser).

> ⚠️ Automating a website with your own account may break its terms of service and can get your account restricted. This is a personal, local tool: it acts as you at human speed and stops at the first security challenge. Your cookies never leave your machine.

## Requirements

- [Bun](https://bun.sh) ≥ 1.4
- [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser && agent-browser install`)

## Install

```sh
bunx @cuongtran001/mcp-google-maps install --client claude-code   # or claude-desktop, cursor, print
bunx @cuongtran001/mcp-google-maps login                          # log in once; --from dia|chrome reuses a browser you are signed in to
bunx @cuongtran001/mcp-google-maps eval                           # prove the tools work on your account
```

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
