# Smartly Done for AI assistants

Connect an AI assistant to your Smartly Done organization to build and edit your website and forms from chat.

This repository holds only client configuration (an MCP server entry and a short onboarding skill). The Smartly Done service is hosted and is not open source. The server is at https://account.smartlydone.com/mcp (streamable HTTP, OAuth 2.1 with PKCE).

## What you need
A Smartly Done account. You sign in with it, pick one organization, and approve access on the Smartly Done consent page. The assistant can do only what you can do.

## What it can do
- Smartly Done Sites: read pages, draft changes in a change set, import images, and send a change set for review.
- Smartly Done Forms: create forms, edit questions, set logic and theme, preview, and request publishing.
- Your account: see which apps your organization has, your team, pending approvals, subscriptions and invoices (read only).
- Smartly Done Uptime, if your organization has it: see site status and recent incidents (read only).

## Safety
- Drafts stay private. A first publish, a delete, or anything that sends data out waits for an owner or admin to approve it on a Smartly Done page. A yes in chat is not an approval.
- Form answers stay off until an owner turns them on.
- Every action is logged. Owners can disconnect any AI app at any time.

## Install
- Any MCP client: add `https://account.smartlydone.com/mcp` as a remote server.
- Agent Plugins compatible clients: install this repository (root `plugin.json` and `mcp.json`).
- Gemini CLI: `gemini extensions install <this repository URL>`.

## Links
Docs: https://account.smartlydone.com/developers
Privacy: https://smartlydone.com/privacy
Terms: https://smartlydone.com/terms
Support: https://smartlydone.com/get-in-touch/

Licensed under the MIT License (this repository only).
