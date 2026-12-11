# connector-approvals

Skips the permission prompt for the read tools of the claude.ai Atlassian and Slack connectors, plus a few low-risk writes.

```sh
claude plugin marketplace add jasonsims/claude-plugins
claude plugin install connector-approvals@jasonsims
```

A `PermissionRequest` hook approves each listed tool when Claude Code is about to ask. It runs only on that prompt, so your own deny rules still win, and a tool that isn't listed prompts as usual.

## What's approved

| Connector | Reads | Writes |
| --- | --- | --- |
| Atlassian | Every read and search tool, plus `discover` and `executeRead` | Jira comments, create, edit and transition |
| Slack | Every read and search tool, private channels and DMs included | Reactions and message drafts |

Still prompting: Confluence and graph writes, Atlassian's `executeWrite` and `executeDestructive`, Slack sends, scheduled messages and canvases.

The tool names are those of claude.ai connectors named "Atlassian MCP" and "Slack". A connector under another name gets other tool names, which this plugin doesn't match.
