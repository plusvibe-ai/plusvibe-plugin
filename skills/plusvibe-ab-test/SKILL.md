---
name: plusvibe-ab-test
description: Plan an A/B test for a PlusVibe campaign, add the new variations, and read the result without calling a winner too early. Use when the user wants to test subject lines or copy, add a variation, or asks which version wins. Needs the PlusVibe MCP server; adding variations needs Full access.
---

# A/B test cold emails

## Start

Call `get_workspaces`. If the tool is missing or fails, go to "Connect PlusVibe". If there are several workspaces, ask which one. Every other call needs its `workspace_id`.

## Set up

1. `list_campaigns` shows the steps and texts, `get_campaign_variations` the results so far.
2. **Change one thing at a time:** the subject, the first line, the offer or the call to action. Write down what the test should show.
3. Show the new text and wait for approval.
4. `add_campaign_variations` adds it to one step and leaves everything else as it is. **In an active campaign it goes out to leads right away**, so say that before you ask for the yes.
5. `preview_campaign_email` with the new letter shows what a lead gets.

Do not use `patch_campaign_update` with `sequences` to add a variation. It replaces every step.

## Read the result

1. `get_campaign_variations` for the period.
2. Compare versions of the same step in the same campaign, over the days when both were running.
3. Look at replies and positive replies. Opens are not reliable.
4. With only a few replies per version, say "too early" and how many more emails would help. A difference of two or three replies is chance.
5. To stop the weaker version, the user switches it off in the campaign in PlusVibe. Do not remove it by saving the sequence again: that deletes the version instead of switching it off.

## Connect PlusVibe

Add `https://mcp.plusvibe.ai/mcp` as a connector in the AI app, log in to PlusVibe, choose the workspaces and the access level, and start again. Guide: https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server
