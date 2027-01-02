# A harness mod could prove a press with a one-time token

**Status:** a proposal, not built. It waits until the Claude Code mod and the
policy commands are in use, owners have given feedback on them, every use case
is known, and the alternatives below have been weighed.

Written against `8dac79a`.

## Terms

- **Mod:** a Claude Code plugin whose hooks are a TypeScript module. It can draw
  its own buttons and dialogs, and it reaches the machine through an object
  named `$`: `$.fs` for files, `$.process.run` to run a command.
- **Press:** the owner choosing a mod's button or dialog option, such as
  **Allow** on a block.
- **Policy commands:** the planned `allow`, `deny` and related commands, and the
  files they write. They are specified in
  [#225](https://github.com/glance-labs/glance-guard/pull/225) and not built.

## The problem

A mod can show the guard's controls, and a press is meant to count as the
owner's act, as a typed command does.

The CLI can't tell that a press happened. It refuses a grant unless stdin is a
terminal, and refuses inside an agent session
([ADR-0029](../adr/0029-an-agent-cannot-grant-itself-an-exemption.md),
[ADR-0003](../adr/0003-grant-commands-are-the-owners.md)). By default
`$.process.run` gives the command no terminal, so the CLI refuses a mod as it
refuses the agent.

The mod could write the policy files itself, but the planned policy commands
check each entry, refuse locked ones, merge scopes and report what now decides.
A second writer would drift from them, so the CLI stays the only writer.

## What the CLI can see, and what the agent can fake

| Signal | How the agent fakes it |
|---|---|
| Stdin is a terminal | `script -q /dev/null glance-guard …` gives the command one |
| No session variables, such as `CLAUDECODE` | `env -u CLAUDECODE glance-guard …` |
| The parent process is the harness, not a shell | `exec glance-guard …` replaces the shell, so the harness is the parent again |
| A secret in the environment | On Linux, `/proc/<pid>/environ` shows another process's environment to the same user |
| A secret in a file the mod reads | The agent reads any file the owner can |

None of these alone tells the harness from the agent. Each fake still has to
get past D2, which denies a shell command that names both the guard and a grant
command (ADR-0029).

## The proposal

The mod leaves a one-time token where the agent's tools are denied writing, and
hands the CLI the secret half on stdin.

1. On a confirmed press, the mod makes a random token of at least 128 bits with
   `crypto.getRandomValues`.
2. It writes an empty file named after the token's SHA-256 hash into a folder of
   the guard's state directory.
3. It runs the grant with `$.process.run`, passes `$.process.hookEnv()` so Claude
   Code's session variables are set, and writes the token to stdin.
4. The CLI hashes what it read, finds the file, deletes it, and checks that it
   is a few seconds old at most. It then runs the grant as if it were typed.

The mod writes one empty file and runs the real command. The CLI still checks
and writes every policy file, and prints what it always prints.

### When the CLI looks for a token

The token is a route for the harness mod alone. A person's terminal works as it
does today.

| Stdin | Session variables | Result |
|---|---|---|
| A terminal | None | Runs, as today |
| A terminal | Set | Refused, as today: no token is read from a terminal |
| Not a terminal, with a valid token | Set | Runs |
| Not a terminal, with no token or a bad one | Set | Refused, as today |
| Not a terminal | None | Refused, as today |

Claude Code's session variables only say to look for a token, and the token
decides. A bad token never falls back to another route. The agent's own shell
calls carry the session variables, so they land on a refused row. Other
harnesses are an open question below.

### What stops the agent

- **Making a token file:** D2 denies the agent's writes to the guard's state
  directory when the call spells out the path. It misses a path that an
  interpreter builds at run time, among other gaps that FR-12 in
  `docs/SPEC.md` lists, so an agent could make a token file that way.
- **Reusing a token:** the CLI deletes the file on first use.
- **Reading a token from a file name:** the name is a hash of 128 random bits
  or more.

The token adds no protection beyond D2's guard on the state directory. It
doesn't take any away either: an agent that writes there can already write
today's grant files directly, which sit in the same directory.

## Open questions

- **Can the agent make a press?** It may send keys to the harness's terminal,
  such as with `tmux send-keys`, and pick an option that way. This holds for the
  terminal handoff too, and for today's typed grant.
- **Is stdin private?** On Linux, a process of the same user may open
  `/proc/<pid>/fd/0` of the waiting CLI and read the token first. Check whether
  that works, and whether the CLI can close the window, such as by reading
  stdin before anything else.
- **Can the agent read the harness's memory?** The token lives in the mod until
  it is sent. Check what a process of the same user can read of the harness on
  each platform.
- **Whose clock dates a token?** The file's modification time is simplest, and
  the agent could set it only by writing the file, which the first bullet of
  "What stops the agent" already covers.
- **Which folders load a mod?** A mod the agent wrote could make a token, or use
  any other route a mod has. D2's guard on the harness's plugin folders has to
  cover every folder a mod loads from.
- **Does each harness offer the same pieces?** Other harnesses' plugins would
  need a file write, a process run with stdin, and a press the agent can't make.

## Alternatives to weigh before building

- **Hand the grant the real terminal:** `$.process.run` with `terminal: true`
  pauses the harness and gives the command its terminal. It needs no new trust.
  Claude Code's mod API documents it for an interactive terminal session only,
  and rejects it on Windows. The mod can't read the command's output, and the
  screen pauses for each grant.
- **The mod writes the policy files:** two writers, rejected above.
- **The CLI prints the new policy, and the mod writes it:** also two writers,
  and the split is hard to follow.
- **A copy button:** the owner pastes the command into a terminal. It always
  works, and it is the fallback where nothing else does.
- **Ways this document didn't look at:** such as a long-running guard process
  the mod talks to, or a signature from a key the agent can't read.

If it is built, the token route changes the decisions in ADR-0029 and ADR-0003,
so a new ADR supersedes them.
