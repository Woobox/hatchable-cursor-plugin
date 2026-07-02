---
name: build-on-hatchable
description: "Ship a full-stack web app on Hatchable end to end: create the project, write files over MCP, deploy, and verify the live URL. Use when the user wants to build something new on Hatchable or take an app in the current workspace live."
---

# Build and ship an app on Hatchable

Hatchable hosts the app for you. There is no local dev server, no build step, and no infrastructure to manage: you write files into a Hatchable project with the MCP tools and deploy. The platform serves the app at `https://<slug>.hatchable.site`.

## Prerequisites

The `hatchable` MCP tools must be available. If they are not, the user needs to enable the Hatchable plugin (or add `https://hatchable.com/mcp` as a remote MCP server) and finish the browser sign-in that Cursor opens on first connection.

## Steps

1. **Scope the app in Hatchable shapes.** Front-end pages, `api/` JSON routes, `mcp/` tools that the user's other agents can call, SQL migrations, cron jobs, email sends. If the user has code in the current workspace, plan a port, not a copy: static assets can move as-is, but server code must be rewritten as Hatchable routes.
2. **Read the platform patterns first.** Call `list_skills` with a query per feature area, then `read_skill` on each match before writing that part. At minimum read the skills for API routes and access declarations; add data, auth, cron, email, storage, or pages skills as the app needs them.
3. **Create the project** with `create_project`, or find an existing one with `list_projects` / `search_projects`.
4. **Write the files** with `write_files` (batch) or `patch_file` (surgical). Binary assets go through `upload_file` or `import_file_from_url`.
5. **Deploy** with `deploy`. If it fails, the error is usually structural: a missing `access` export, a rejected import, a bad migration. `read_skill("debug-a-failing-deploy")`, fix, redeploy. `dry_run_deploy` validates without shipping.
6. **Verify like a user.** Fetch the live URL and the key routes, check `view_logs` for runtime errors, and use `execute_sql` to confirm data landed where expected. Only then report the URL to the user.
7. **Iterate.** Later deploys are the same loop. `get_deployment` and `list_deployments` show status and history.

## Verification checklist

- The live URL returns the expected page, not an error or a blank screen.
- Every new `api/` route behaves correctly for the access tier it declares: public routes work anonymously, member routes reject anonymous callers.
- `view_logs` shows no new errors after exercising the app.

## Things that commonly go wrong

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Deploy rejected | Missing `export const access` on an `api/` or `mcp/` file | Add the declaration; see the `access` skill |
| Deploy rejected | npm package or framework import | Use the `hatchable` SDK and `lib/*.js` modules instead |
| Blank page or missing data | Guessed schema or API shape | `get_schema` first, then fix the query |
| Cron never fires | Interval below the one hour floor | Read the `scheduler` skill |
