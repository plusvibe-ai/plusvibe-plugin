---
name: plusvibe-placement-test
description: Run an inbox placement test in PlusVibe and explain where the emails landed (inbox, promotion or spam) per recipient provider. Use when the user wants to see where one email text lands, test a template or a mailbox before a launch, or wants a recurring placement test. Needs the PlusVibe MCP server with Full access.
---

# Test inbox placement

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. **Ask what to test:** which email text and which mailboxes. Test about 3 to 5% of the mailboxes, not all. Testing every mailbox adds volume and wears out the text.
2. `get_email_placement_recipient_providers` lists the recipient types.
3. `create_email_placement_test` with `type: "ONE_OFF"` for a single test, or `"AUTOMATIC"` for a recurring one. It starts as a draft.
4. `update_email_placement_test` with the `test_id`:
   - One-off: `content_config` with `type: "MANUAL"`, `subject` and `body`; `sender_config` with `is_customized: 1` and `senders` (mailbox ids); `recipient_config: { "is_customized": 1, "rec_providers": [{ "recipient_type": "<type from step 2>", "max_emails": 2 }] }`. Always list the types: without them the test has nobody to send to. `max_emails` is 1 to 4 for each type. Also `throttle: "SEQUENTIAL"` with `min_intv`.
   - Recurring: also `sender_config`, `recipient_config` and `throttle`. `content_config` can use `type: "CAMPAIGN"` with `campaign_ids`, or with `random: 1`. Set `frequency`, dates, times and `tz`.
5. **Ask before starting.** Show text, mailboxes and number of test emails (mailboxes x the sum of `max_emails`). After a yes, set `status: "ACTIVE"`. A one-off test cannot be edited after that.
6. **Read the result** when it has finished: `get_email_placement_test_summary`, and `list_email_placement_test_runs` with `get_email_placement_test_stats` for one run.

## Explain the result

- Split it by recipient provider. Google and Microsoft often differ.
- All mailboxes land badly with the same text: suspect the text. Change it and test again with the same mailboxes.
- Only some mailboxes or one domain land badly: suspect these senders, not the text.
- A small test gives a direction, not an exact rate. Say how many emails it is based on.

## Rules

- A placement test sends real emails from the user's mailboxes. Never start it without a yes.
- The number of tests depends on the user's placement test plan. If a test is refused for that reason, say so. Plans are changed in PlusVibe, not here.
- `is_public: 1` opens the result to anyone with the link. Set it only when the user asks.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
