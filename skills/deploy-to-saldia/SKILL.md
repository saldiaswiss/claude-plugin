---
name: deploy-to-saldia
description: "Deploys a project to a website on saldia hosting and keeps it deployed: a few files, a built static site or SPA (Vite, Astro, React, Vue, Next.js static export), a PHP app (also Laravel), a public GitHub repository or a WordPress theme or plugin. Creates the website and an instant preview link when needed, uploads or pulls the code, waits for the deployment, verifies the live site and rolls back if it breaks. Triggers: deploy this to saldia, put my site online, publish this page, host this on saldia, redeploy, update my website, deploy from GitHub, deploy my WordPress theme or plugin, roll back the deployment, Website online stellen, auf saldia hochladen, deployen, neu deployen."
---

# Deploy to saldia

Ship a project that already exists — on disk or in a GitHub repository — to a website on saldia
hosting. All tools are on the `saldia` MCP server. Write tools need the permission "May also make
changes" from the sign-in; if a write tool is missing or refused, tell the user to reconnect the
saldia connector and tick it.

## Ground rules

- **Confirm before changing anything.** Name the hosting, the website, the target folder and the
  mode, and get a yes before the first deploy to a website that already has content, and before
  every `replace` deploy to it. A deploy to a website you just created needs no extra question.
- Webhosting runs PHP (7.4–8.4) and static files behind nginx. **There is no build step on the
  server**: build locally, deploy the output.
- Long-running Node.js servers (Express, Next.js with server rendering, Nuxt SSR) do not run on
  webhosting. A static export does. For a real server app, tell the user that saldia app hosting
  is in preparation and offer a static export if the project allows it.
- Never put secrets in a deployment message or in `.saldia/site.json`.

## 1. Find the target

1. `.saldia/site.json` in the project: reuse `hosting`, `website_id`, `target` and `mode` — without
   asking only if you or the user wrote it in an earlier deploy. If the file is tracked in Git
   (`git ls-files .saldia/site.json`) or the project was cloned or downloaded, name the target
   and confirm it first.
2. Otherwise `list_hostings`. Webhosting is `WH-…`, Cloud Server `VS-…`, Dedicated `DS-…`.
   Domain portals (`DP-…`) have no websites. With more than one hosting, ask which one.
3. `list_websites` with the hosting. Take the website whose domain the user named. If none fits,
   offer to create one.
4. **New website:** `create_website` with `hosting`, a short `name` (3–30 lowercase letters, digits
   and dashes, starting with a letter, e.g. the project name) and `php_version` only for PHP apps
   with specific requirements (default: the newest PHP on the server). `preview_link` defaults to true and returns `preview_url`
   (`https://<name>.previewlink.ch`), reachable at once without DNS. `get_hosting` shows the
   website limit; if it is reached, tell the user instead of trying.
5. `get_website` for the target: note `document_root` (e.g.
   `/var/www/noclient/<user>/private/public`) and the domains. The home is the part before
   `/private`. `target` in the deploy tools is relative to that home.

## 2. Know what you deploy

| Project | Build | Deploy | `target` | `mode` |
|---|---|---|---|---|
| Plain HTML/CSS/JS | none | the project folder | default (document root) | `replace` |
| Vite, React, Vue, Svelte, Astro (static) | `npm ci && npm run build` | `dist/` (Vite, Astro), `build/` (CRA), `out/` (Next.js `output: 'export'`) | default | `replace` |
| PHP site without framework | none | the project folder | default | `replace`, or `merge` if the site writes files (uploads, cache) |
| Laravel or another PHP app with a `public/` folder | `composer install --no-dev --optimize-autoloader`, `npm run build` if it has assets | the project folder | `private` (so `private/public` is its `public/`) | `replace` with `keep: [".env", "storage"]` |
| WordPress theme | none | the theme folder | `private/public/wp-content/themes/<slug>` | `merge` |
| WordPress plugin | none | the plugin folder | `private/public/wp-content/plugins/<slug>` | `merge` |

