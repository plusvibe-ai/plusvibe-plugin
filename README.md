# PlusVibe plugin

Cold email built around warm-up and deliverability. With this plugin your AI assistant warms up your mailboxes in [PlusVibe](https://plusvibe.ai), checks if they are ready, tests where emails land, protects your domains, and then runs your campaigns and replies.

It connects to the PlusVibe MCP server at `https://mcp.plusvibe.ai/mcp`, which gives your assistant 100+ tools. There is nothing to host.

## Skills

**Warm-up and deliverability**

| Skill | What it does |
|---|---|
| `plusvibe-warmup-setup` | Checks DNS, proposes warm-up settings and turns warm-up on for one mailbox or many. |
| `plusvibe-ready-to-send` | Says which mailboxes are ready for campaigns, which must wait and what to fix. Changes nothing. |
| `plusvibe-placement-test` | Tests where your emails land: inbox, promotion or spam, per recipient provider. |
| `plusvibe-deliverability-check` | Finds out why emails land in spam or replies dropped, and lists the fixes in order. Changes nothing. |
| `plusvibe-protect-mailboxes` | Sets rules that slow down a mailbox when something goes wrong and restore it later. Needs the Business plan. |
| `plusvibe-sending-capacity` | Works out how much you can send and how many mailboxes a goal needs. Changes nothing. |

**Campaigns and replies**

| Skill | What it does |
|---|---|
| `plusvibe-verify-leads` | Checks email addresses before you send, to keep bounces low. |
| `plusvibe-launch-campaign` | Builds a campaign with safe limits and launches it after you say yes. |
| `plusvibe-ab-test` | Adds a variation and says when there is enough data for a winner. |
| `plusvibe-inbox-replies` | Finds conversations waiting for an answer and saves drafts. |
| `plusvibe-campaign-report` | Shows what worked and what to change next. Changes nothing. |
| `plusvibe-client-report` | Compares workspaces, for agencies with one workspace per client. Changes nothing. |

## Install in Claude Code

```
/plugin marketplace add plusvibe-ai/plusvibe-plugin
/plugin install plusvibe@plusvibe
```

Then run `/mcp`, choose PlusVibe and log in.

In other AI apps, add `https://mcp.plusvibe.ai/mcp` as a remote MCP server.

## Login and access

You log in with your PlusVibe account, so no API key is stored in this plugin. You need a plan with API access, and the 14-day free trial works. When you connect, you choose the workspaces and the access level:

- **Read only**: enough for every skill marked "Changes nothing".
- **Full access**: needed to create campaigns, save drafts and send.

Change or disconnect it any time in PlusVibe under Settings, Account API Keys.

## What the server's tools can do

The PlusVibe MCP server gives your assistant tools that read and change your PlusVibe account. With **Full access** they can:

- **Send emails**: send new emails, replies and forwards, launch campaigns that email your leads, send test emails and run inbox placement tests. These are real emails.
- **Create and change**: campaigns, leads, lead status, mailbox and warm-up settings, tags, labels, webhooks, automation rules, campaign folders and workspace settings, and move mailboxes between your workspaces.
- **Delete**: campaigns, leads, mailboxes, email threads, messages and drafts, tags, labels, webhooks, automation rules, campaign folders, placement tests and notifications.
- **Use credits**: verifying email addresses uses your verification credits.

With **Read only** access the tools only read; they cannot send, change or delete anything.

When you log in through this plugin, the tools cannot pay for anything, place or cancel DFY orders, invite people or change who has access, or manage clients. They also never take a mailbox password: to add a mailbox, your assistant gives you a link to the PlusVibe page where you add it yourself.

The skills ask you before they send emails, launch a campaign or delete something, and tell you before they use credits.

## Opt-outs

Campaign emails can carry an unsubscribe link. When a lead unsubscribes, PlusVibe marks them Unsubscribed and stops sending to them. You can also block addresses and whole domains. You are responsible for following the email laws that apply to you, such as CAN-SPAM and GDPR.

## Help

- [Setup guide](https://help.plusvibe.ai/en/articles/12443858-plusvibe-ai-mcp-server)
- [Privacy policy](https://plusvibe.ai/privacy-policy)
- Support: support@plusvibe.ai

MIT license, see `LICENSE`.
