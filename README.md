# 🎯 Wrangler — Cloudflare Workers CLI

**Wrangler** is the official command-line tool for Cloudflare's developer platform: create, run locally and deploy
**Workers** (code and static sites), and manage **KV, D1, R2, Queues, secrets** and more.

*Updated December 2026 for **Wrangler 4** (checked with 4.170.0). Old v1 commands like `wrangler publish`,
`wrangler build` and `type = "javascript"` no longer exist.*

Step-by-step projects: [gde-cloudflare-workers](https://github.com/zimindev/gde-cloudflare-workers) ·
all Cloudflare services: [gde-cloudflare-info](https://github.com/zimindev/gde-cloudflare-info)

---

## ✅ Features

* Scaffold projects for plain Workers or frameworks (React, Vue, Astro, Next.js, Svelte…)
* Local dev server with the real Workers runtime (`workerd`) and local KV / D1 / R2
* One-command deploy, versions, rollback, live logs
* Manage secrets, KV namespaces, D1 databases, R2 buckets, Queues, cron triggers
* Config in `wrangler.jsonc` (recommended) or `wrangler.toml`

---

## 📦 Installation

Requires **Node.js** (current LTS). Install Wrangler **per project** (recommended — each project pins its version):

```bash
npm i -D wrangler@latest
npx wrangler --version
```

New project with Wrangler already set up:

```bash
npm create cloudflare@latest -- my-worker
```

Global install (`npm i -g wrangler`) still works, but `npx wrangler` inside the project is preferred.

---

## 🔑 Authenticate

```bash
npx wrangler login            # opens the browser (OAuth)
npx wrangler login --device   # over SSH / in a container: code-based login, no localhost callback
npx wrangler whoami           # account and token permissions
npx wrangler logout
```

CI / scripts: no login, use environment variables instead:

```bash
export CLOUDFLARE_API_TOKEN=...      # My Profile → API Tokens → "Edit Cloudflare Workers" template
export CLOUDFLARE_ACCOUNT_ID=...
```

---

## 🚀 Everyday commands

| Command | What |
| --- | --- |
| `npx wrangler dev` | local dev server on `http://localhost:8787` with live reload |
| `npx wrangler deploy` | build + deploy to Cloudflare |
| `npx wrangler deploy --dry-run` | check config and bundle without deploying |
| `npx wrangler tail` | live logs of the deployed Worker |
| `npx wrangler deployments list` | deploy history |
| `npx wrangler versions list` | uploaded versions |
| `npx wrangler rollback` | back to the previous version |
| `npx wrangler secret put NAME` | add a secret (asked interactively) |
| `npx wrangler secret list` | list secret names |
| `npx wrangler types` | generate TypeScript types for your bindings |
| `npx wrangler setup` | add Wrangler config to an existing framework project |
| `npx wrangler delete` | delete the Worker |

---

## ⚙️ `wrangler.jsonc` example

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.js",                    // omit for a static-only site
  "compatibility_date": "2026-12-01",

  // static files (site / SPA)
  "assets": { "directory": "./public", "binding": "ASSETS" },

  // plain variables (in git) — secrets go via `wrangler secret put`
  "vars": { "ENVIRONMENT": "production" },

  // data (create with the commands below, --update-config fills the ids)
  "kv_namespaces": [{ "binding": "CACHE", "id": "<id>" }],
  "d1_databases":  [{ "binding": "DB", "database_name": "my-db", "database_id": "<id>" }],
  "r2_buckets":    [{ "binding": "FILES", "bucket_name": "my-files" }],

  // cron: every day at 03:00 UTC
  "triggers": { "crons": ["0 3 * * *"] },

  // your domain (zone on Cloudflare)
  "routes": [{ "pattern": "api.example.com", "custom_domain": true }],

  "observability": { "enabled": true }
}
```

Old `wrangler.toml` works too; for new projects Cloudflare recommends `wrangler.jsonc`.

---

## 🗄️ Data commands

```bash
# KV
npx wrangler kv namespace create CACHE --update-config
npx wrangler kv key put --binding CACHE greeting "hello" --remote
npx wrangler kv key get --binding CACHE greeting --remote

# D1 (SQLite)
npx wrangler d1 create my-db --update-config
npx wrangler d1 execute my-db --local  --command "SELECT 1"
npx wrangler d1 execute my-db --remote --file ./schema.sql
npx wrangler d1 export my-db --remote --output backup.sql

# R2
npx wrangler r2 bucket create my-files --update-config
npx wrangler r2 object put my-files/hello.txt --file ./hello.txt --remote
npx wrangler r2 object get my-files/hello.txt --file ./out.txt --remote
```

`--local` works with local copies for `wrangler dev`, `--remote` with the real data on Cloudflare.

---

## 📄 Pages commands (older product)

```bash
npx wrangler pages project create my-site
npx wrangler pages deploy ./dist --project-name my-site
```

Cloudflare recommends Workers static assets for new sites —
see [gde-cloudflare-github-pages](https://github.com/zimindev/gde-cloudflare-github-pages).

---

## 🧩 Tips

* `npx wrangler <command> --help` — every command documents its flags.
* Local secrets for `wrangler dev`: `.dev.vars` file (`KEY=value`), add it to `.gitignore`.
* Several environments: `"env": { "staging": { … } }` in config, then `npx wrangler deploy --env staging`.
* Update: `npm i -D wrangler@latest` — Wrangler 4 updates often.

---

## 📚 More Info

* Wrangler docs: [developers.cloudflare.com/workers/wrangler](https://developers.cloudflare.com/workers/wrangler/)
* All commands: [developers.cloudflare.com/workers/wrangler/commands](https://developers.cloudflare.com/workers/wrangler/commands/)
* Configuration: [developers.cloudflare.com/workers/wrangler/configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
* Source: [github.com/cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk)
* Examples: [developers.cloudflare.com/workers/examples](https://developers.cloudflare.com/workers/examples/)
