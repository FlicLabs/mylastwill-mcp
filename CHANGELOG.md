# Changelog

All notable changes to `FlicLabs/mylastwill-mcp` are documented in this file.

## [1.1.0] - 2026-12-18

https://mylastwill.org/mcp has 15 tools including will drafting. For 12 information tools without drafting, use https://mylastwill.org/mcp/guide. Send one tool call per request. The request body limit is 64 KiB.

Share only details you’re authorized to disclose. MyLastWill counts requests, errors and signs of automated scanning without saving your answers. For charity searches it can’t answer locally, MyLastWill sends the charity name or EIN and any state filter to ProPublica. Anyone with a builder link can see the state or giving choices in it. Calculator links omit balances and tax rates.

## [1.0.0] - 2026-12-12

### Added
- Official MCP Registry `server.json` (`2025-12-11` schema) with `io.github.FlicLabs/mylastwill`, `<=100`-char description, PNG/SVG icons, and Streamable HTTP remote `https://mylastwill.org/mcp`.
- Multi-client plugin manifests for Claude Code (`.claude-plugin/`), Cursor (`.cursor-plugin/`), OpenAI Codex (`.codex-plugin/`), and Open Agent Plugins 1.0.0 (`plugin.json`, `mcp.json`, `.mcp.json`).
- `glama.json` ownership manifest, `skills/mylastwill/SKILL.md` documenting all 15 live verified tools, `assets/icon.png` + `assets/icon.svg`, and `SECURITY.md`.
- GitHub Actions CI (`validate.yml`) and Official MCP Registry OIDC publishing workflow (`publish-mcp-registry.yml`).
