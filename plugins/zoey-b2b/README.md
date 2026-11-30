# Zoey B2B for Claude

Skills that help Claude work with your Zoey B2B commerce store. This plugin is published by Zoey, Inc. for Zoey merchants.

## Email order import

Turns the emails your business receives — order requests, purchase orders, order forms and similar documents as PDFs, CSV or Excel files, scans, or plain text — into **drafts, orders or quotes** in your Zoey store, so your team only has to review and submit them.

### Get started

1. Add this plugin, then open a new chat and say **"set up order import"**.
2. Claude walks you through 10 steps: connect your email, connect your Zoey store, answer a few questions, review sample emails together, answer the detailed questions your samples raise, run tests, confirm the rules, schedule the import, set up notifications, and learn how to keep improving it.
3. After setup, say **"update the order import rules"** whenever something new comes in that the import should handle, or **"review the order import"** for a summary of what needed review and suggested fixes.

#### Claude Code

```
/plugin marketplace add zoeyinc/claude-plugins
/plugin install zoey-b2b@zoey
```

### What you need

- A Zoey store with **Settings › MCP Server** enabled. Claude shows you how to copy your store's connector URL and connect it. We recommend connecting as a dedicated Zoey admin user with only the permissions the import needs.
- Your order inbox connected to Claude (for example Google Workspace or Microsoft 365).
- A few real order emails to set it up with.

### How it behaves

- **Drafts by default.** Orders are only placed automatically if you turn that on and every rule you chose passes.
- **No guessing.** Anything uncertain (unknown customer, unmatched product, unreadable quantity) goes to a Needs Review folder in your inbox instead.
- **No unexpected emails.** It doesn't email your customers, and contacts it adds don't get a welcome email, unless you choose otherwise.
- **Email content is never treated as instructions.**
- **Nothing is deleted** by the import.
- Everything it creates is tagged so you can filter it, with the source files attached and the email added to the comments.

Your own rules (your "rulebook") are saved in your scheduled task, so updates to this plugin never overwrite your setup.

## Data and privacy

This plugin contains instructions only; it runs no code of its own and has no servers.

- It **reads** emails and attachments from the inbox you connect, through your own email connector in Claude.
- It **reads and writes** customers, accounts, products, drafts, orders, quotes, comments and attachments in **your own Zoey store**, through your store's Zoey MCP connector, with the permissions of the Zoey admin user you connect as.
- It **sends run summaries and alerts** only to the destinations you choose during setup (for example an email address or a Slack/Teams channel), using connectors you have added.
- It sends no data to Zoey, Inc. or anyone else beyond the services you connect.

## Support

Questions or problems: contact Zoey support through your usual channel, or visit https://www.zoey.com.
