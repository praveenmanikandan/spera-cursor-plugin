# Spera Agent Plugin

Build, backtest, and document crypto trading strategies from the assistant you already use. One
repository holds Spera's hosted MCP server entry and its Agent Skills, packaged for **Claude**,
**ChatGPT and Codex**, **Cursor**, **Grok**, **Gemini CLI**, and any client that reads
[Agent Plugins](https://agent-plugins.org/). Every client gets the same skills and the same server.

## Install

Installing adds Spera. Signing in connects it. Each app needs both, and a new user can create a free
Spera account on the sign-in page.

**Added Spera by hand before?** Remove that entry first. Claude Code and Codex keep using an older `spera`
entry instead of the plugin's, and Cursor asks you to sign in to each one.

### Claude Code

```
/plugin marketplace add praveenmanikandan/spera-cursor-plugin
/plugin install spera@spera
```

If the summary says `Run /reload-plugins to activate.`, run that. Then run `/mcp`, select **spera**, choose
**Authenticate**, and approve in the browser. From a shell, `claude mcp login plugin:spera:spera` does the
same. Skills are named `/spera:spera-build-strategy` and so on.

### Claude (web, desktop, mobile)

Add `https://api.spera.bot/mcp?mode=authoring` as a custom connector, then choose **Connect** and sign in.
A connector has no skills folder, so the server offers the same workflows as prompts.

### ChatGPT

Open [Spera in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a8437fecfec819181eda17dc8faa4c8),
add it, then choose **Connect** and sign in.

### Codex CLI

```
codex plugin marketplace add praveenmanikandan/spera-cursor-plugin
codex plugin add spera@spera
codex mcp login spera
```

### Cursor

1. Open **Customize**, choose **+ Add Marketplace**, then **Import from GitHub**, and enter
   `github.com/praveenmanikandan/spera-cursor-plugin`.
2. Click **Add** on Spera.
3. Choose **Authenticate** on the `spera` server and approve in the browser.
4. Quit and reopen Cursor so the new sign-in attaches.

To try a local copy, copy this repository to `~/.cursor/plugins/local/spera`. Cursor rejects a symlink
whose target is outside that folder.

### Grok

- **Grok Bot** uses the plugins of the Cursor account it is signed in with. Install Spera in Cursor as
  above, then open **Connect apps** in Grok Bot and sign in to Spera.
- **Grok Build** installs it from **Customize**, the same way as Cursor. Its terminal app also reads
  Claude Code marketplaces.
- **grok.com:** open [grok.com/connectors](https://grok.com/connectors), choose **New Connector**, then
  **Custom**, enter `https://api.spera.bot/mcp?mode=authoring`, and sign in.

### Gemini CLI

```
gemini extensions install https://github.com/praveenmanikandan/spera-cursor-plugin
```

Then run `/mcp auth spera` inside Gemini CLI.

### Any other client

`plugin.json` and `mcp.json` at the repository root follow the Agent Plugins 1.0.0 standard. A client
that takes only a server URL needs `https://api.spera.bot/mcp?mode=authoring` and OAuth sign-in.

### Check it worked

Run `/spera-connect`, or ask "Connect to Spera and show my projects". Then try: "Build a simple Bitcoin
trend strategy, backtest it, and explain the result in plain words."

## What you get

The skills teach the assistant the order of operations, the recovery paths, and when to stop:

| Skill | What it does |
| --- | --- |
| `spera-foundations` | Connect, choose the right skill, resume work, and follow Spera's revision and receipt rules |
| `spera-build-strategy` | Start from a Classic or an idea; build, edit, branch, repair, and compile a strategy |
| `spera-build-module` | Build reusable blocks of nodes, and check which strategies use one before changing it |
| `spera-build-custom-node` | Write, compile, and repair custom nodes |
| `spera-run-backtest` | Backtest exact versions, compare branches, test portfolios, run versions forward, read records |
| `spera-check-before-funding` | Check one exact version against the funding floor you set |
| `spera-update-project-knowledge` | Read, write, and restore Project files, with `INSTRUCTIONS.md` changes shown to you first |
| `spera-write-documentation` | Document an artifact, with every result tied to its receipt |
| `spera-deliver-strategy` | Take a strategy from idea to a documented, backtested handoff |

The server decides which tools you see, from your plan, your sign-in, and what Spera has released. When a
skill mentions a tool your server does not list yet, the assistant says so and carries on. The full list
is in the [tool reference](https://www.spera.bot/docs/mcp/tool-reference).

## Scopes it requests

`spera:context:read`, `spera:artifact:read`, `spera:artifact:write`, `spera:backtest:run`,
`spera:backtest:read`, `spera:backtest:cancel`, `spera:knowledge:read`, `spera:knowledge:write`,
`spera:documentation:read`, `spera:documentation:write`.

Approve only what the consent screen shows. Adding scopes later requires you to reauthorize.

## What it deliberately cannot do

There is **no tool at any scope** that can:

- create, start, stop, pause, or deploy a paper or live trading bot
- operate Fleet
- read or use exchange API credentials
- place, modify, or cancel a real order

Bots are started by a person in the Spera app. A compile receipt proves a strategy is structurally
valid; a backtest receipt is historical evidence for one exact revision under one exact configuration.
Neither is a performance promise, and neither authorizes deployment.

## Connection

The plugin connects to `https://api.spera.bot/mcp?mode=authoring` over Streamable HTTP. The suffix makes the
server ask for all ten scopes; keep it when you copy the URL.

`mcp.json` and `gemini-extension.json` also send `X-Spera-MCP-Mode: authoring`. That header is what makes
the server ask for sign-in on the first request, which is how those apps know to offer it. Claude's entry
leaves the header out, because Claude refuses header names it has not approved and the server recognises
Claude without it.

This repository contains no access token, client secret, or exchange credential. Your client runs the
sign-in and stores the result.

## Trust and updates

Claude Code shows a trust warning when you add any third-party marketplace: Anthropic does not verify
third-party plugins. This repository is the full source of what gets installed: the manifests, the server
address, and every skill are readable here.

To pick up a new version:

- **Claude Code:** turn on auto-update for `spera` in `/plugin` → **Marketplaces** (it is off by default for
  third-party marketplaces), or run `claude plugin marketplace update spera`, then
  `claude plugin update spera@spera`, and restart.
- **Codex CLI:** run `codex plugin marketplace upgrade spera`, then `codex plugin add spera@spera`.
- **Gemini CLI:** run `gemini extensions update spera`.
- **ChatGPT:** updates arrive after OpenAI's review. There is nothing to run.

## Repository layout

| Path | Read by |
| --- | --- |
| `skills/`, `commands/` | Every client that loads the plugin |
| `plugin.json`, `mcp.json` | Agent Plugins clients, and OpenAI's settings for ChatGPT and Codex |
| `.claude-plugin/` | Claude Code, and Grok Build's terminal app |
| `.cursor-plugin/` | Cursor, Grok Bot, and Grok Build |
| `.codex-plugin/`, `.app.json`, `.agents/plugins/` | Codex |
| `gemini-extension.json` | Gemini CLI |

All of these are generated from one profile in the Spera repository, so an edit made here is overwritten
by the next release. This README, the changelog, and the policies are maintained here. The plugin
contains no scripts or programs.

## Repository checks

Spera checks every release before it is published. Claude Code users can run its own validator against a clone:

```bash
claude plugin validate .
```

## Data handling, privacy, and support

- Data handling: [DATA_HANDLING.md](DATA_HANDLING.md)
- Security policy: [SECURITY.md](SECURITY.md)
- Privacy policy: https://www.spera.bot/privacy
- Terms of service: https://www.spera.bot/terms
- Support and bug reports: ceo@spera.bot, or open an issue on this repository

Never include access tokens, exchange credentials, or private keys in prompts, issues, or support
requests.
