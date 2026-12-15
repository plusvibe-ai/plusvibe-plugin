---
name: plusvibe-launch-campaign
description: Build a cold email campaign in PlusVibe from a goal and launch it after the user confirms. Covers the brief, sequence, leads, sending mailboxes, schedule, safe limits and a preview. Use when the user wants to create, set up or launch a PlusVibe campaign, write a cold email sequence and put it in PlusVibe, or asks why a campaign cannot start. Needs the PlusVibe MCP server with Full access.
---

# Build and launch a PlusVibe campaign

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. **Agree on the brief.** Who the emails go to, what the user offers, the call to action, the language. Ask only for what is missing.
2. **Check the senders.** `list_email_accounts`: use active mailboxes and add up `payload.campaign_limit_today` for the real capacity today. Run `check_email_account_health` on them. If SPF, DKIM or DMARC is missing, say so and fix that before launch. New mailboxes need 2 weeks of warm-up first: ask if you cannot tell how old they are.
3. **Show the sequence as plain text.** Per step: subject, body, days until the next step. Keep it short. Wait for the user's approval or edits.
4. **Create the draft.** `create_campaign` with `camp_name`. It stays a draft.
5. **Save the sequence.** `patch_campaign_update` with `sequences`. Each step has `step`, `wait_time` and `variations` (`variation`, `name`, `subject`, `preheader`, `body`). `preheader` can be empty.
   - `wait_time` is the number of days AFTER this step, before the next one. Minimum 1.
   - `body` is HTML.
   - In a later step, an empty `subject` sends the email as a reply in the same thread.
   - Variables: `{{first_name}}`, `{{company_name}}`. With a fallback: `{{fallback|{{first_name}}|there}}`.
   - Sending `sequences` again replaces every step. To add a variation later, use `add_campaign_variations`.
6. **Set the schedule.** `set_campaign_schedule` with the recipients' timezone, `start_date`, the sending days, the hours and the daily limit. List only the days that send: `schedules: [{ "timezone": "America/New_York", "days": { "1": true, "2": true }, "timing": { "from": "09:00", "to": "17:00" } }]` (1 is Monday).
7. **Set the safety settings.** `patch_campaign_update` with `is_rampup: "yes"`, `rampup_start_daily`, `rampup_daily_inc`, `is_pause_on_bouncerate: "yes"` and `pause_on_empty_var: "yes"`. The bounce limit is 5% unless the user wants another one. Ramp-up start plus daily increase cannot be more than the campaign's daily limit.
8. **Add the senders.** `set_campaign_email_accounts` with the email addresses.
9. **Add the leads.** `add_leads_to_campaign`. Before using `verify_lead: true`, tell the user it uses verification credits (`get_email_verification_credits` shows the balance and the price per address) and let them decide. Follow it with `get_email_verification_task`.
10. **Check it.** `get_campaign_variations` confirms the number of steps. `preview_campaign_email` for every step shows what a real lead gets. Look for empty variables. Offer `send_campaign_test_email` to the user's own address: it sends a real email.
11. **Ask for the launch.** Show the summary below and wait for a clear yes. Then call `launch_campaign`. If ramp-up is on, send the same `is_rampup`, `rampup_start_daily` and `rampup_daily_inc` again with `patch_campaign_update` right after the launch: the ramp-up starts counting from there, every calendar day. Read `get_campaign_status` to confirm.

## Summary before launch

```
CAMPAIGN   [name], draft
TO         [who], [number] leads, [verified or not]
FROM       [number] mailboxes, [number] emails possible today
SEQUENCE   [number] steps: day 0 [subject], day 3 [subject] ...
SCHEDULE   [days], [hours], [timezone], max [number] a day
RAMP-UP    starts at [number], +[number] a day, weekends included
OPEN       [anything missing or risky]
```

## Rules

- Launching emails real people. Never call `launch_campaign` without a yes to this summary in this conversation.
- Use only ids and addresses that a tool returned or the user gave.
- A launch needs mailboxes, a schedule, a sequence and at least one lead. If it is refused, the error says which one is missing.
- "Read only access" in an error: the user connected PlusVibe as Read only. They can change it in PlusVibe under Settings, Account API Keys.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
