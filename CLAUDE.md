# herdr-acp — agent brief

herdr-acp exposes a [Herdr](https://herdr.dev) pane as an
[Agent Client Protocol](https://agentclientprotocol.com) agent over stdio. A client lists and
loads running sessions, or spawns `herdr-acp --pane <id>` to attach to a fixed pane. Prompts
are typed into the pane and its activity streams back as `session/update`.

Ask the maintainer only for decisions that are genuinely theirs; otherwise make the routine
call and record it in `NOTES.md` (decisions and their reasons, dated).

## Constraints (do not re-litigate)
- Herdr owns the agent. herdr-acp never launches, resumes, or replaces what runs in a pane.
- The agent in the pane stays oblivious: no hooks, no env, no instructions, no tokens spent on the
  bridge. Anything client-specific (Buzz identity, posting, prompt shaping) lives in the client
  glue, not here. Buzz glue: https://github.com/frankjoshua/herdr-buzz.
- Client-agnostic. The only client hook is `--footer` / `HERDR_ACP_FOOTER`.
- No turn isolation: a turn owns everything from its prompt until the pane goes idle; a human
  typing in the pane mid-turn is part of the turn.
- Must work for Claude Code, Codex, Pi/OMP, and a blank shell.
- No systemd, no supervisor, no auto-restart.
- Ponytail rules: stdlib first, fewest files, no speculative abstractions, one runnable
  self-check per non-trivial piece of logic (`python -m herdr_acp.<module>`).

## Layout (`src/herdr_acp/`)
- `transport.py` — Herdr's socket API: pane/workspace snapshot, process (sees through tmux),
  send text/keys, submit a prompt, select a list entry, read screen, wait for output, agent events.
- `reader.py` — convert live and replayed transcript records to ACP updates. Native loads use
  Herdr's reported session path or ID; fixed panes discover the transcript via the agent process.
  Screen diff is the floor for a bare shell. `parse_dialog` reads dialogs off the screen.
- `main.py` — list active Herdr sessions and load by native ID; `session/new` still attaches to
  a fixed `--pane`. Once attached, the bridge tails the transcript. `session/prompt` types into
  the pane and waits for its turn end; dialogs become `session/request_permission`, and
  `session/cancel` sends Escape. A native load never follows a different conversation in the pane.

Self-checks: `python -m herdr_acp.reader`, `python -m herdr_acp.main --selfcheck`,
`python tests/fakellm.py --selfcheck`, `python -m herdr_acp.transport <pane>`. Live:
`.venv/bin/python tests/agents.py` (installed Claude/Codex/OMP/Pi, Codex in tmux, and a shell, on a
private Herdr server against a fake provider; ~30s, no logins). Run it after any change to reading
dialogs, turn ends or input, and after agent updates. CI (`.github/workflows/agents.yml`, installs
via `tests/ci-install.sh`) runs it daily on the latest Herdr and agents. Ad hoc:
`python tests/roundtrip.py <pane> "<prompt>"`.
Test in a Herdr Space and pane of your own (`herdr workspace create`, `herdr agent start`), never
in someone's working pane. Commit small, on a branch: `main` takes changes only through a PR with
`agents` and `scan` green, and any pushed branch gets a PR that merges itself once they pass
(`.github/workflows/automerge.yml`). Dependabot's bumps take the same path.
