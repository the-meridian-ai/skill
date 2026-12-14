# Local development with the CLI

`meridian dev` gives each developer a private database on Meridian (MySQL 8.4 or PostgreSQL 18, the engine of the app), reached through the Meridian database gateway on `127.0.0.1`. No Docker, no local database server, no cloud credentials. Billing works locally because Meridian can read the sessions this database holds (installs made locally are Shopify test charges).

On an app whose engine is PostgreSQL, keep `provider = "postgresql"`: `meridian dev` writes `postgresql://` URLs for `DATABASE_URL` and `SHADOW_DATABASE_URL`. Do not switch the provider to `mysql`, because the deploy would then fail its engine check.

The project must be linked first (`references/setup.md`).

## Prepare Prisma (once)

The Shopify template ships with SQLite. Every database command refuses a schema that is not:

```prisma
datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}
```

After switching, delete the old SQLite migrations in `prisma/migrations` (they cannot apply to MySQL) and create a fresh one with `meridian migrate -- --name init`. Ask the user before deleting migrations that already ran against a deployed database.

`meridian migrate` also needs `shadowDatabaseUrl = env("SHADOW_DATABASE_URL")` in the datasource. It offers to add the line (`--yes` accepts). In a non-interactive shell without `--yes` it stops and prints the line to add.

## Commands

Every command accepts the global flags `--json` (one JSON result on stdout, human lines on stderr), `--yes` (approve confirmations, and for a production change only after the user agreed in the chat), `--no-input` (never prompt, fail instead) and `--cwd <dir>`.

