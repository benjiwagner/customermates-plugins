# Customermates plugin for Claude

Connects Claude (claude.ai chat, Cowork and Claude Code) to [Customermates](https://customermates.com), a source-available CRM with a hosted MCP server. With the plugin, Claude can read and write your contacts, organizations, deals and tasks, search your company knowledge base, and prepare follow-up drafts for your client conversations without ever sending them.

## What it adds

- **The `customermates` MCP server**, declared in `.mcp.json` as a remote HTTP server at `https://customermates.com/api/v1/mcp`. The plugin runs no local code and installs no packages.
- **The `customermates-crm` skill**: the workflow the server expects. Claude reads the workspace context and the record model first, changes records only through `mutate_crm_record` with the latest version, and asks you before it deletes anything or sends a message.
- **The `customermates-follow-up` skill**: one follow-up pass over open client conversations. Claude finds records without a dated next step, drafts one reply per conversation in the inbox for you to review, and proposes the next step date. It never sends a message.

## Install

In Claude Code:

```
/plugin install customermates --marketplace benjiwagner/customermates-plugins
```

In claude.ai and Cowork, install it from the plugin directory once it is listed there.

## Sign-in and data

On first use Claude starts the OAuth sign-in of Customermates: you sign in to your Customermates account and approve the connection for one workspace. The plugin stores no key or password, and it reads no credentials from your machine.

Everything the plugin does goes through that one server. Requests carry the records, messages and knowledge base pages that Claude reads or writes in your workspace, and they go only to `customermates.com` (or to the address of your own instance, see below). Customermates handles that data under its [privacy policy](https://customermates.com/privacy). The connection acts as the user who approved it, with that user's permissions.

## Self-hosted instance

Customermates can run on your own server. To use this plugin with it, replace the URL in `.mcp.json` with `<BASE_URL>/api/v1/mcp` of your instance. A self-hosted server offers fewer tools than Customermates Cloud: the messaging, social and routine tools need the cloud plan. See the [self-hosting guide](https://customermates.com/docs/self-hosting).

## Links

- [MCP reference](https://customermates.com/docs/mcp)
- [Customermates](https://customermates.com)
- [This repository](https://github.com/benjiwagner/customermates-plugins)

## License

This plugin folder is licensed under the MIT License, see `LICENSE`. Customermates itself is source-available, not open source, and is licensed separately as described in its own repository.
