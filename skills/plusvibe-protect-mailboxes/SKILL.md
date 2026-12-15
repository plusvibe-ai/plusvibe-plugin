---
name: plusvibe-protect-mailboxes
description: Protect PlusVibe mailboxes with automation rules that slow down a mailbox when bounces rise, replies drop or a placement test goes badly, and restore it after a recovery period. Use when the user wants to protect domains, avoid burning mailboxes, set up recovery rules, or asks why a mailbox was throttled. Needs the PlusVibe MCP server; creating rules needs Full access.
---

# Protect mailboxes automatically

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. `list_automation_rules` shows what exists. Rules run by priority, 1 first. Do not add a second rule for the same thing. Placement rules are not in this list: for each recurring test, call `get_automation_rule` with `type: "EMAIL_PLACEMENT"` and its `ptest_id`. If one exists, creating again replaces it, so show it and ask.
2. If mailboxes are in recovery now (`in_recovery` in `list_email_accounts`), `get_email_account_recovery` says which rule, why, and until when.
3. **Propose a small set.** Agree on every limit with the user:
   - Sender bounces: `3d_sender_bounce_rate` greater than a limit. The mailbox or domain is being rejected.
   - Replies: `14d_ooo_replyrate` less than a limit, with `min_contacted: 60`, so a mailbox that has hardly sent is left alone.
   - Placement: a rule of type `EMAIL_PLACEMENT` on a recurring test. `inbox_r_account` rests only the senders that landed badly. It must be the only condition, with selection `PT_EMAIL_ACCOUNT` or `PT_ALL_ACCOUNT_OF_DOMAIN`.
4. **Say what happens:** campaign limit during recovery (`actions.daily_limit`, 0 stops campaigns), number of days (`recovery_in`), and what comes after (`after_recovery`: `ORIGINAL`, or `CUSTOMIZED` with a ramp-up).
5. After a yes, `create_automation_rule`. It is active at once. Example for sender bounces above 5%, campaigns stopped for 3 days:

```json
{ "name": "Rest mailboxes with sender bounces",
  "selection": { "type": "ALL_ACCOUNTS" },
  "conditions": { "logic": "AND", "conditions": [{ "field": "3d_sender_bounce_rate", "operator": "greater_than", "value": 5, "value_type": "PERCENT" }] },
  "actions": { "daily_limit": 0, "is_warmup_max_daily_limit": 0, "is_warmup_reply_rate": 0 },
  "recovery_in": 3,
  "after_recovery": { "restore_type": "ORIGINAL" } }
```

   `selection` can also be `{ "type": "IDS", "ids": [...] }`, or `TAG` with `tag_ids`, or `PROVIDER` with `providers`. `min_contacted` goes inside the condition. A placement rule adds `"type": "EMAIL_PLACEMENT"` and `ptest_id`.
6. Confirm with `list_automation_rules`; a placement rule is read with `get_automation_rule`.

## Rules

- "You are not authorized to create Automation Rule": the plan does not include rules. Placement rules need the placement test add-on. Plans are changed in PlusVibe, not here.
- A rule can slow down many mailboxes. Say how many it covers before you create it.
- Recipient bounces come from bad lead addresses. Verify the list instead of resting the mailbox.
- Change or turn off existing rules only when the user asks.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
