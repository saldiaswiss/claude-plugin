# saldia for Claude

Manage your [saldia](https://www.saldia.ch) hosting from Claude: put a project online, connect a
domain, check DNS and SSL, look at backups, access data and server status. The plugin connects
Claude to the saldiaCP MCP server at `https://cp.saldia.ch/mcp`. There is nothing to install on
your machine.

It works in Claude Code, the Claude desktop app and claude.ai.

## Install

**Claude Code**

```
/plugin marketplace add saldiaswiss/claude-plugin
/plugin install saldia@saldia
```

Then run `/mcp`, pick `saldia` and choose **Authenticate**. Your browser opens the saldiaCP login.

**claude.ai and the desktop app**

Settings › Connectors › **Add custom connector**, URL `https://cp.saldia.ch/mcp`, then
**Connect**. No client ID or secret is needed. On Team and Enterprise plans an owner adds the
connector once and every member connects with their own login.

## Sign-in

The first time, Claude opens the saldiaCP login in your browser. Sign in with your usual account
(including two-factor authentication) and allow the connection. You can disconnect at any time in
the app or in the panel under **Konto › Verbundene Apps**.

Clients without browser sign-in can use a personal API token instead: create one in the panel
under **Konto › API-Tokens (MCP)** and send it as `Authorization: Bearer <token>`.

```
claude mcp add --transport http saldia https://cp.saldia.ch/mcp --header "Authorization: Bearer <token>"
```

## What you can ask

- "Deploy this project to saldia."
- "Put the `dist` folder online on a preview link."
- "Connect example.ch to my website."
- "Check my hosting: SSL, backups, PHP versions."
- "My site shows an error since this morning, what is wrong?"
- "Roll back the last deployment."

You do not need to know tool names: describe what you want and Claude picks the tools and the
matching skill.

## Skills

| Skill | What it does |
|---|---|
| `deploy-to-saldia` | Puts a project online: a few files, a built folder, a PHP app, a public GitHub repository or a WordPress theme or plugin. Creates the website and a preview link when needed, deploys, verifies and rolls back if the site breaks. |
| `connect-domain` | Connects a domain to a website: assigns it, tells you the DNS record to set without touching your mail records, and checks DNS and SSL until the domain is live. |
| `audit-hosting` | Read-only health check of one or all hostings: SSL and DNS, HTTPS redirect, PHP versions, backups, disk usage, plain FTP accounts, server load. |
| `troubleshoot-website` | Finds out why a site is down or broken and fixes what can be fixed, step by step, reporting what was checked. |

## Security

- Claude acts with your own account: it sees exactly the hostings and domains you see in the
  panel, nothing more.
- Changes are only possible if you tick **May also make changes** (German: «Darf auch ändern») when you connect. Claude asks before
  every change.
- Passwords and private keys are never returned.
- Every call is recorded, and every change also appears in the hosting's activity log in the panel.
- Deployments keep the previous content, so a deployment can be rolled back.
- Before Claude restores a backup, the current state is backed up first, so a restore can be undone.

## What is not available yet

WordPress staging copies, server reboots, service restarts on managed hostings, mailboxes, SFTP
passwords and deleting cron jobs or accounts stay in the panel at [cp.saldia.ch](https://cp.saldia.ch)
(or with saldia support).
Listing the keys of a `.env` file (`list_env_keys`) needs the newest server software, which is
rolled out server by server.
Long-running Node.js servers (Next.js with server rendering, Express) need the app hosting that is
in preparation; static exports work on webhosting today.

## Support

support@saldia.ch · [www.saldia.ch/mcp](https://www.saldia.ch/mcp/) · [Privacy policy](https://www.saldia.ch/rechtliches/datenschutz/)

## License

MIT
