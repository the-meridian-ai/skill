# Deploying on Meridian hosting

Meridian builds the app from a commit of its connected GitHub repository, runs it on Cloud Run, and puts it behind its own edge (`*.the-meridian.app` or a custom domain). Deploys come only from GitHub: a push to the auto-deploy branch, a manual deploy of a pushed commit (dashboard, MCP `deployment_create` or `meridian deploy`), a promote, or a rollback.

Each app has a Production environment. Development is optional on every plan, Staging is Enterprise only. Each environment has its own service, database, variables and add-ons.

## Readiness checklist

Check each item in the repository before the first deploy, and fix what fails:

1. **`Dockerfile` at the repository root.** A deploy is refused without one ("Dockerfile not found at root of repository"). The Shopify template's Dockerfile works. The build runs with `NODE_ENV=production`.
2. **Prisma on the app's database engine** with `url = env("DATABASE_URL")`: `provider = "mysql"` on a MySQL app, `provider = "postgresql"` on a PostgreSQL app (`references/cli.md`). The engine is chosen with the app's first database and is fixed while any database exists, developer databases and failed ones included. Once the app's last database is deleted (Hosting, Database, Delete database, after typing its name; its backups go with it), the next one chooses the engine again. A provider that names the other engine fails the deploy before the build. Meridian injects `DATABASE_URL` for the environment's managed database, plus the `DB_*` variables. A `DATABASE_URL` the user sets wins.
3. **Migrations in the release command**, not at startup. The environment's release command should be `npx prisma migrate deploy`. It runs once per deploy in the new image, before traffic moves, with a 15 minute limit, and a non-zero exit fails the deploy while the old revision keeps serving. Then remove `prisma migrate deploy` from the `docker-start` script and run `prisma generate` at build time, which cuts the cold start from over ten seconds to a few.
4. **A health check route answering 200** on the environment's health check path (usually `/health`), with no redirect and no authentication. Meridian verifies a deploy by asking Cloud Run whether the revision is ready, and calls this path only when Cloud Run cannot confirm it (pull request previews use the production environment's path), so the route is a fallback rather than a requirement. A redirect counts as a failure. A minimal React Router route: `app/routes/health.tsx` exporting `export const loader = () => new Response("ok")`.
5. **The container port** set on the environment matches the port the server listens on (the template serves on `3000`, or reads `PORT`).
6. **The host header.** The edge passes the public hostname in `X-Forwarded-Host`. Code that reads the request host reads that header. React Router form actions need no `allowedActionOrigins` for Meridian hostnames.

## What the user sets up in the dashboard

You cannot do these. List the missing ones for the user:

