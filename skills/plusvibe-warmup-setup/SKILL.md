---
name: plusvibe-warmup-setup
description: Set up or adjust warm-up for PlusVibe mailboxes, including daily limit, ramp-up, reply rate, schedule and business type, for one mailbox or many. Use when the user wants to start warm-up, warm up a new domain, change warm-up settings, or asks how long to warm up. Needs the PlusVibe MCP server with Full access.
---

# Set up warm-up in PlusVibe

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. **Pick the mailboxes.** `list_email_accounts`, filtered by `domain`, `tags` or `email`. On or off is `warmup_status`. The current settings are in `payload.warmup`, where `reply_rate` is a percentage: 35 there is 0.35 in `warmup_reply_rate`. Keep the ids.
2. **Check DNS first.** `check_email_account_health` with the email addresses. Fix missing SPF, DKIM or DMARC before starting warm-up.
3. **Propose the settings** and show old and new values side by side:
   - Daily limit: 50 is the maximum. For Azure or Microsoft Enterprise mailboxes about 5 a day is the usual choice.
   - Ramp-up on for new mailboxes: start low and add a little every day.
   - Reply rate: 0.35 is the recommended value.
   - Schedule, signature, randomizing, business type and another reply rate need the Business plan.
4. **Save after a yes.** `bulk_update_email_accounts` with `ids` changes only the fields you send. Warm-up fields: `warmup_max_daily_limit`, `warmup_initial_daily_limit`, `warmup_pace_increment`, `bulk_warmup_is_slow_rampup`, `warmup_reply_rate`. With ramp-up on, send the maximum, the initial limit and the increment together; initial plus increment cannot be more than the maximum. Always add `force_exit_recovery: 0`: without it, mailboxes in recovery leave it early.
5. **Turn it on.** `bulk_update_warmup` with `ids` and `warmup_status: "ACTIVE"`, or `enable_warmup` for one address.
6. **Confirm.** Read `list_email_accounts` again and report what is on.

## Rules

- New domains and mailboxes need 2 weeks of warm-up before campaigns. Tell the user the earliest start date.
- Keep warm-up on while the mailbox sends campaigns.
- `update_email_account_warmup` replaces all warm-up settings of a mailbox. Prefer the bulk tool, also for one mailbox.
- Change only the mailboxes the user agreed to. Say how many there are.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