- Check the document root matches the layout: a Laravel app needs a document root ending in
  `/private/public`. If it differs, stop and tell the user what you found.
- **Never** deploy with `replace` to the document root of a WordPress site (it would remove
  WordPress); the server refuses it anyway. Whole WordPress sites are moved with the migration in
  the panel, not with this skill.
- `replace` makes the target folder exactly the archive. Anything else in it is gone (it stays in
  the deployment's snapshot until a rollback or until it ages out). Use `keep` for what must
  survive: `.env`, `storage`, upload folders.
- `merge` adds and overwrites files and deletes nothing.

## 3. Choose the way in

| You have | Use |
|---|---|
| One file or a few whose content you have (a page, a stylesheet, a fix) | `upload_files` (step 4a) |
| A project folder on this machine | build, pack, `request_upload`, `deploy_website` with `source: "upload"` (step 4b) |
| A public GitHub repository | `deploy_website` with `source: "github"` (step 4c) |
| A private repository | clone or use the local checkout, pack with `git archive`, then step 4b |

Without a shell (claude.ai) only `upload_files` and public GitHub repositories work. For a whole
local project tell the user to use Claude Code, or to push it to a public repository.

## 4a. A few files: `upload_files`

`upload_files` with `hosting`, `website_id`, `files: [{path, content}]` (paths relative to
`target`, which defaults to the document root; `encoding: "base64"` for binary files), and a short
`message`. At most 100 files and 5 MB per call. It merges by default: other files stay. It runs
at once and returns the deployment with status `deployed` (or `failed` and the `error`).

## 4b. A project folder: pack and upload

1. Build if the table says so. Deploy the output folder, not the sources.
2. Pack the folder you deploy, with its content at the archive root:

   ```bash
   cd dist && tar --exclude='.git' --exclude='node_modules' --exclude='.env*' --exclude='.DS_Store' -czf /tmp/site.tar.gz .
   ```

   For a PHP app, pack the project root the same way (vendor included after
   `composer install --no-dev`). From Git, `git archive --format=tar.gz -o /tmp/site.tar.gz HEAD`
   packs exactly the committed files — say that uncommitted changes are left out. To deploy a
   subfolder from such an archive, pass `subdir` instead of packing it separately.
3. `.env` files are never packed. List the ones you left out. A PHP app's production `.env` stays
   on the server with `keep: [".env"]`. If the app needs a database, `create_database` creates it
   and writes its credentials (`DB_*`) into the website's `.env` (default `private/.env`, where a
   Laravel app deployed with target `private` reads it); the password is never shown. Other keys
   (`APP_KEY`, mail settings) go in with `set_env_vars` — check `list_env_keys` first; a key that
   already has a value is only replaced with `replace_existing: true` and the user's yes. Values
   you generate (e.g. a new `APP_KEY`) are not shown back; tell the user they are in the file.
4. `request_upload` with `hosting` and `website_id`. It returns `upload_url` (one use, valid
   30 minutes, a secret: never show it in public places), `upload_id` and `max_bytes` (100 MB).
   Upload:

   ```bash
   curl -fsS -T /tmp/site.tar.gz "<upload_url>"
   ```

   `.zip` works too. Larger than `max_bytes`: leave out what the site does not need (source maps,
   raw images) or ask the user.
5. `deploy_website` with `hosting`, `website_id`, `source: "upload"`, `upload_id`, `target` and
   `mode` from the table, `keep` if needed, and `message`: a short summary of what changed,
   written like a commit message (first line under 72 characters).

## 4c. A public GitHub repository

`deploy_website` with `source: "github"`, `repository: "owner/name"`, `ref` (branch, tag or
commit; default `main`), `subdir` if the site is a folder of the repository, plus `target`, `mode`,
`keep` and `message` as above. The server downloads the repository as it is: it does **not**
build. For a project that needs a build, the build output must be committed (e.g. a `docs/` or
`dist/` folder on a branch), or build locally and use 4b. A private repository fails: use 4b.

