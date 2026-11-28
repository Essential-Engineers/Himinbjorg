# Roadmap

Where Himinbjorg is going, roughly in order. It is a direction, not a
promise of dates. Every item that changes tokens or cost ships with a
measurement against the same agent with the change off, as the existing
results do.

Want to work on something here? Open an issue first so we can agree on
the approach; items marked **help wanted** are good places to start.

## Principles that do not change

- **Fewest tokens for the same result.** A feature that costs tokens on
  every turn has to earn them, measured.
- **Guarantees live in the harness, not the prompt.** Approval, the
  sandbox, budgets and confidential mode hold whatever the model or the
  repository says.
- **Numbers come from the gateway.** Tokens and cost are what Bifrost
  reports, with an evidence pack in the repository.
- **Your code goes only where you send it.** The agent talks to your
  gateway and, if you give it a key, to web search; nothing else.

## Now: easier to install and run (0.7)

- **Gateway without Docker.** Run Bifrost as a single native binary, with
  the cache optional when no Redis is available.
- **Pinned gateway images.** Pin the Bifrost and Redis versions that
  `himin setup` writes, and let Dependabot propose upgrades.
- **Publish the packages.** The agent on PyPI (`pipx install himinbjorg`)
  and the extension on the VS Code Marketplace and Open VSX.
- **One session per repository.** A lock so a second `himin` in the same
  repository says so instead of sharing the saved session and undo
  history. **help wanted**

## Next: the levers for any coding agent

Today the eight token levers live inside Himinbjorg's own loop; any tool
that speaks the OpenAI format already gets the gateway's budgets,
failover, local-only key and cost log by pointing at it (the opencode
comparison ran that way).

- **Levers as a proxy.** An OpenAI-compatible endpoint in front of
  Bifrost that applies the request-level levers (prompt-cache markers,
  context pruning with recall, tool disclosure) to any agent's traffic.
- **Levers as tools.** An MCP server offering targeted retrieval, file
  memory and diff writes, so agents such as Claude Code or Cursor can read
  and edit with fewer tokens.
- **A documented editor protocol.** Declare the `himin --serve` JSON-lines
  protocol stable, so editors other than VS Code can drive the agent.
  **help wanted**

## Then: broader evidence

- **A larger SWE-bench Verified run**: more issues, beyond the easiest
  single-file fixes, and on frontier cloud models.
- **Languages other than Python**: benchmark tasks in TypeScript, Go and
  Rust. **help wanted**
- **Lever ablation on a cloud model**, with enough repetitions to separate
  each lever from noise.
- **Community results**: a template for reporting a benchmark run on a new
  model, collected in `docs/RESULTS.md`.

## Later: platforms, teams and inputs

- **Sandbox on macOS**, and UDP covered by the Linux sandbox.
- **Windows**: test and support it.
- **Shared team gateway**: one virtual key and budget per person on a
  shared Bifrost, created by `himin setup`.
- **Image input** for UI bugs, with its token cost shown like any other.

## Not planned

- **Running without approval for commands.** "Approve all" covers file
  edits for one session and stays that way.
- **Bypassing the gateway.** Every model call goes through Bifrost; that is
  where budgets and privacy are enforced.
- **Using consumer subscriptions** (Claude Pro, ChatGPT Plus) in place of
  API keys.

## Done

See [CHANGELOG.md](CHANGELOG.md).
