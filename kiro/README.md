# Customermates power for Kiro

Connects Kiro to [Customermates](https://customermates.com), a source-available CRM with an MCP endpoint, so the Kiro agent can read and write your contacts, organizations, deals and tasks, search your company knowledge base, and prepare follow-up drafts without sending them.

This folder is a Kiro power in the Agent Plugins format: `plugin.json` (manifest), `mcp.json` (MCP server), `dev.kiro/INSTRUCTIONS.md` (power overview) and `skills/`.

## What it adds

- The `customermates` MCP server, pointing at `https://customermates.com/api/v1/mcp`.
- The `customermates-crm` skill: the workflow the server expects (read the workspace context and the record model first, change records only through `mutate_crm_record`, confirm before deleting or sending).
- The `customermates-follow-up` skill: one draft-only follow-up pass over open client conversations.

## Install

In Kiro, open the Powers panel, choose **Add Custom Power**, then **Import power from a repository URL**, and paste:

```
https://github.com/benjiwagner/customermates-plugins/tree/main/kiro
```

Kiro starts the OAuth sign-in on first use, where you sign in to Customermates and approve the connection, which covers every workspace of your account. No key is stored in a file.

## Self-hosted instance

Replace the URL in `mcp.json` with `<BASE_URL>/api/v1/mcp` of your instance. A self-hosted server offers fewer tools than Customermates Cloud: the messaging, social and routine tools need the cloud plan. See the [self-hosting guide](https://customermates.com/docs/self-hosting).

## Links

- [MCP reference](https://customermates.com/docs/mcp)
- [This repository](https://github.com/benjiwagner/customermates-plugins)

## License

This power folder is licensed under the MIT License, see `LICENSE`. Customermates itself is source-available, not open source, and is licensed separately as described in its own repository.