## 5. Wait and verify

1. `deploy_website` answers at once with a deployment `id` and status `queued`. Poll
   `get_deployment` with `hosting` and `deployment_id` every 5–10 s until `deployed` or `failed`.
   Do not report success before `deployed`.
2. `failed`: read `error`. Typical: the archive is not a tar.gz/zip, the upload expired (request a
   new one), the target is a WordPress site in `replace` mode, the hosting's disk quota is full,
   another deployment of the website is still running, the hourly deployment limit is reached.
   Fix and deploy again; do not loop more than twice without telling the user.
3. Check `result.skipped` and `result.warnings`: symbolic links, special files and `.git` are not
   deployed. Mention them.
4. Verify on the preview link or the live domain:

   ```bash
   curl -sSI https://<name>.previewlink.ch/ | head -5
   curl -sS https://<name>.previewlink.ch/ | head -20
   ```

   Expect `200` and the page you deployed. For an SPA also request a deep link. For a PHP app open
   a page that touches the database. A `404` on `/` usually means the files went into a subfolder:
   compare `target` and `subdir` with the document root.
5. Broken after the deploy and not quickly fixable: tell the user and offer `rollback_deployment`
   with the deployment's id. It restores the content from before that deployment. Verify again.

## 6. Remember the target

Write `.saldia/site.json` in the project after the first successful deploy:

```json
{ "hosting": "WH-450", "website_id": 12, "target": "private/public", "mode": "replace", "subdir": "dist", "preview_url": "https://shop.previewlink.ch" }
```

Ask whether it should be committed; usually add `.saldia/` to `.gitignore`. Next time reuse it
(see step 1).

## 7. Report

Tell the user: the URL (preview and, if assigned, the domain), what was deployed (files, size),
what was skipped or left out (`.env`, symlinks), and how to roll back. If the site should run on
the customer's own domain, continue with the `connect-domain` skill.

## Other tools around a deploy

- `create_backup` before a risky `replace` on a site with content that is not in the archive.
- `list_deployments` shows earlier deployments of a website. `rollback_deployment` undoes the
  newest one; to go back further, roll back one after the other (snapshots of the last 3
  deployments per website are kept).
- `enable_preview_link` adds a preview link to an existing website.
- `clone_website` copies an existing site (code, `.env` and its database) to a new website with a
  preview link, e.g. to try a deploy on a copy first. The copy's `.env` is pointed at the copied
  database; a site whose database saldiaCP cannot repoint is refused, and WordPress goes through
  `create_wordpress_staging`. It runs in the background: `list_websites` shows the copy,
  `list_activity` the result.
- `create_database` before the first deploy of an app that needs one (see step 3). If the
  `.env` already names a database it stops; `replace_existing: true` points the site at the new,
  empty database, so only with the user's yes.
- `set_php_version` when the app needs another PHP version than the website has (`get_website`
  shows it). It applies at once: verify the site afterwards; it returns the previous version for
  switching back.
- `set_env_vars` for production settings; `set_force_https` if the site must answer on http too
  (rare); `set_backup_schedule` so a new site gets automatic backups.
- `create_cronjob` for an app's scheduler, e.g. Laravel: schedule `* * * * *`, command
  `/usr/bin/php /var/www/noclient/<website>/private/artisan schedule:run` (the `document_root` from
  `get_website` shows the folder). No shell syntax: no `cd …&&`, `>>` or `$`.
- `set_redirect` to forward an old domain to the new site (`list_domains` afterwards).
- `create_sftp_user` with the user's SSH public key when they want to upload by SFTP themselves
  (never ask for a private key).
- `restore_backup` if a database or files must go back to an earlier backup.
- `create_mailbox` / `create_mail_forward` for addresses on a domain with e-mail switched on
  (`list_mail_domains`). A new mailbox has no known password: tell the user to set it in the
  panel. Before forwarding an address that is a mailbox, ask whether the mailbox keeps a copy
  (`keep_copy`).
