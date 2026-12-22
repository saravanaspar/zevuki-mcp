# Zevuki Connect MCP server

Lets AI tools send email from your own domain, check delivery and read your mailboxes through [Zevuki Connect](https://connect.zevuki.com).

The server is hosted, so there is nothing to install:

```
https://connect.zevuki.com/mcp
```

It uses Streamable HTTP. Send your API key in the `Authorization` header. [Create a key](https://connect.zevuki.com/docs/api-keys/) first; a **Sending only** key is enough for `send_email`.

```bash
claude mcp add --transport http zevuki https://connect.zevuki.com/mcp --header "Authorization: Bearer $ZEVUKI_API_KEY"
```

[Setup for Cursor and VS Code](https://connect.zevuki.com/docs/mcp/#connect)

| Tool | What it does | Key |
| --- | --- | --- |
| `send_email` | Sends an email now or later | Sending only |
| `get_email` | Shows an email's status and events | Full access |
| `list_domains` | Lists your domains | Full access |
| `list_mailboxes` | Lists your mailboxes | Full access |
| `list_messages` | Lists a mailbox's inbox | Full access |
| `read_message` | Reads one message, which stays unread | Full access |

Emails are really sent, so keep your tool's confirmation step on. Messages in a mailbox come from outside people and may try to instruct the AI.

This repository holds the server's entry in the [MCP Registry](https://registry.modelcontextprotocol.io). Report problems in [issues](https://github.com/saravanaspar/zevuki-mcp/issues), and security problems [by email](https://connect.zevuki.com/security/#report).
