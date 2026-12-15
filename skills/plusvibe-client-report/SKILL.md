---
name: plusvibe-client-report
description: Create a report across several PlusVibe workspaces, for agencies with one workspace per client, with results per client, problems and next steps. Use when the user wants a client report, an agency overview, a comparison of workspaces, or asks which client needs attention. Read-only. Needs the PlusVibe MCP server.
---

# Report for several clients

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. Agree on the period and the workspaces. The app only sees the workspaces the user allowed when connecting.
2. `get_workspaces_performance` with `date_range`: contacted leads, emails sent, `reply_rate_with_ooo`, `reply_rate` and positive replies. With an app login each call returns only the workspace in `workspace_id`, so call it once for every workspace from `get_workspaces`. Check that every client is in the report.
3. For each workspace that stands out, `get_analytics_stats` adds bounces, and `list_email_accounts` shows mailboxes with errors or in recovery.
4. Sort by who needs attention: nothing sent, high bounces, few replies, mailbox problems.

## Output for the user

```
[from] to [to]
CLIENT | CONTACTED | REPLY RATE (with out-of-office) | POSITIVE | NEEDS ATTENTION
...
DO FIRST
1. [client]: [action]
```

If the user wants a text to send to a client, write one per client: what was done, the results, the next step. Keep it short.

## Rules

- A client's report contains only that client's numbers. Never mention another client in it.
- Reply rate = leads who replied / leads contacted. Say if out-of-office is included.
- Do not hide weak results. Say what you suggest.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
