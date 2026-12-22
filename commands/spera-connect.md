---
description: Connect to Spera and confirm scopes, tools, and visible projects before authoring.
allowed-tools: Skill, Bash, mcp__spera__spera_context_get
---

Use the `spera-foundations` skill. Call `spera_context_get` with exactly `{}`, then report the
contract version, granted scopes, advertised tool count, and the projects this user can see.

If no Spera tool is available, Spera is installed but not connected yet. Do not run a diagnostic first:
give the user the connect steps for their app from `spera-foundations` ("If Spera is not connected yet"),
in plain words, and stop until they have signed in.

Once connected, offer one first thing to try: "Build a simple Bitcoin trend strategy, backtest it, and
explain the result in plain words."

Only if the user has already signed in and it still fails, look for the cause, in this order:

1. The sign-in has not reached this session. Start a new chat, or restart the app.
2. The server itself. Where a terminal is available, run `/spera-doctor` and report what it found.
3. Signed in against a different URL. Each URL has its own sign-in. This plugin uses
   https://api.spera.bot/mcp?mode=authoring.
4. A read-only sign-in: authoring calls fail with 403 insufficient_scope. Remove the server, re-add it
   with the URL above, and approve again.

Never guess identifiers, and never deploy or operate bots.
