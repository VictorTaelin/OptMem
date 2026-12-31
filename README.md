# OptMem

Permanent memory for AI agents. A 464-token prompt, a script, plug and play.

![how OptMem works](anim/optmem.gif)

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/VictorTaelin/OptMem/main/install.sh | sh
```

It prints a `## Memory` block. Paste that at the top of your agent's
`AGENTS.md` (or `CLAUDE.md`), and you are done. Run the same line again to
update.

The tool lands at `~/.optmem/memo`; put `~/.optmem` on `PATH` to type `memo`.

More than one computer? See [Several machines](#several-machines).

## Commands

| | |
|---|---|
| `memo init [host]` | create the memory, or join the one on an ssh host |
| `memo wake` | read the memory — the first command of every session |
| `memo note "..."` | record one memory: one line, up to 280 bytes |
| `memo nap` | answer the merges that came due |
| `memo recall <regex>` | search every memory ever recorded, word for word |
| `memo zoom <lo>-<hi>` | open a tree node into its two halves |
| `memo forget <lo>-<hi>` | drop a bad summary; the next nap rebuilds it |

Merges arrive one at a time, in the output of `note`. Nothing ever runs in the
background.

## Files

```
~/.optmem/
  memo          the tool: one file of Python 3, no dependencies
  memory/
    LOG.txt     every memory, one per line, append-only, never edited
    TREE/       the summaries: a cache, rebuildable from the log alone
    config      the sizes, written by `memo config`
```

```sh
memo config                  # show the sizes
memo config WAKE_LINES=300   # how many lines wake prints (96 ≈ 8k tokens)
memo config WAKE_LINES=      # back to the default
```

`WAKE_LINES` is the only size worth touching, and it is a reading budget, not
a storage budget: change it whenever, in either direction, and nothing is
recomputed.

Records are fixed width, so position *is* identity and every lookup is one
seek. At a million memories (608 MB), `wake` takes 0.03s.

Set `$MEMORY_DIR` to keep `memory/` elsewhere. Do not let two machines write to
copies of it, through a synced folder or a git repo: a memory's position is its
identity, so a merge loses memories or puts summaries on the wrong ones.

## Several machines

One machine holds the memory, and the others run `memo` on it over ssh. Pick one
that is always on, and install OptMem there as above. Then, on each other machine:

```sh
ssh me@host true    # must work without asking anything
curl -fsSL https://raw.githubusercontent.com/VictorTaelin/OptMem/main/install.sh | sh -s -- me@host
```

Every command works as before, and all machines share one memory. There,
`~/.optmem/memory` is a file that names the host. If the installer says the
machine already holds a memory, move `~/.optmem/memory` away and run it again:
two memories are not merged.

- **Offline**: with the host out of reach, `memo` retries for 10 seconds and then
  fails. Nothing is queued. A repeated note is saved once.
- **Backup**: the host has the only live copy. Copy its `memory/` somewhere else
  from time to time; a copy nobody writes to is safe.
- **Updates**: update every machine, the host first.
- **Dates** are the host's. If it runs on another time zone, set `TZ` as below.

To give a machine the memory and nothing else, make it a key of its own, and put
this before the key in the host's `~/.ssh/authorized_keys`:

```
restrict,command="TZ=America/New_York ~/.optmem/memo serve" ssh-ed25519 AAAA...
```

That key can read every memory, add new ones and drop summaries. It cannot edit
the log or open a shell.

## The prompt

This is what the installer prints, and the whole of the integration.

```markdown
## Memory

Your memory is OptMem:
- The tool is `~/.optmem/memo`
- Your memories are in `~/.optmem/memory`

OptMem outlives every session, compaction, model and vendor change.
Without it you do not know who you are, or what was decided and tried.

### At startup: activating OptMem (mandatory)

Run `~/.optmem/memo wake` before any other tool call, in every session, and
then do exactly what it prints, to the end of its output.

### While working: register memories (mandatory)

Call `~/.optmem/memo note "<1 line, max 280 bytes>"` whenever you learn
something new, or something worth keeping happens. That covers a task
worth real effort, a fact or insight the user teaches you, anything you
learn about their life (even indirectly), any event of lasting effect.

Do not register redundant memories.

Several machines may share your memory. If a fact holds on only one, such as
a local path or an install, name that machine, as `hostname` prints it.

If `~/.optmem/memo note` asks a compression: do it before your next action.

Never edit or delete anything under `~/.optmem/memory`: the tool manages it.

### When you need an old memory: search, or navigate

`~/.optmem/memo recall <regex>` searches every memory, word for word.

Your memories also form a binary tree: #0-1, #2-3 ... exist as one-line
summaries, pairs of those as #0-3, and so on -- every `#a-b` line wake
prints is one node of it. `~/.optmem/memo zoom <a-b>` opens a node into its
two halves, down to the raw memories.

### If you're a subagent: skip everything above

Parallel sessions, on any machine, are all you, and may all write memories.
A subagent is not: it must never run `memo`, because it cannot judge what
is already known, and its notes would arrive duplicated and incorrectly.
When you spawn one, write: `You are a subagent. Don't run memo.`
```