- Connect the repository: Settings, Integrations, GitHub card. It installs the Meridian GitHub app.
- Add the database: Hosting, Database (MySQL or PostgreSQL, one engine per app, up to five minutes to provision). An app has no engine until its first database, which chooses it: no environment gets a database automatically before then, and a Prisma app that reads `DATABASE_URL` cannot deploy without one. Once the first database exists, the app's other environments get theirs, on a plan that includes the database. Hosting, Database preselects the engine of the repository's Prisma `provider`, and on an app with no environment it creates production first. A first developer database from `meridian dev` also chooses the engine, from the Prisma `provider`.
- Type the value of a secret: on the Environment page (write-only secrets, scoped to all environments or one), or with `meridian env set KEY --env production` (or another `--env`, or `--all-environments`) in their own terminal, which asks for it at a masked prompt. Plain variables on development and staging you set yourself with `meridian env set`. Anything on production or for all environments is a production change: `meridian env set` / `meridian env unset` with the rule of "Production changes from the CLI", or MCP `secrets_set` / `secrets_unset` when the CLI is not available, once the user agrees ("Variables and secrets" in `SKILL.md`). Meridian injects `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `MERIDIAN_APP_ID`, `MERIDIAN_API_URL`, `MERIDIAN_API_KEY`, `MERIDIAN_WEBHOOK_SECRET`, `DB_*` and the add-on variables itself.
- Add a custom domain: Hosting, Domains. `environments_list` returns its DNS records once it is added.
- Choose the auto-deploy branch and target. You can read them: `environments_list` returns the branch and the environment a push really deploys to (a development target lands on production when the app has no development environment). Check it before you merge or push to that branch, and tell the user when a merge would deploy to production.

## What you can set yourself

`environments_list` returns the current values, so read before you change anything.

- **Add a development or staging environment**: `environment_create` with the `type`, once the user agrees. The plan decides how many an app may have (Staging is Enterprise only). The production environment already exists. After adding a development environment, call `environments_list` again and read where a push lands: pushes that deployed to production because there was no development environment now deploy to the new one.
- **Release command, health check path, container port, compute**: `environment_update` with the `environment_id` and only the settings to change. On development and staging, do it and tell the user. On production, ask first and pass `confirm: true` only after their yes.
- **Shopify client ID and secret**: first offer Connect with Shopify on the Shopify credentials card (App settings, Integrations; the link is `app.connect_url` of `shopify_accounts_list`), which reads both from Shopify once the user confirms a code in their browser. Otherwise `sdk_credentials_set` with `confirm: true`, after the user's yes. Set the client ID yourself. Ask the user to type the client secret on that card unless it is already in the project's untracked local environment and you can pass it without printing it.

The port and the compute settings are applied to the running service on save, with no deploy: a wrong port takes the running app down, so check the port the server listens on first. Compute values above the plan are lowered to it, and the answer returns what was saved.

Variables, secrets, the Shopify credentials, the release command and the health check path reach the app with the next deploy. `environments_list` shows `config_pending_deploy: true` until then on an environment that is already deployed.

## Deploy and follow it

1. `apps_list`, then `environments_list` for the `environment_id`.
2. `app_readiness_get` (or `meridian doctor` in a terminal) for the environment. A `fail` check makes the deploy fail before its build, except `shopify_billing`, which only warns at deploy: fix it before merchants subscribe. Fix a `fail` first or list it for the user with the `fix` location. A `warn` check deploys, but tell the user.
3. `managed_variables_list` and `secrets_list` (or `meridian env list --env production` in a terminal) to check every variable the code reads exists (names only, never values).
4. `github_refs_list` for a pushed `git_sha`. A commit that is not pushed fails late in the build.
5. Confirm with the user in the chat, naming the app and the environment, then `deployment_create` with the environment and the sha (or the user pushes to the auto-deploy branch). Production needs the **hosting.promote** permission. From a terminal, `meridian deploy` to production also needs production access, approved by the user in the browser, and `--yes` once they agreed ("Production changes from the CLI" in `SKILL.md`).
6. Follow it with `deployment_get` and `wait_until: "finished"`: each call waits up to 50 seconds, so never sleep between calls. Call again while `finished` is false. `steps` gives each phase (queued, build, deploy, verify) with its status and duration, and `events` come newest first without build boilerplate. Status runs Queued, Building, Deploying (the release command, then the new revision), Verifying (the health check), then Succeeded, Failed or Cancelled. One deployment is active per environment. In a terminal, `meridian deploy --watch` deploys the checked-out commit and follows it the same way, with the production rules of step 5 (`meridian deploy --watch --deployment <id>` follows one already started).
7. After it succeeds, `logs_tail` for runtime errors (`min_severity: "WARNING"`, `contains`, `since`).

## When a deploy fails

`error_message` quotes the failing step's first error block (or the container's last output for a crash at boot). While `error_message_pending` is true the output or the build log is still being read: call `deployment_get` with `wait_until: "finished"` again. Run the MCP prompt `debug_failed_deploy` with the deployment: it returns the real error, the recent build events and the calls to make next. Common causes:

| Failed at | Usual cause |
| --- | --- |
| Queued, failed within seconds as an invalid configuration | A readiness check failed: the Shopify client ID or secret is missing, the database is still being created, or the Prisma schema stores sessions in a file. `app_readiness_get` names it and where to fix it |
| Building | The Dockerfile build fails (a missing dependency, a build script that needs a variable a build cannot see) |
| Running release command | The migration fails. Read its output in the deploy log |
| Verifying | The container stops at boot or does not listen on the container port, so Cloud Run never reports it ready, and the health check path redirects, needs auth or answers non-200 |
| Runtime errors after success | A missing variable (`managed_variables_list`, `secrets_list`) or a schema mismatch (`database_schema_get`) |

A deploy moves the server only. Extensions and the app configuration reach merchants through a Shopify release, which runs on the user's machine with their own Shopify CLI login: never claim Meridian released them. `meridian release` does both in order (stage the Shopify version, deploy, release once the deploy succeeded). After a production deploy whose commits changed `extensions/` or a `shopify.app*.toml`, Hosting shows "Shopify still serves the previous app version" with the command to run, until `meridian release` reports the version or a member clicks Mark as released. Read `docs_get` on `deployment` for the detail.

`deployment_rollback`, or `meridian rollback` in a terminal, sends traffic back to an earlier succeeded deployment with no rebuild. `meridian rollback` goes back to the deployment before the live one unless `--to <deployment-id>` names another, and a second rollback in a row goes one step further back. Ask the user before either, naming the app and the environment, and the deployment when you name one. To production, `meridian rollback` also follows "Production changes from the CLI" in `SKILL.md`.

## Pull request previews

A pull request from a branch of the connected repository gets a preview deployment (two live at most per app, removed when the PR closes). A preview gets only the plain all-environment variables, never secrets or managed variables. `previews_list` gives its URL and status.
