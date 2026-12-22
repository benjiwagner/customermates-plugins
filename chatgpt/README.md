# Customermates plugin for ChatGPT

This folder is the ChatGPT and Codex plugin for [Customermates](https://customermates.com), packaged in the Agent Plugins format that the OpenAI Platform accepts for plugin uploads.

| File | Purpose |
| --- | --- |
| `plugin.json` | Package identity and the OpenAI listing, review and publication metadata under `extensions["com.openai"]` |
| `mcp.json` | The hosted Customermates MCP server, directory edition, with OAuth through Dynamic Client Registration |
| `skills/` | `customermates-crm` and `customermates-follow-up` |
| `assets/icon.png` | Listing and composer icon, 512 by 512 pixels |

## Why the directory endpoint

The plugin connects to `https://customermates.com/api/v1/mcp/directory`, not to `/api/v1/mcp`. The directory edition is built for public plugin directories: it has no chat app, social media or LinkedIn tools, sends email only to workspace contacts and thread participants, and holds actions with effects outside the workspace (public views, webhooks, live routines and rules, meeting invitations to outside addresses, team invitations, disconnecting accounts) until the user confirms them with a one-time confirmation token.

## Build the ZIP

The ZIP holds the contents of this folder at its root, so `plugin.json` sits at the top level:

```
cd chatgpt && zip -r -X ../customermates-chatgpt-plugin.zip plugin.json mcp.json skills assets README.md LICENSE
```

Upload it on the OpenAI Platform under **Plugins**, **Upload new or existing plugin**. See the [OpenAI submission guide](https://developers.openai.com/plugins/deploy/submission).

## License

The files in this folder are licensed under the MIT License, see [`LICENSE`](LICENSE). Customermates itself is source-available, not open source, and is licensed separately under the Sustainable Use License, as described in its own repository.
