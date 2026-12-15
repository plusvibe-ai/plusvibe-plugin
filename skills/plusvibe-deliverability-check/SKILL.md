---
name: plusvibe-deliverability-check
description: Check the email deliverability of PlusVibe mailboxes, covering SPF, DKIM, DMARC and MX records, warm-up, bounces, recovery and inbox placement tests, then list the fixes in order. Use when the user says emails go to spam, replies dropped, bounces went up, or a domain may be burned. For new mailboxes that have not sent yet, use plusvibe-ready-to-send. Read-only. Needs the PlusVibe MCP server.
---

# PlusVibe deliverability check

Changes nothing. Read only access is enough.

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Ask what made the user look (spam, fewer replies, bounces, or a routine check) and which domains or mailboxes.

## Steps

1. **Mailboxes.** `list_email_accounts`, filtered by `domain`, `tags` or `email` when the user named some. Note the ones that are not active and the ones with `in_recovery: true`.
2. **DNS.** `check_email_account_health`: SPF, DKIM, DMARC and MX. It takes email addresses, not domains: send every mailbox that is in ALERT and at least one per domain. If `pending` is true, a recheck is still running and the values are not final.
3. **Warm-up.** Is it on (`warmup_status` in `list_email_accounts`), when was it first turned on (`warmup_enb_dt`), and did it send in the last 14 days (`get_bulk_warmup_stats`)? 0 today is normal, and 0 on weekends when the mailbox warms up on weekdays only.
4. **Campaign emails.** `get_bulk_email_account_stats` with `include_chart: false`. Compare `sender_bounce_rate` (mailbox or domain rejected) with `recipient_bounce_rate` (bad lead addresses).
5. **Recovery.** For mailboxes in recovery, `get_email_account_recovery` says which rule fired, why, and when it ends.
6. **Placement tests.** `list_email_placement_tests` and `get_email_placement_test_summary` show where real test emails landed. If there are none, offer one. A test sends real emails, so it needs the user's yes and Full access.

## Find the pattern

Group the bad mailboxes before you explain anything:

- One domain is bad and the others are fine: look at that domain's DNS and reputation.
- One recipient provider is bad (Google or Microsoft): the problem is with that provider, not everywhere.
- Recipient bounces are high: the lead list needs verification. DNS will not fix it.
- All mailboxes land badly with the same text: look at the copy and the links.

## Output

```
DELIVERABILITY  [workspace], [date], [n] mailboxes on [n] domains

DOMAIN | SPF / DKIM / DMARC / MX | WARM-UP ON, DAYS | PLACEMENT TEST INBOX % | SENDER BOUNCE % | IN RECOVERY
...

WHAT IS WRONG
- [cause]: [number that shows it]

FIX IN THIS ORDER
1. [action]

NOT CHECKED
- [what] because [why]
```

## Rules

- Warm-up is the preparation, a placement test is the proof. Say where campaign emails land only from a placement test, never from warm-up numbers.
- Do not call a domain burned or healthy without numbers.
- After the user fixed a DNS record, `recheck_email_account_dns` starts a new check. It needs Full access, and for one mailbox it sends a real check email, so ask first and call it once.
- New domains and mailboxes need 2 weeks of warm-up before campaigns.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