| Command | What it does | Notes for agents |
| --- | --- | --- |
| `meridian dev` | Provisions the database (up to 5 minutes the first time), opens the gateway, writes `DATABASE_URL` and `SHADOW_DATABASE_URL` into `.env`, injects `MERIDIAN_APP_ID`, a dev SDK key and `MERIDIAN_API_URL` into the dev server's environment (never into `.env`), then runs `npm run dev` | Long-running: start it in the background. Run another command with `meridian dev -- shopify app dev`. `--no-env` prints the URL instead of editing `.env`. The SDK works with no manual step. Do not ask the user for a key; a `MERIDIAN_APP_ID` or `MERIDIAN_API_KEY` already in their shell or `.env` wins and nothing is injected |
| `meridian migrate -- --name <name>` | Snapshots the database to `.meridian/snapshots/`, runs `prisma migrate dev`, restores the snapshot if it fails | Always pass `--name`, or Prisma prompts. Arguments after `--` go to Prisma |
| `meridian db seed` | Runs `npx prisma db seed` with the gateway open | |
| `meridian db shell --repl -e "<sql>" --json` | Runs one statement and prints the rows as JSON | `--repl` matters: without it an installed `mysql` or `psql` client prints plain text. On a PostgreSQL app, quote Prisma's table names: `select count(*) from "Session"` |
| `meridian db reset --yes --migrate` | Drops every table, then reapplies the migrations (`--seed` to seed too) | Destructive. Confirm with the user first |
| `meridian db credential list --env production` | Lists external access credentials of a hosted environment's database | Creating and rotating them is dashboard-only |
| `meridian env list --env development` | Lists the environment's variables and secrets, with the ones set for all environments: key, type, scope, whether the environment overrides it, last update | Never shows a value. Works on every environment, production included |
| `meridian env set KEY --env development --plain` | Creates or replaces one variable in one environment (`--env`), or for all environments (`--all-environments`). The value comes from stdin when it is piped, from `--from-file <path>`, or from a masked prompt in a terminal. A new key is a secret unless `--plain`. An existing key keeps its type | Never pass the value as an argument. A plain variable on development or staging you may set without asking (say what you set). A secret: ask first, then let the user type it in their own terminal or pipe a generated one (`SKILL.md`, "Variables and secrets"). Production and `--all-environments` are production changes: it asks `Set KEY in production of "<app>"? (y/N)` before reading the value, so follow "Production changes from the CLI" in `SKILL.md` (agreement in the chat, production access, then `--yes`). A piped value means no terminal: production access must be granted first. After a write for all environments, each `<environment> keeps its own value.` line names an environment it does not reach |
| `meridian env unset KEY --env development` | Deletes a key from one environment, or the value set for all environments with `--all-environments` | Ask the user first. Needs `--yes` when it cannot prompt. On production or with `--all-environments`, follow "Production changes from the CLI" in `SKILL.md`. With `--env`, a key set for all environments only is refused (409), and the hint is `meridian env unset KEY --all-environments` |
| `meridian deploy --watch` | Deploys the checked-out commit to production (`--env staging`, `--sha <commit>`) and follows it to the end, printing each phase and the new log lines | The commit must be pushed. Exits 1 when the deploy fails, after printing the reason and the last log lines. Without `--watch` it only starts the deploy. `--deployment <id>` follows one already started. To production it needs production access and asks `Deploy <sha> to production of "<app>"? (y/N)`: follow "Production changes from the CLI" in `SKILL.md` (agreement in the chat, production access, then `--yes`). Staging and development deploys need neither |
| `meridian release` | Releases the checked-out commit to production (or `--env staging`, `--env development`), server and Shopify together: checks (clean tree, commit pushed, Shopify CLI 5+, a `shopify.app*.toml` with the environment's client ID), stages the Shopify version (`shopify app deploy --no-release`, APP_URL set, the short SHA as version and message), deploys the server and follows it, then releases the version (`shopify app release`) and reports it to Meridian | Uses the user's own Shopify CLI login: if Shopify asks them to log in, let them. Ask the user first, naming the app, the environment and the commit. To production it needs production access and asks `Release <sha> to production of "<app>"?`: follow "Production changes from the CLI" in `SKILL.md`. A failed deploy leaves the version staged and unreleased: fix the deploy, then run `meridian release` again from the same commit (it skips what is already done). With `--yes` it never removes an extension: a release that would, stops and must be run by the user in their own terminal. On staging or development it refuses when the environment uses production's Shopify app, since the release would reach production's merchants. `--json` gives the `outcome`. Needs CLI 1.11.0 or later |
| `meridian rollback` | Rolls production (or `--env staging`, `--env development`) back to the successful deployment before the live one, or to `--to <deployment-id>`. A second rollback in a row goes one step further back. Prints the live deployment and the target first. No rebuild: the new deployment is live when the command returns | Ask the user first, naming the app and the environment, and the deployment when you pass `--to` (`deployments_list` lists the earlier ones). On development and staging it rolls back at once, with no question. To production it needs production access and asks `Roll back production of "<app>" from <sha> to <sha> (deployed <time>)?`: follow "Production changes from the CLI" in `SKILL.md`. When Shopify has a version named after the target's commit, it then asks, in a terminal, to release it too. `--yes` never answers that: without a terminal it only prints the command, and `--release-shopify` releases it (ask the user before passing it); `--server-only` skips it. Needs CLI 1.10.0 or later. MCP `deployment_rollback` does the same without the CLI, server only |
| `meridian login --production --json` | Requests production access for this machine's token, 1 hour by default (`--for`, 15m to 12h). On a machine not signed in yet, one approval covers the login too. Prints the link and the code on stderr and waits up to 15 minutes for the user to approve it in the browser. Exits non-zero when the request is denied or expires | Run it in the background, give the user the link and the code, and never approve it yourself. Do not pass `--for` unless the user asks for another duration. When access is already active it asks for nothing |
| `meridian logout --production` | Ends this machine's production access and keeps the login | Only when the user asks |
| `meridian whoami --json` | The signed-in user, their organizations, `production_grant_expires_at` (when production access ends, null without it) and the linked project | |
| `meridian link --org <slug> --app <slug>` | Links the project | See setup |
| `meridian skills install` | Installs or updates this skill and the MCP config in the project | `--agent all`, `--no-mcp` |

`.env` keeps every other line. The first change saves `.env.backup`.

## Errors

Exit code 1 for an expected error, 130 on Ctrl-C, otherwise the child process's code. With `--json` an error prints `{"error": {"message", "hint"}}` on stdout. Read the hint before retrying.

| Message | Fix |
| --- | --- |
| You are not logged in / token has expired / no longer valid (401) | The user runs `meridian login` |
| This project is not linked to a Meridian app | `meridian link --org <slug> --app <slug>` |
| Cannot prompt for X in a non-interactive shell | When X is a production change (`Deploy <sha> to production of "<app>"?`, `Roll back production of "<app>" from <sha> to <sha> (deployed <time>)?`, `Set KEY in production of "<app>"?`, `Delete KEY from production of "<app>"?`, or the same with `all environments of "<app>", production included?`), stop: ask the user in the chat, naming the action, the app and the environment, and pass `--yes` only after they agree. Otherwise pass the flag the hint names, or `--yes` |
| `schema.prisma` sets `provider = "sqlite"`, or reads another variable than `DATABASE_URL` | Switch the datasource (above) |
| `dev_database_limit_reached` | The organization's plan has no developer database left. Tell the user |
| `cli_upgrade_required` | `npm install -g @the-meridian/cli@latest`. Production deploys need CLI 1.7.0 or later |
| Production changes from the CLI need production access (`CLI_PRODUCTION_GRANT_REQUIRED`, hint `Run: meridian login --production`) | The user approves it: start `meridian login --production --json` in the background and give them the link and the code (`SKILL.md`, "Production changes from the CLI"). Retry once `meridian whoami --json` shows `production_grant_expires_at` |
| Production variables can't be changed from the CLI | CLI older than 1.9.0: `npm install -g @the-meridian/cli@latest`, then follow "Production changes from the CLI" in `SKILL.md` |
| `meridian dev` is already running in this process tree | You are inside a `meridian dev` session. Run the command directly, without nesting another one |

The MCP tools `dev_database_get` (status, storage) and `dev_database_reset` cover the same database without the CLI. `dev_database_migrate` only records a run, it does not execute one.
