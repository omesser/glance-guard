# A harness mod proves a press with a one-time token

**Status:** a proposal, not built. It waits until the Claude Code mod and the
policy commands are in use, every use case is known, and the alternatives below
have been weighed.

Written against `8dac79a`.

## The problem

A Claude Code mod can show the guard's controls: an **Allow** button on a block,
and the options on an ask, such as **Always in this project**. The agent can't
press them. A press is as much the owner's act as a typed command.

The CLI can't tell that a press happened. It refuses a grant unless stdin is a
terminal, and refuses inside an agent session
([ADR-0029](../adr/0029-an-agent-cannot-grant-itself-an-exemption.md),
[ADR-0003](../adr/0003-grant-commands-are-the-owners.md)). A mod runs the CLI
through `$.process.run`, with no terminal, so the CLI refuses it as it refuses
the agent.

The mod could write the policy files itself, but then the CLI and the mod would
both write them. They must not: the CLI checks each entry, refuses locked ones,
merges scopes and reports what now decides, and a second writer would drift
from it.

## What the CLI can see, and what the agent can fake

| Signal | How the agent fakes it |
|---|---|
| No session variables, such as `CLAUDECODE` | `env -u CLAUDECODE glance-guard …` |
| The parent process is the harness, not a shell | `exec glance-guard …` replaces the shell, so the harness is the parent again |
| A secret in the environment | `ps eww` shows another process's environment to the same user |
| A secret in a file the mod reads | The agent reads any file the owner can |

None of these alone tells the harness from the agent.

## The proposal

The mod leaves a one-time token where only something outside the agent's tools
can write, and hands the CLI the secret half on stdin.

1. On a confirmed press, the mod makes a random token with
   `crypto.getRandomValues`.
2. It writes an empty file named after the token's SHA-256 hash into a folder of
   the guard's state directory.
3. It runs the grant with `$.process.run`, passes `$.process.hookEnv()` so the
   session variables are set, and writes the token to stdin.
4. The CLI hashes what it read, finds the file, deletes it, and checks that it
   is a few seconds old at most. It then runs the grant as if it were typed.

The mod writes one empty file and runs the real command. The CLI still checks
and writes every policy file, and prints what it always prints.

### When the CLI looks for a token

The token is a route for the harness mod alone. A person's terminal works as it
does today.

| How the CLI runs | Result |
|---|---|
| Typed in a terminal, no session variables | Runs, as today |
| Session variables set, a valid token on stdin | Runs |
| Session variables set, no token or a bad one | Refused, as today |
| No terminal, no session variables | Refused, as today |

The session variables only say to look for a token, and the token decides. A bad
token never falls back to another route. The agent's own shell calls carry the
session variables, so they land on the refused row.

### Why the agent can't use it

- **It can't make a token file:** D2 denies the agent's writes to the guard's
  state directory.
- **It can't reuse one:** the CLI deletes the file on first use.
- **It can't recover a token from a file name:** the name is a hash.

### What it rests on

Today the proof is that a person typed the command. With the token, the proof is
that something able to write to the state directory pressed the button. The
exposure doesn't grow:

- An agent that gets past D2's guard on the state directory can already write
  the policy files directly.
- A mod the agent wrote could make a token, but it could also hand a grant the
  real terminal. D2's guard on the harness's plugin and hook folders covers both.

## Open questions

- **Is stdin private?** On Linux, a process of the same user may open
  `/proc/<pid>/fd/0` of the waiting CLI and read the token first. Check whether
  that works, and whether the CLI can close the window, such as by reading
  stdin before anything else.
- **Can the agent read the harness's memory?** The token lives in the mod until
  it is sent. Check what a process of the same user can read of the harness on
  each platform.
- **How long is a token good for?** A few seconds covers the CLI's start. Too
  short fails on a slow machine.
- **Is a folder the right store?** It needs cleanup of unused tokens, and it
  works only while D2's guard on the state directory holds.
- **Does each harness offer the same pieces?** Other harnesses' plugins would
  need a file write, a process run with stdin, and a press the agent can't make.

## Alternatives to weigh before building

- **Hand the grant the real terminal** (`terminal: true` in `$.process.run`).
  It needs no new trust, and a probe ran a grant this way. It works only in a
  terminal session on macOS and Linux, not on Windows, the desktop app or VS
  Code. The mod can't read the grant's output, and the screen pauses for each
  grant.
- **The mod writes the policy files.** It is rejected above: two writers.
- **The CLI prints the new policy and the mod writes it.** It is also two
  writers, and the split is hard to follow.
- **A copy button.** The owner pastes the command into a terminal. It always
  works, and it is the fallback where nothing else does.
- **Ways this document didn't look at,** such as a long-running guard process
  the mod talks to, or a signature from a key the agent can't read.

## If it is built

- ADR-0029 gains a second way to prove a person acted: a press, proven by a
  token. It lists what the token rests on as a known gap.
- ADR-0003 rejects letting an agent request an exemption that the owner then
  confirms. It gains a line on the difference: the agent can't start the
  request, only the press does.
