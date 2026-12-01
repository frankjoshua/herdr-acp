# herdr-acp

[![HOL Guard Scanner](https://img.shields.io/badge/HOL%20Guard-passing-00a67e)](https://github.com/hashgraph-online/hol-guard)

Turns a Herdr pane into an [ACP](https://agentclientprotocol.com) agent. Any ACP client spawns
`herdr-acp --pane <id>` over stdio. Prompts get typed into the pane. A turn ends where the agent
records it in its own transcript (Claude, Codex, Pi/OMP); an agent without a transcript reader
ends it when Herdr sees it settle; a shell, when it is back at its prompt. Nothing waits out a
fixed delay. Everything that happens in the pane, whether a client prompted it or a human typed
there, streams to the client as `session/update`, so the pane and the client are one shared
session you can pick up from either side.

When the agent opens a choice dialog during a turn (a tool approval or a question), herdr-acp
sends it to the client as `session/request_permission` and types the client's choice into the
pane. If someone answers at the pane first, the client's request is dropped. A client that
can't answer leaves the dialog to the pane.

```
ACP client  --stdio/ACP-->  herdr-acp  --Herdr socket API-->  pane (claude / codex / pi / shell)
                               ^-- transcript or screen diff --'
```

## Install

```
git clone https://github.com/frankjoshua/herdr-acp && cd herdr-acp
python3 -m venv .venv && .venv/bin/pip install -e .      # needs a running Herdr server (its socket)
.venv/bin/herdr-acp --pane <pane-id>                     # speaks ACP on stdin/stdout
```

## Open a running session

Run `herdr-acp` with no arguments to discover live Claude, Codex, Pi, and OMP sessions on the
Herdr server. A pane must report its native session via a
[Herdr integration](https://herdr.dev/tui/docs/integrations/); shells and stopped agents are
not listed. `session/list` can filter by project directory. `session/load` looks up the current
pane by native session ID, replays the transcript since the last compaction, and follows new
activity. Reopening the same session finds it even if the agent was restarted in a different pane.
The bridge never starts an agent and ignores `mcpServers` sent by a client.

In [T3 Code](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md), add a
**Local ACP command** with the absolute path to `herdr-acp`. T3 Code v0.1.13 issues a test
`session/new` and hides **List sessions** if it fails, so select a fixed pane by adding `--pane`
and its pane ID as two literal arguments. Then choose the pane's project, list sessions, and
import it. A single provider for all running panes requires T3 to accept an attach-only agent.
Start new agents in Herdr or rostr first. Use `--pane` for shells and existing Buzz setups too.

## Layers (`src/herdr_acp/`)
- **transport.py** — Herdr's socket API: list panes and workspaces, send text and keys, submit a
  prompt, pick a list entry once the cursor is on it, read the screen and watch agent events.
- **reader.py** — replay and follow transcripts. The bridge uses the reported session reference
  for native loads and the agent process for fixed panes. Screen diff is the fallback for a
  bare shell. `parse_dialog` reads approval and question dialogs off the screen.
- **main.py** — the ACP server. List or load running sessions, or attach to a fixed pane. A turn
  ends at the transcript's turn-end marker; a dialog on screen goes to the client while the turn
  runs. The reader tails the pane for the whole session, not just during turns.

Flags: `--footer` / `HERDR_ACP_FOOTER` (text appended to every prompt).

Self-checks (no Herdr needed): `python -m herdr_acp.reader`, `python -m herdr_acp.main --selfcheck`,
`python tests/fakellm.py --selfcheck`. Against a pane: `python -m herdr_acp.transport <pane>`,
`python tests/roundtrip.py <pane> "pwd" [allow_once]`.

Live suite: `.venv/bin/python tests/agents.py [claude codex omp pi codex-tmux shell] [-k scenario]`.
It runs the installed Claude Code, Codex, OMP and Pi, Codex inside a tmux client, and a bare shell,
each on a private Herdr server, against a fake model provider (`tests/fakellm.py`). That needs no
login and no tokens, and leaves your agent configs alone. Scenarios:

- Every agent: a reply, a slow model (3s before the first word), and input typed at the pane.
- Agents that ask before running tools: an approval allowed, rejected and dismissed; a slow tool;
  a turn after the dismissal.
- Pi, which never asks: a tool that runs unasked.
- Built-in slash commands, per agent.
- OMP: list and load a live session, prompt from two connections, then reopen the session after
  moving it to a new pane.
- The shell: an echo, a silent command and a builtin.

It takes about 30s. CI runs it daily on the latest agents and Herdr
(`.github/workflows/agents.yml`).

Clients: the Buzz bridge (identity minting, buzz-acp launcher, Herdr plugin) is
[herdr-buzz](https://github.com/frankjoshua/herdr-buzz).
