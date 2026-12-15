---
name: plusvibe-campaign-report
description: Report on PlusVibe cold email campaigns for any period, with contacted leads, replies, positive replies, bounces and the best variations, and say what to change next. Use when the user asks how their campaigns are doing, wants a weekly report on one workspace, or asks what to improve. Read-only. Needs the PlusVibe MCP server.
---

# PlusVibe campaign report

Changes nothing. Read only access is enough.

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. To compare clients, use the `plusvibe-client-report` skill.

## Steps

1. **Fix the period.** Use the dates the user gave. If they gave none, take the last 7 full days and say so.
2. **Get the totals.** `get_analytics_stats` for the whole workspace, `get_campaign_stats` for one campaign. `get_email_account_stats` gives the reply rate with and without out-of-office replies.
3. **Compare the copy.** `get_campaign_variations` for the campaigns that matter.
4. **Explain the bounces.** `sender_bounced_count` means the user's mailbox or domain was rejected. `recipient_bounced_count` means the lead's address was bad. The fixes are different. The split exists from 14 Sep 2026.
5. **Look ahead** when the user asks what comes next: `get_campaign_sending_forecast` shows why a campaign is not sending and when its leads run out.

## How to read the numbers

- Reply rate = leads who replied / leads contacted. Never divide by emails sent: one lead gets several emails.
- Say whether out-of-office replies are included. Use the same definition for every campaign you compare.
- Compare variations inside the same campaign and the same step. Different campaigns have different lists.
- With few contacted leads or only a handful of replies, say it is too early to pick a winner.
- If opens are 0, open tracking is probably off. Do not call that a bad result.

## Output

```
[workspace], [from] to [to]
Contacted [n] | Replies [n] ([x]% of contacted, [with / without] out-of-office) | Positive [n] | Bounced [n] (sender [n], recipient [n])

CAMPAIGN | CONTACTED | REPLY RATE | POSITIVE | BOUNCED
...

WHAT STANDS OUT
- [finding] because [number]

DO NEXT
1. [action]
```

## Rules

- Report only numbers that a tool returned. If something is missing, say so.
- If the user wants a change made, name it and ask before calling a tool that changes anything.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
