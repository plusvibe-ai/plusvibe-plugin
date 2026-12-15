---
name: plusvibe-verify-leads
description: Verify the email addresses of a PlusVibe campaign or a short list before sending, to keep bounces low, and say what to do with invalid and risky ones. Use when the user wants to clean a lead list, check emails, lower the bounce rate, or asks about verification credits. Needs the PlusVibe MCP server with Full access.
---

# Verify leads before sending

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Steps

1. **Cost first.** `get_email_verification_credits`: addresses you can still verify = `credits_remaining` / `credit_per_verification`. Tell the user the number of addresses and the credits needed, and wait for a yes.
2. **Run it.**
   - Leads in a campaign: `queue_email_verification`. `mode: "NEW"` checks only leads that were never verified. Leads that were already contacted are not checked. `ALL` charges again for verified ones.
   - Up to 100 addresses that are not leads: `verify_email_list`.
3. **Wait.** `get_email_verification_task` for a campaign, `get_email_list_verification_results` for a list. Check every few seconds.
4. **Report.** `list_all_leads` with the `is_email_verified` filter gives VALID, INVALID, RISKY and NOT_CHECKED for a campaign. For a list, the results come from `get_email_list_verification_results`.

## What to do with the result

- VALID: send.
- INVALID: PlusVibe skips these leads by itself, so there is no need to delete them.
- RISKY: could not be confirmed. The campaign setting `send_risky_email` decides. Explain it and let the user choose.
- NOT_CHECKED: not checked or a provider error, not charged. `retry_errors: true` tries again.

## Rules

- Never start a verification without a yes to the credits.
- Delete leads only when the user asks. Show the number first and always pass `campaign_id` to `delete_leads`: without it the address is deleted from every campaign in the workspace. Never use `delete_all_from_company` for this.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
