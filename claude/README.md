# Relaticle

[Relaticle](https://relaticle.com) is the open-source CRM your AI agents can read and update: companies, people, opportunities, tasks, notes and custom attributes.

This plugin connects Claude to the hosted Relaticle MCP server. It contains no code. Claude asks you to sign in to Relaticle the first time it connects. Each connection reaches one Relaticle workspace.

## Example prompts

Once Relaticle is connected, try these. Swap in the names of your own companies and people.

- "Give me an overview of my CRM"
- "List all my companies"
- "Show me the people at Acme Corp"
- "Create a new company called Acme Corp"
- "Create a task to follow up with John next week"
- "Update the close date of the Acme Corp opportunity to March 31"

Changes apply directly. Relaticle has no review step for an MCP client. The activity log records each change.

## What the plugin connects to

Requests from Claude go to the Relaticle MCP server and carry the access token from your sign-in. Revoke that access at any time in Relaticle under Settings, Access Tokens, AI Connectors. The [privacy policy](https://relaticle.com/privacy-policy) covers how Relaticle stores your CRM data.

## Troubleshooting

| What you see | What to do |
|---|---|
| Claude finds no records | Check that the workspace you connected holds records. Each connection reaches one workspace. |
| You signed in and connected the wrong workspace | In Relaticle, open Access Tokens from your avatar menu and revoke the connection under AI Connectors. Then connect again and pick the right workspace. |
| You can't pick a workspace on the consent screen | Relaticle paused that workspace. Subscribe the workspace, then pick it. |
| A custom attribute is missing | Custom attributes belong to one workspace. Check that it exists under Workspace Settings, Custom attributes. Then ask Claude to read the schema for that record type, which lists its custom attributes. |

The [MCP reference](https://relaticle.com/developers/mcp/reference) lists every tool and its limits.

## Support

Email hello@relaticle.com or use the [contact form](https://relaticle.com/contact). For a problem with the plugin files, open an issue in the [plugin repository](https://github.com/relaticle/agent-plugins). Report a security problem to security@relaticle.com, not in a public issue.

## Links

- [MCP guide](https://relaticle.com/developers/mcp)
- [Source code](https://github.com/relaticle/relaticle)
- [Terms of service](https://relaticle.com/terms-of-service)

This plugin connects to Relaticle Cloud, which has a 14-day free trial. Relaticle is also free to self-host under AGPL-3.0.
