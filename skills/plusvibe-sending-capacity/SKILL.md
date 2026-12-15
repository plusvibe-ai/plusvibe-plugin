---
name: plusvibe-sending-capacity
description: Work out how many cold emails PlusVibe mailboxes can send per day and how many mailboxes a goal needs, including ramp-up, warm-up time and follow-ups. Use when the user asks how many emails they can send, how many mailboxes or domains they need, or how long a lead list will take. Read-only. Needs the PlusVibe MCP server.
---

# Plan sending capacity

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. `list_email_accounts`, all pages. For each active mailbox: `payload.daily_limit` is the maximum, `payload.campaign_limit_today` is what it can send today. Leave out mailboxes with errors.
2. **Today** = sum of `campaign_limit_today`. **Full capacity** = sum of `daily_limit`. Explain the gap: ramp-up, rest days, random daily limit or recovery.
3. **The goal.** Ask for the number of leads, the number of steps and the deadline. Emails needed = leads x steps. This is the upper limit, because leads who reply or bounce get no more emails.
4. **Mailboxes needed** = emails per sending day / daily limit per mailbox. Use the limits the user has now. Do not raise the limit per mailbox to reach the goal.
5. For a campaign that already runs, `get_campaign_sending_forecast` gives the expected dates.

## Output

```
NOW     [n] mailboxes, [n] emails possible today, [n] at full capacity
GOAL    [n] leads x [n] steps = up to [n] emails in [n] sending days = [n] a day
GAP     [n] more mailboxes, or [n] more days
START   new mailboxes need 2 weeks of warm-up: earliest [date]
```

## Rules

- Show the calculation, so the user can change a number.
- Mailboxes are often shared by several campaigns. Say that the capacity is shared too.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
