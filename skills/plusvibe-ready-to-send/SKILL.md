---
name: plusvibe-ready-to-send
description: Decide which PlusVibe mailboxes are ready for campaigns and which must wait, based on DNS, warm-up time, recovery, bounces and inbox placement. Use when the user asks if mailboxes or a domain are ready to send, when they can start a campaign, or which mailboxes to use. Read-only. Needs the PlusVibe MCP server.
---

# Are my mailboxes ready to send?

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. `list_email_accounts` for the mailboxes or the domain. Note status, warm-up on or off, and `in_recovery`.
2. `check_email_account_health` with the email addresses of all these mailboxes, for SPF, DKIM, DMARC and MX.
3. **Warm-up time.** `warmup_enb_dt` in `list_email_accounts` is the first time warm-up was turned on. It should be at least 14 days ago. `get_bulk_warmup_stats` for the last 14 days shows if the mailbox really sent warm-up emails (`sent` per day). 0 today is normal, and 0 on weekends when the mailbox warms up on weekdays only (`weekday_only`). A longer gap means warm-up was interrupted: say so.
4. **Bounces**, if it already sent campaigns: `get_bulk_email_account_stats`, sender bounces first.
5. **Placement.** `list_email_placement_tests` and `get_email_placement_test_summary` show where test emails landed. With no recent test, say that placement is not proven and offer one.

## Verdict for each mailbox

- **Ready:** active, DNS passes, 2 weeks of warm-up, not in recovery.
- **Wait until [date]:** warm-up is still running.
- **Fix first:** DNS fails, mailbox error, or warm-up is off.
- **Rest:** in recovery, or many sender bounces.

Group by domain, count each verdict, and give the capacity today: the sum of `payload.campaign_limit_today` of the ready mailboxes.

## Rules

- Warm-up is the preparation, a placement test is the proof. Do not call a mailbox "landing in the inbox" because of warm-up numbers.
- This skill changes nothing.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
