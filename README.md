# Customermates plugins for Claude, Cursor, Gemini CLI, Kiro and ChatGPT

This repository holds the AI client plugins for [Customermates](https://customermates.com), a source-available CRM with a hosted MCP server. Each plugin connects one AI client to the hosted server, `https://customermates.com/api/v1/mcp` (the ChatGPT plugin uses its directory edition), and adds two skills: `customermates-crm` (how to work in a Customermates workspace safely) and `customermates-follow-up` (a draft-only follow-up pass over client conversations).

| Client | Folder | Manifest |
| --- | --- | --- |
| Claude (claude.ai, Cowork, Claude Code) | [`claude/`](claude/) | `claude/.claude-plugin/plugin.json`, listed in `.claude-plugin/marketplace.json` |
| Cursor | [`cursor/`](cursor/) | `cursor/.cursor-plugin/plugin.json`, listed in `.cursor-plugin/marketplace.json` |
| Gemini CLI | repository root | `gemini-extension.json`, `GEMINI.md`, `skills/` |
| Kiro (power) | [`kiro/`](kiro/) | `kiro/plugin.json` (Agent Plugins format), `kiro/mcp.json`, `kiro/dev.kiro/INSTRUCTIONS.md`, `kiro/skills/` |
| ChatGPT and Codex | [`chatgpt/`](chatgpt/) | `chatgpt/plugin.json` (Agent Plugins format with OpenAI listing metadata), `chatgpt/mcp.json`, `chatgpt/skills/` |

The ChatGPT plugin uses the directory edition of the server, `https://customermates.com/api/v1/mcp/directory`, which leaves out chat app, social media and LinkedIn tools and holds outward actions until the user confirms them. See [`chatgpt/README.md`](chatgpt/README.md).

None of the plugins runs local code or installs packages. Sign-in is the OAuth flow of Customermates: on first use you sign in to your Customermates account and approve the connection, which covers every workspace of that account. No key is stored in a file.

## Install

**Claude Code**

```
/plugin install customermates --marketplace benjiwagner/customermates-plugins
```

**Cursor**: add the plugin from the Cursor marketplace once it is listed, or copy the `mcpServers` block of `cursor/mcp.json` into `~/.cursor/mcp.json`.

**Gemini CLI**

```
gemini extensions install https://github.com/benjiwagner/customermates-plugins
```

**Kiro**: in the Powers panel choose **Add Custom Power**, then **Import power from a repository URL**, and paste `https://github.com/benjiwagner/customermates-plugins/tree/main/kiro`.

## Self-hosted Customermates

Replace `https://customermates.com/api/v1/mcp` with `<BASE_URL>/api/v1/mcp` of your instance in the client's MCP configuration. See the [self-hosting guide](https://customermates.com/docs/self-hosting).

## License

The files in this repository are licensed under the MIT License, see [`LICENSE`](LICENSE). Customermates itself is source-available, not open source, and is licensed separately under the Sustainable Use License, as described in its own repository.
