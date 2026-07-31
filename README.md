<p align="center">
  <img src="assets/logo.svg" width="96" alt="Hatchable logo" />
</p>

# Hatchable for Cursor

Build and ship full-stack web apps without leaving Cursor. Hatchable hosts everything for you: deploys, Postgres, auth, cron jobs, transactional email, file storage, and AI endpoints. Your agent operates all of it over MCP.

<a href="https://cursor.com/install-mcp?name=hatchable&config=eyJ1cmwiOiJodHRwczovL2hhdGNoYWJsZS5jb20vbWNwIn0%3D">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cursor.com/deeplink/mcp-install-dark.svg" />
    <img alt="Add the Hatchable MCP server to Cursor" src="https://cursor.com/deeplink/mcp-install-light.svg" />
  </picture>
</a>

Install the full plugin (MCP server plus a subagent, a rule, a skill, and a command) from the Cursor Marketplace, or click the button above to add just the MCP server.

## What you can do

Ask your agent things like:

- "Build me a waitlist page with an email signup and put it live"
- "Add a Postgres table for orders and an API route to list them"
- "Send a weekly digest email every Monday"
- "Expose this app's actions as MCP tools my other agents can call"

The agent writes files into a Hatchable project over MCP, deploys, and hands you a live URL at `https://<your-app>.hatchable.site`. Custom domains are supported. No servers, no build step, no dashboard tour required.

## How sign-in works

The MCP server is remote (`https://hatchable.com/mcp`), so there is nothing to install or run locally. The first time Cursor connects, your browser opens a Hatchable sign-in page and the OAuth flow completes automatically (authorization code + PKCE). No API key to paste.

Working headless or in CI? Create an API key in the [console settings](https://hatchable.com/console/settings?tab=api-keys) and send it as an `Authorization: Bearer <key>` header instead.

You can revoke access at any time from the same settings page.

## What's in the plugin

| Component | What it does |
| --- | --- |
| MCP server | Connects Cursor to your Hatchable account: projects, files, deploys, SQL, logs, cron, docs search |
| Subagent | `builder`, hand it a whole app request and it creates the project, writes the code, deploys, verifies, and returns the live URL |
| Rule | Teaches the agent the Hatchable build loop and the platform constraints that make deploys succeed |
| Skill | `build-on-hatchable`, an end-to-end recipe from empty project to verified live URL |
| Command | `/deploy-to-hatchable`, take the app you are working on live |

The platform also serves its own pattern library to the agent at runtime (`list_skills` / `read_skill`), so guidance stays in sync with the SDK without plugin updates.

## Links

- [Hatchable](https://hatchable.com)
- [Developer docs](https://hatchable.com/docs)
- [Deploy from Cursor guide](https://hatchable.com/howto/deploy-from-cursor)
- [App gallery](https://hatchable.com/apps)
- [Terms of service](https://hatchable.com/terms) and [privacy policy](https://hatchable.com/privacy)

Hatchable does not use your project code or data to train AI models.

## Developing this plugin

Clone the repo into `~/.cursor/plugins/local/` and Cursor picks it up as a local plugin. The MCP server is hosted, so there is nothing to build or run.

## License

[MIT](LICENSE)
