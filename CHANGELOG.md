# Changelog

## 1.2.0 - 2026-12-24

- **The skills know the newer tools.** Start from a Spera Classic or copy a public strategy, module, or
  custom node; see what a strategy depends on, or which strategies share a module, before changing it;
  read a branch's history, rename a branch, or change the default; restore an earlier version of a Project
  file; rename a Project; list portfolios and funding verdicts.
- **No more pointless reconnecting.** When a skill named a tool the server does not have yet, the assistant
  blamed the sign-in and asked for a reconnect that could not help. It now says the step is not available
  yet and carries on. A missing permission still asks for a new sign-in.
- **Grok:** connect steps for Grok Bot, Grok Build, and grok.com.
- **Codex now gets the Spera server.** Earlier releases installed the skills in Codex CLI without the server,
  so there was nothing to sign in to.
- **ChatGPT and Codex:** the settings moved into the root `plugin.json`, where OpenAI now reads them, and
  Codex can add this repository as a marketplace.
- **Cursor:** a marketplace file for **Import from GitHub**, and an icon that reads on light and dark.
- **Gemini CLI:** an extension file.
- **Claude:** the directory listing now carries the Spera logo and links to the docs, support, and terms.
- Contact is now ceo@spera.bot in every manifest and document.
- Every client's manifest now comes from one source, so versions and addresses cannot differ. The README no
  longer quotes tool counts.

## 1.1.6 - 2026-12-23

- **Meets the Claude plugin directory's rules.** The directory refused 1.1.5. The plugin now contains no
  scripts or programs, and its command no longer pre-approves any tools, so Claude asks before each one.
- Remove `/spera-doctor` and `scripts/`. `/spera-connect` covers connecting and fixing a sign-in.
- Claude's server entry moved into `.claude-plugin/plugin.json`. The address is unchanged.
- The Cursor logo is now the PNG version. Cursor and ChatGPT connect exactly as before.

## 1.1.5 - 2026-12-23

- **Claude can connect.** The Claude server file no longer sends `X-Spera-MCP-Mode`. Claude copied the
  header into its Add custom connector dialog and rejected it ("This header name isn't approved"), so
  connecting from the plugin page failed. The server recognises Claude without it. Cursor keeps it.
- Every skill now says what to do when Spera is installed but not connected, with steps for each app,
  and offers one first strategy to try. `/spera-connect` starts there instead of with a diagnostic.
- Add `spera-check-before-funding` and sync the other skills with the current server.
- Versions 1.1.3 and 1.1.4 were never published.

## 1.1.2 - 2026-09-16

- **Cursor can sign in.** Cursor desktop decides a server needs sign-in only from a `401` on
  `initialize`. The server answered a tokenless `initialize` with `200` for anonymous discovery, so
  Cursor showed the `spera` server as **Error** and never offered **Authenticate**. The server now
  challenges any tokenless request that carries `X-Spera-MCP-Mode`, which every `mcp.json` in this
  repository sends; requests by URL alone (ChatGPT connectors, tool scanners) still get anonymous
  discovery. No manifest URL changes: the header stays in every MCP config and is now load-bearing.
- `scripts/doctor.mjs` probes anonymous discovery without the header and adds a **sign-in trigger**
  probe that expects `401` on `initialize` with it; `/spera-doctor` describes the new probe.
- Sync four skills with the current server: branch-addressed reads (`version: { branchId }`) in
  `spera-build-strategy`, `spera-foundations`, and `spera-run-backtest`; research studies and the
  Spera-only research discipline in `spera-foundations`, `spera-run-backtest`, and
  `spera-deliver-strategy`; and result cards in `spera-foundations`.
- README: Cursor Directory install and the Authenticate step, the header's role in sign-in, and the
  current 42-tool count.
- Versions move from 1.1.0 to 1.1.2 to match the canonical profile; 1.1.1 was never published.

## 1.1.0 - 2026-09-05

- **Declare the authoring URL.** Every manifest now points at
  `https://api.spera.bot/mcp?mode=authoring` instead of the bare endpoint plus an
  `X-Spera-MCP-Mode` header. Connector interfaces routinely drop custom headers, so the header alone
  negotiated a read-only grant and every authoring tool then failed with `403 insufficient_scope`
  after an OAuth flow that had otherwise succeeded. The header is still sent for clients that
  forward it; the two now agree. This is what the OpenAI app review was configured to hit.
- Correct the submission validator, which asserted the bare URL and would have rejected the fix.
- Teach `scripts/doctor.mjs` the server's current contract: `initialize` is now answered without a
  token so app-store tool scanners can enumerate the catalogue, so the doctor checks that anonymous
  discovery *succeeds* and reads the scope challenge from a guarded method instead. It previously
  demanded a 401 on `initialize` and would have reported FAIL against a correctly working server.
- Add the OAuth identity layer to the live smoke test: `openid` and `email` in `scopes_supported`,
  the RFC 8414 path-inserted authorization-server document, the OpenID configuration, and a
  non-empty JWKS.
- Sync `spera-run-backtest` with the current server: optional `backtestSettings` and the reported
  `settingsSource`, `spera_strategy_settings_set`, the `edge` results section, and the non-terminal
  Edge Check poll.
- Ship the `/spera-connect` and `/spera-doctor` commands with the plugin.

## 1.0.0 - 2026-08-21

- Add the Claude Code adapter: `.claude-plugin/plugin.json`, `.claude-plugin/mcp.json`, and a
  single-plugin marketplace so users install with `/plugin marketplace add` and `/plugin install`.
- Rewrite the README around installation per client, the ten OAuth scopes, the measured context cost,
  and an explicit list of what the plugin deliberately cannot do.
- Make the data-handling commitment client-neutral rather than Cursor-specific.
- Extend the submission validator to cover the Claude manifests.

## 1.0.0 - 2026-08-20 (initial packaging)

- Add the vendor-neutral Agent Plugins 1.0.0 manifest and Streamable HTTP MCP configuration.
- Publish eight portable Spera Agent Skills.
- Preserve Cursor and ChatGPT/Codex compatibility manifests.
- Add transparent marketplace icons and cross-format submission validation.
