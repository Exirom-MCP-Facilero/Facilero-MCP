# Facilero for AI apps

Connect your AI app to Facilero with your own Facilero back-office account. The app can then read the Facilero API
description and guides, look up your payments and explain them, and file requests to Facilero support, always with
your own access: it sees only what your account sees in the back office.

- Facilero's MCP server: `https://mcp.facilero.com/mcp`
- This plugin adds that server to Claude Code and Codex, with two skills:
  - `api-integration`: help with integrating the Facilero API (endpoints, fields, errors, callbacks and their
    signature, the Request ID, credentials).
  - `analyze-payment`: look up one of your payments, payouts or refunds and explain its status or decline in plain
    words.
- In claude.ai, ChatGPT and Grok you connect the server by its address; the skills come only with the plugin.

## What you need

- A Facilero back-office user of your merchant.
- Access to AI apps switched on for that user by Facilero. Without it the sign-in page says that the application
  cannot be connected; ask Facilero support to switch it on.
- Your back-office email and password, and your one-time code: from your authenticator app, or the code sent to your
  email.

## Install in Claude Code

```bash
claude plugin marketplace add Exirom-MCP-Facilero/Facilero-MCP
claude plugin install facilero@facilero-mcp
```

Or, inside a Claude Code session: `/plugin marketplace add Exirom-MCP-Facilero/Facilero-MCP`, then
`/plugin install facilero@facilero-mcp`.

To sign in, run `/mcp`, select `plugin:facilero:facilero` and choose Authenticate. Your browser opens the Facilero
back office: see [Sign-in](#sign-in).

The skills are `/facilero:api-integration` and `/facilero:analyze-payment`; Claude Code also uses them by itself when
a question fits.

## Install in Codex

```bash
codex plugin marketplace add Exirom-MCP-Facilero/Facilero-MCP
codex plugin add facilero@facilero-mcp
codex mcp login facilero
```

The last command opens the Facilero back office in your browser: see [Sign-in](#sign-in).

## Connect by address

### claude.ai

1. Open Customize, then Connectors.
2. Choose Add, then Add custom connector.
3. Enter `https://mcp.facilero.com/mcp` and choose Continue.
4. If you are asked for the OAuth client, choose Automatic registration. Then choose Add.
5. If the connector shows Connect, choose it and sign in: see [Sign-in](#sign-in).

On Team and Enterprise plans an Owner adds the connector for the organization, and then each member connects it
and signs in with their own back-office account.

### ChatGPT

Custom MCP servers are available on ChatGPT Business, Enterprise and Edu, on the web. An admin or owner, or a member
allowed to create plugins with MCP servers, adds it:

1. Open Plugins (`https://chatgpt.com/plugins`), select the plus button, then Add custom MCP server.
2. Enter the name Facilero, and `https://mcp.facilero.com/mcp` as the server address.
3. Choose OAuth as the authentication.
4. Confirm the risk warning, select Create as a plugin, and install the plugin.
5. Complete the sign-in when ChatGPT asks for it: see [Sign-in](#sign-in).

### Grok

1. Open Settings, then Connect Apps.
2. Select the Custom filter, then choose Add a custom connector.
3. In the Add MCP Server form, enter a name, for example Facilero, and `https://mcp.facilero.com/mcp` as the Server
   URL. Leave Headers empty and choose Add MCP.
4. Complete the sign-in: see [Sign-in](#sign-in).

## Sign-in

Your AI app opens the Facilero back office at `https://bo.facilero.com`, on the page that connects an application:

1. Log in with your back-office email and password.
2. Enter the one-time code from your authenticator app, or the code sent to your email.
3. Check the account, the address the page returns to, and what the application will be able to do, then choose
   Allow.

You sign in on this page each time you connect an app, even when you are already signed in to the back office. Each
app gets its own connection, which ends after 7 days without use; at least every 30 days the app asks you to sign in
again.

The data your AI app reads is processed by the AI service you chose, under that service's own terms. Facilero's
privacy policy: https://facilero.com/privacy-policy/

## What the app can see and do

Everything runs with your back-office access, for the merchants assigned to you, and only with the permissions your
user has:

- the Facilero API description and integration guides;
- your card and APM payments, payouts, refunds and chargebacks, and the payment page a card payment started from: look
  one up by its Transaction ID or search a period;
- your merchants and merchant accounts;
- analytics: volume, approval rate, declines and card issuers;
- your requests to Facilero support in the Requests section. If your user may create requests, the app can file a new
  request or reply to one: it shows you the exact text first and sends it only after you confirm. A request or reply is
  sent at once, notifies Facilero support and cannot be deleted.

A transaction shows its provider group, not the provider, and a decline shows the general description of its code,
as in the back office. The app cannot change a payment, a refund, a setting or a user.

## Disconnect

In the Facilero back office, open Settings, then Security Settings. Under Connected applications, choose Disconnect
next to the app; it loses access at once. Apps you connected in claude.ai, ChatGPT and Grok appear there as Claude,
ChatGPT and Grok; apps on your own computer, such as Claude Code and Codex, appear as Unverified local app.

To remove the app's side as well:

- Claude Code: `claude plugin uninstall facilero@facilero-mcp`.
- Codex: `codex plugin remove facilero@facilero-mcp`.
- claude.ai: Customize, Connectors, select Facilero, then Remove in its menu.
- ChatGPT: Settings, Plugins, select Facilero, then Disconnect.
- Grok: Settings, Connect Apps, open the list of connected apps (the "connected" count at the top right), select
  Facilero, then Disconnect.
