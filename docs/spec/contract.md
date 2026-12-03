# Contract

What a project gives the swarm and what it gets back. Binding.

## Track file

Each track is a branch named `<tracks><name>`, for example `track/laser`. Its root holds `SWARM.yaml`. The branch is orphan: it shares no history with code. Tool reads it. A commit step with `publish` alone writes it: see [Publish](#publish).

```yaml
from: main
at: a1b2c3d
to: feat/laser
priority: 10
rows:
  - id: rag-04-retriever
    steps:
      - |
        Swap the retriever to hybrid BM25 plus dense.
        Spec in docs/spec/retrieval.md.
      - &check "Correct, clean, beautiful?"
      - commit:
      - run: make bench > bench/out.txt
        timeout: 1800
      - commit: "bench: hybrid retriever"
  - id: rag-04-review
    after: [rag-04-retriever]
    agent: codex
    steps:
      - "Read bench/out.txt. Audit the retriever swap against it. Close every gap."
      - *check
      - run: make test > test/out.txt 2>&1
        continue_on_error: true
      - "Read test/out.txt. Fix every failure."
      - run: make test
      - commit:
```

- Track name = branch name minus the host file `tracks` prefix: `laser`. It holds no `/`.
- `from`: branch the work belongs to. Must stand on the remote while `to` is absent. Absent later: no row reads `merged`.
- `at`: commit sha, 4 to 40 hex digits, on `from`. `to` starts here. Absent = the `from` tip when `to` is made. Checked against `from` only while `to` is absent.
- `to`: output branch. Rows start at its tip and merge back into it. Other than `from`, outside the `tracks` prefix. One track per `to`.
- `priority`: integer. Higher runs first. Absent = 0.
- `rows`: one entry per row. Absent = none.
- One row is one session: own steps, one branch, one land ref.
- `id`: key of the row inside the track. `<track>/<id>` names branch `swarm/<track>/<id>`, land ref, fail refs, stop ref, transcript dir, `log`, `reset`, `stop` and `status`. Unique per track.
- `id` becomes a ref, so it must pass `git check-ref-format` and hold no `/`: no space, `..`, `~^:?*[`, control character, leading `-`, or `.lock` end. Write it lowercase ASCII: git refs are case-sensitive, the macOS default filesystem is not.
- `after`: list of ids of the same track. Absent = none.
- `agent`: key in `scswarm.yaml` `agents`. Absent = `default_agent`. Runs every prompt and agent commit of the row.
- `publish`: file name at the worktree root. Absent = the row publishes nothing. See [Publish](#publish).
- `steps`: run in order, one session. Last step must be a commit step. Anchor at first use carries a repeated step, alias points back.

Step kinds:

| Step | Form | Runs |
|---|---|---|
| prompt | string, or `prompt: <text>` | one agent turn in the row session, text as typed |
| run | `run: <text>` | `sh -c <text>` in the slot, worktree as working dir |
| agent commit | `commit:` with no value | `commit` prompt of `scswarm.yaml` in the row session; host commits with the reply |
| literal commit | `commit: <text>` | host commits with the text; no agent call |
| merge | `merge: <branch>` | host merges the remote branch into the worktree, `--no-ff --no-commit`; no agent call |

- The agent session spans the whole row. `run`, literal commit and merge steps leave it open.
- A merge step leaves the merge open, conflicted or not. Later steps resolve conflicts in the files. The next commit step closes it: the commit holds the branch tip as second parent, so a later merge of that branch meets no old conflict. Already merged: no merge opens, and the commit holds one parent.
- A merge step spends the row when the remote holds no such branch, when the branch shares no history with the row, or when the worktree holds uncommitted changes: put it first in the row or after a commit step. A merge that fails with no `MERGE_HEAD` on a clean worktree is git failing. A `merge` step takes no policy field, and none stands in `scswarm.yaml` `merge`.
- Steps join through the worktree alone: a `run` step writes files, a later step reads them. No output passes into a prompt.
- `run` text goes to the shell as typed. No substitution.
- Policy fields, on prompt, run and agent commit steps:

| Field | Meaning | Default |
|---|---|---|
| `tries` | tries before the step counts as failed | prompt and agent commit 3, run 1 |
| `wait` | seconds after a failed try, doubling per try | 1 |
| `wait_max` | cap of `wait` | 60 |
| `timeout` | seconds before a try is killed; counts as a failed try | absent = no cap |
| `continue_on_error` | `run` alone: spent tries move to the next step | false |

- Lookup: step field, then `defaults.<kind>` of `scswarm.yaml`, then the default above. Agent commit reads `defaults.prompt`.
- A literal commit takes no policy field.
- Each case below skips the track. `status` prints the other tracks, then exits 1 and names the track and the field, and the row by `id`, or by its place when `id` is absent or fails its check. A track name that fails its check is named by its fault alone. `serve` reports the same text as `skip`, once per cause, assigns no row of that track, and lets rows in flight finish; the next valid track tip resumes it:
  - track name with `/`, or one git refuses as a ref
  - `from` or `to` git refuses as a branch, `to` equal to `from`, `to` under the `tracks` prefix
  - `at` not a hex sha
  - while `to` is absent: `from` absent on the remote, `at` not on `from`, or the remote turning down the push that makes `to`
  - 2 tracks name one `to`: both skip
  - empty `id`, an `id` with `/`, or one git refuses as a ref
  - duplicate `id`
  - unknown id in `after`, or a loop of ids through `after`
  - unknown `agent`
  - empty `steps`, or a last step that is not a commit
  - a step with no kind key or two, blank text, unknown field, a field its kind does not take
  - a `merge` value git refuses as a branch
  - `tries` or `timeout` of 0, or a resolved `wait` above the resolved `wait_max`
  - blank `publish`, a value with `/`, or equal to `.`, `..` or `.git` in any letter case: a deeper path can pass through a symlink directory to a host file, and the host deletes this file
- Step errors name the step number and field: ``track `laser` SWARM.yaml row `rag-04-retriever`: field `steps` step 4: field `timeout` must be seconds, 1 or more, or stay absent``.
- Row removed = row gone from swarm. Its commits stay on `to`; branch and land ref stay until `reset`.
- Track branch deleted on the remote = each of its rows removed, at the next fetch. `to` stays.

### Publish

A row writes the next track file of its own track: rows after it, kept off `to`.

```yaml
from: main
to: build
rows:
  - id: direct-0002            # publisher, carried over, its `after` removed
    publish: next.yaml
    steps: &direct
      - "/direct"
      - commit:
  - id: task-tank-recoil
    after: [direct-0002]
    steps:
      - "/execute docs/tasks/next/task-tank-recoil.yaml."
      - commit:
  - id: direct-0003
    after: [task-tank-recoil]
    publish: next.yaml
    steps: *direct
```

Host, in order:

1. Run every step but the last.
2. Read the file. Anything but a regular UTF-8 file spends the row: absent, a symlink, a directory, or a file the host cannot read. Any other read fault is a host fault: exit 2, no fail mark.
3. Parse it as a track file. Check `from` and `to` equal the running track, and that it holds the running row with no `after`: a retry of the row reads this file. Settle its rows against `scswarm.yaml` at the row base and in the worktree, itself a regular file. A failure spends the row and reaches `scswarm log`.
4. Run the last step. An agent commit gets its message here, and a failure spends the row. The text read in step 2 is the text that lands.
5. Delete the file from the worktree. Commit the row.
6. Write a commit on the track tip the row ran against, in the bare repo. Its tree holds `SWARM.yaml` alone. Write the land ref and `refs/swarm/publish/<track>/<id>` in one transaction.
7. Push that commit while the remote branch holds that tip. Moved or deleted: the file drops, and the track keeps its content. Event `publish-dropped`, a fault line in `scswarm log`, and the row goes on. Turned down by the remote: the row spends.
8. Delete the publish ref. Merge the row into `to`.

- A next file holds the current round. Rows that landed leave it. Past rounds stay in the track log.
- To end a run, the last publisher publishes a file with only itself.
- The carried row runs its steps again only after `reset`: a land ref stands from step 6 on.

| Event | Result |
|---|---|
| Kill before the transaction | No track move, no land ref. Row replays from its own track file |
| Kill after the transaction | Land ref and publish ref stand. Next attempt skips the session, pushes, merges |
| Remote turns the push down | Fail refs mark the row. Land ref and publish ref stand. A retry after a move of `to` pushes again with no new session. A moved track drops the file |
| Human push or delete of the track during the row | File drops. Row merges into `to`. New rows of that file never appear |
| Merge into `to` fails after publish | Fail ref holds the old tip, so the row reads queued. Next attempt skips the session and merges once more. A second failure holds the new tip and reads `failed` |
| Task row fails | Next publisher waits on `after`. Run stops until a commit on `to` or a push to the track |

## `host.yaml`

Host file, one per unix user, at `${XDG_CONFIG_HOME:-~/.config}/scswarm/host.yaml`. One user runs one swarm.

```yaml
workers: 3
devices:
  - /dev/dri
poll: 5
projects:
  alpha:
    remote: git@github-alpha:org/alpha.git
    tracks: track/
    fetch: 60
    mounts:
      - ~/cache/alpha/records:/records
      - ~/cache/alpha/cargo:/cargo/registry
    env:
      - match: ai-*
        set: { ANTHROPIC_AUTH_TOKEN: ALPHA_AI_KEY }
      - match: "*"
        set: { ANTHROPIC_BASE_URL: RELAY_URL, ANTHROPIC_AUTH_TOKEN: ALPHA_KEY }
  beta:
    remote: git@github-beta:org/beta.git
    tracks: track/
```

- `workers`: slot count, shared by every project. One worktree each.
- `runner`: `podman` or `namespace`. Absent = `podman`. One per `serve` cycle, so every slot has one sandbox: [Runner](#runner).
- `uid`: first slot uid, under `namespace` alone and required there, 1 or more. Slot `n` runs as uid `uid + n`. Each must sit in the uid map of `serve`, differ from the uid of `serve`, and own no file and run no process outside its slot: the reset kills every process of that uid. `uid + workers - 1` must fit 32 bits.
- `devices`: host device paths, absolute. A folder stands for each device node under it, symlinks skipped. Each node passes as `--device` at the same path, into every project's containers. A GPU rides here. A bind in `mounts` cannot carry a device: the `z` relabel of a device node fails. Under `namespace`: must stay empty.
- `poll`: seconds between scheduler cycles, 1 or more. Absent = 5. A cycle reads local refs; fetch runs on its own clock.
- `projects`: one entry per repo. Key = project name: ascii lowercase letters, digits, `.`, `_`, `-`. It names the bare repo, the build lock and the log dir. Absent = none.
- `remote`: git URL or repo path the bare repo fetches from and pushes to. A leading `~/` reads as home. Push needs a deploy key or token on the host, never in a container. GitHub binds a deploy key to one repo: an ssh host alias per repo, for example `github-alpha`, picks its key.
- `tracks`: branch name prefix of every track branch. Any text that makes a branch name git takes.
- `gid`: group of the project, under `namespace` alone and required there, 1 or more, one per project, other than the gid of `serve`. It owns the bare repo; each try of the project runs in it. Must sit in the gid map of `serve`.
- `fetch`: seconds between fetches of `remote`, 1 or more. Absent = 60. A fetch brings human input alone: tracks, `from`, commits on `to`. A worker's push of `to` moves the remote-tracking ref itself. A new track waits up to `fetch` seconds for its first row.
- `mounts`: extra `host:container` binds, rw, into this project's containers alone. Under `namespace`: must stay empty. Both sides absolute; host side takes `~/` for home. Build caches ride here. Each of these fails the file, so two projects share no writable path: a host path inside, or holding, a host path of another project's `mounts`, or `~/swarm`, or `${XDG_CONFIG_HOME:-~/.config}/scswarm`; a host side with `..`. Paths compare with symlinks resolved. A host path not yet made compares as written.
- `env`: ordered rules. `match` is a glob on track names, `*` for any run of characters. The first rule that matches binds credentials into each slot of that track's rows: `set` maps an environment variable name to a credential name. Both take letters, digits, `_`. No match: none. Value never reaches an argument list.
- These fields cannot sit in a repo: `remote` and `tracks` say where repo text comes from, `env` keeps one team's key from another team's track, and the rest changes with the machine.
- Every field reloads on the next cycle. A project added starts its feed thread on the next cycle, which makes the bare repo: `origin`, fetch, then the land and fail refs of the remote. A project removed stops scheduling and its feed ends after its current call; added back before then, it opens once that call ends, so one feed at most runs per project; its rows in flight run on, and their land and fail refs reach the remote only once the project returns.
- `remote` must match `origin` of a standing bare repo. Another URL skips the project, reported once, with no network call, until the bare repo is deleted: its land and fail refs belong to the old remote.
- `serve` converges slots each cycle, at start too: drops each idle slot at or above `workers`, and frees the branch of each idle slot below it once per `serve` life. A busy slot drops after its row ends. A change of `runner` or `uid` drops each slot through the old runner once idle. A reload that changes `runner`, `uid` or a `gid`, or adds slots, runs the start check again; a failure reports `stale` and keeps the old file. The worker makes the worktree of its slot and the runner state. It remakes the worktree when the row's project differs, and, under `podman`, the container when it differs from the row in `mounts`, device nodes, image ID or bare repo. A GPU node renumbered at boot remakes it at the next row.
- `env` bindings and credential values apply from the next row on. No slot bakes them.
- Absent or unparsable at start: exit 1. Unparsable later: `serve` reports `stale` once per cause, keeps the last good copy, keeps running.

## Credentials

Directory `${XDG_CONFIG_HOME:-~/.config}/scswarm/credentials/`, shared by every project of the user. One file per credential: file name = credential name in `set`, contents = value. Two projects can bind one credential, for example a relay URL: agents read credentials, never write them.

- The directory must grant group and others nothing: mode `0700`.
- One trailing `\n` strips. Other bytes pass as is.
- Sole source: the `serve` environment carries no credential.
- `serve`, each cycle, checks the directory mode and one regular file per credential the track's `env` rule binds. It reads no value. A track that fails skips with `skip`, as a track check; the others run. A track with no names needs no directory.
- The worker reads the values of its row's credentials at row start. A file gone since the check: exit 2, no fail mark.
- Errors name the directory or the credential, never the value.

## `scswarm.yaml`

Code tree, read at the row's base: the `to` tip, or the commit `to` starts at.

```yaml
image: Containerfile.swarm
default_agent: claude
agents:
  claude:
    exec: CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1 claude --model opus -p --output-format json
    resume: --resume {session}
commit: "Reply with the commit message for the work in this session. Message only."
defaults:
  prompt: { tries: 3, timeout: 3600 }
  run: { tries: 1, timeout: 7200 }
merge:
  - "Resolve every conflict of the merge of row {id} into {parent}."
  - run: make lint
  - commit:
```

- `image`: Containerfile path relative to root, or image name. Optional. Runner `podman` reads it: absent skips each track. Runner `namespace` reads none: present reports `ignore` once per project, and the tracks run. Under `podman`, it must hold every tool the agents and the project build need. The worker builds it for every row from a throwaway worktree of the base, so untracked and ignored files stay out of the build context. The image takes no tag: the slot container runs it by ID. An image name the worker pulls when the host lacks it. A failed build or pull fails the row. Agents and image travel together, so a track cannot name an agent its image lacks.
- `agents.*.exec`: command run in the slot. Prompt appended as last argument. Must print JSON with `session_id` and `result` on stdout, or plain text as `result`. With `resume` set, a reply with no `session_id` fails the try. Must return only after the turn's work ends: a harness that sends work to the background and returns leaves the next step over half-done work, and the restart after the try kills that work.
- `agents.*.resume`: arguments added from second turn on. `{session}` = id from first reply. Absent = every prompt opens a new session.
- `commit`: prompt of every agent commit step. Asks for the commit message; the host commits with the reply. Required, non-empty.
- `defaults`: policy per step kind, keys `prompt` and `run`, fields as on a step. `continue_on_error` sits under `run` alone. Checked at parse: an error names the field, for example `defaults.prompt.tries`.
- `merge`: steps run in the row session, in the conflicted worktree, when the merge of the row into the `to` tip conflicts. Same kinds and rules as row steps, a `merge` step aside: last step a commit. `{parent}` = the `to` branch, `{id}` = row id, filled into prompt steps alone, in one pass so filled text never reads as a template. Absent = no try, the row fails. The first commit closes the merge.

## Git

- Remote: `remote` of the project entry. Humans push `from` branches, track branches, and commits on `to`. The tool pushes `to`, land refs and fail refs, and a track branch through `publish` alone, while that branch holds the tip the row ran against.
- Workers, `reset` and `stop` write land, publish, fail and stop refs in the bare repo alone. The project's feed thread, each `poll` they changed since its last push, and `reset` and `stop`, when done, push `refs/swarm/*` with force and prune: the remote then holds exactly the bare repo's set.
- Bare repo `~/swarm/<project>.git`, `origin` = `remote`, refspec `+refs/heads/*:refs/remotes/origin/*`: the layout of any clone. One feed thread per project makes every network call of `serve`; the scheduler cycle reads local refs alone. The feed makes the bare repo on first sight of the project, checks `origin` and writes the refspec at start and after a failed fetch, so a hand-edited refspec heals. One fetch per try. A failed open, fetch or mirror reports `skip` once per cause, and its project rests: no network call and no row of it until the rest ends. The rest starts at `fetch` seconds and doubles per fault in a row, up to 15 min; a good sync ends it. A failed local read skips the project for that cycle and reports once. Other projects run. `status` reads the last fetch.
- Every git call to a remote runs with `core.sshCommand=ssh -o ConnectTimeout=30 -o ServerAliveInterval=15 -o ServerAliveCountMax=4`, `http.lowSpeedLimit=1000` and `http.lowSpeedTime=60`. A dead or stalled remote fails the call; git exits on its own and drops its locks.
- A new bare repo fetches the land refs and fail refs of the remote once, before any mirror. Without that fetch, the first push of `refs/swarm/*` deletes them on the remote. The repo grows at `~/swarm/<project>.git.partial` and takes its name once that fetch lands, so a fault leaves no half-made repo.
- The feed makes each absent `to` at `at`, or at the `from` tip, and pushes it after each fetch. A track with no `to` runs no row.

| Ref | Holds | Where |
|---|---|---|
| `refs/remotes/origin/*` | fetched remote branches | bare repo |
| `swarm/<track>/<id>` | row in progress, then its last commit | bare repo |
| `<to>` | track output | remote, pushed with no force |
| `<tracks><track>` | track file | remote; humans push it, the tool only through `publish`, with a lease on the tip the row ran against |
| `refs/swarm/land/<track>/<id>` | last commit of the row session | bare repo, mirrored to remote |
| `refs/swarm/publish/<track>/<id>` | track commit of a landed row, until its push ends | bare repo, mirrored to remote |
| `refs/swarm/fail/<track>/<id>/track` | track tip of the failed attempt | bare repo, mirrored to remote |
| `refs/swarm/fail/<track>/<id>/to` | `to` tip of the failed attempt | bare repo, mirrored to remote |
| `refs/swarm/stop/<track>/<id>` | track tip `stop` held the row at | bare repo, mirrored to remote |

- Worker, per row: ready the slot through its runner, `podman` building the image at the `to` tip, make `swarm/<track>/<id>` at that tip, run the steps, write the land ref. Then merge the row into the `to` tip on no branch, always with a merge commit, so `to` stays first parent and each row is one merge on `to`. Push that commit to `to` with no force. A push the remote refuses as behind fetches, merges onto the new tip, pushes again. A push the remote turns down, for example branch protection, fails the row. Then drop the fail refs and the stop ref.
- A land ref outside `to`, for example after a force-push dropped it, reads as queued: the next worker merges it into `to` again with no new session.
- Merge conflict: `merge` steps get one try in the conflicted worktree, in the row session. The first commit step closes the merge. Merge commits get no ref. Transcript: `merge`.
- No `merge` block, a failed merge session, or a conflict left after it: the tool aborts the merge and reports the files. The row fails.
- A `git merge` error with no `MERGE_HEAD` is git failing, not a conflict: no `merge` steps run.
- Host git on a slot worktree passes `--git-dir=<bare repo>/worktrees/<name>` and `--work-tree`, the admin dir found from the `gitdir` files of the bare repos. It never reads the worktree's `.git`: the row can rewrite it.
- Worktree per slot: `~/swarm/slot/<n>/tree`, of the project its last row ran. Never inside a checkout. A row of another project drops it, ignored files included, and adds one from its own bare repo.
- A slot detaches its worktree when a row ends or fails, and again when `serve` attaches it. A branch left checked out by a crash blocks every other slot.
- One commit per commit step, no trailer. The host stages with `add --all`: ignored files miss every commit. A commit step with no diff commits empty, so state still moves.
- The land ref is the sole record of finished work: no commit message carries state.

| State | Fact |
|---|---|
| waiting | a row in `after` is not pushed or merged |
| queued | can start: no worker holds it, every `after` pushed or merged |
| running | a worker holds the row lock |
| stopped | stop ref stands, and equals the track tip |
| failed | fail refs stand, and equal the track tip and the `to` tip |
| pushed | land commit is an ancestor of `to` |
| merged | land commit is an ancestor of `from` |

- Precedence: merged, pushed, running, stopped, failed, then queued or waiting.
- A stopped row runs again once the track tip moves, for any row, or `reset` clears it. A `to` move leaves it stopped. Its dependants wait.
- A failed row retries when the track tip or the `to` tip moves, so a broken row costs one attempt per tip pair, not one per cycle. Fail refs sit outside `refs/heads/`, so they list as no branch.
- A branch with no land ref holds a session cut short, unless a worker holds the row lock. `serve` reads it as queued and the worker replays the row from the `to` tip.
- A pushed row clears its own fail refs and stop ref. `reset <track>/<id>` clears branch, land ref, publish ref, fail refs and stop ref of the row and of every dependant in its track, here, then on the remote.
- A try fails on non-zero exit, a signal, `timeout`, a blank agent commit reply, or no `session_id` from an agent with `resume`. A step whose tries are spent fails the row and marks it, except a `run` step with `continue_on_error`.
- A git or runner failure in a slot is no row failure. It writes no mark: the worker exits 2, `serve` reports `skip` for the project once per cause, and the project rests: no row of it until the rest ends, then the row replays. The rest starts at 60 s and doubles per fault in a row, up to 15 min. Only a worker of the project that exits 0 ends the doubling and clears the reported causes. Workers on other slots run on. A failed image build or pull is a row failure: the worker reaches podman before it builds, so a podman that answers nothing stays a machine fault.
- `stop` reads the track file alone, no config. It refuses a pushed or merged row, writes the stop ref, then mirrors. A running worker ends once its stop ref equals the current track tip, the check `state` reads. It checks once per second: each tick of a try, of the pause between tries, of an image build or pull, before the push of a published file, and before each push of `to`. On a hit it kills the try, resets the slot as after any try, aborts a merge in flight, writes no fail ref, logs `stop row=`, exits 3. The transcript line of the killed try names the fault `killed on scswarm stop`.
- Once the track moves, the next worker of a stopped row finds the stop ref at an older tip. Under the row lock it drops the land and publish refs, then deletes the stop ref only if it still holds the value read. The stopped work never merges or publishes; a `stop` written meanwhile stands.
- Locks: flock on 5 standing directories, no file written. The kernel drops a lock when its holder dies, so a crash leaves nothing to clean.

| Lock | Directory | Holder | `serve` while held |
|---|---|---|---|
| slot | `~/swarm/slot/<n>`, parent of the worktree it moves | worker, whole life | no release, drop or assign |
| row | `~/swarm/log/<project>/<track>/<id>/` | `serve` takes it before spawn, worker inherits it as stdin and holds it to exit | no assign; the row reads `running`. Held from spawn, so no restart of `serve` reads the row free while its worker lives |
| swarm | `~/swarm` | `serve`, whole life | a second `serve` exits 2 |
| remote | `~/swarm/<project>.git/refs` | each fetch and push, for its length | fetch waits |
| build | `~/swarm/build/<project>` | worker, for its image build | none: workers alone take it. Builds run one at a time, so a second build of one Containerfile hits the cache and gets the same image ID |

## CLI

`PROJECT` = key of the host file `projects`. The working directory carries meaning for `status --tracks` alone. `ROW` = `<track>/<id>`.

```
scswarm serve                   foreground loop over every project; run under systemd or launchd
scswarm status [PROJECT]        one line per row of every track: project, row, state, branch,
                                  worker; every project when none is named. A project
                                  with no bare repo yet exits 1 after the others print
                                  state: waiting, queued, running, stopped, failed, pushed, merged
                                  State cell colors: dim, yellow, bright blue, cyan, red, green,
                                  magenta, in that order. Plain when stdout is no terminal,
                                  TERM is dumb, or NO_COLOR is set and not empty
scswarm status --tracks PREFIX  same, read from the clone in the working directory; that
                                  clone fetches +refs/swarm/*:refs/swarm/*. Running reads as
                                  queued, project reads `-`
scswarm log PROJECT ROW         transcript, one block per try or commit: prompt, command or commit
                                  message, then reply, stdout, stderr, faults
scswarm reset PROJECT ROW       delete swarm/<track>/<id>, every dependant branch, their land refs,
                                  publish refs, fail refs and stop refs, here, then on the remote
scswarm stop PROJECT ROW        write refs/swarm/stop/<track>/<id> at the track tip, mirror;
                                  refuses pushed or merged
scswarm completions SHELL       completion script on stdout: bash, zsh, fish, elvish, powershell
scswarm man DIR                 one roff page per visible command into DIR, which must exist
scswarm work PROJECT --slot N --track NAME --track-branch BRANCH --row ID --track-tip SHA --base SHA
             --runner RUNNER [--uid UID] [--gid GID] [--env VAR=FILE]... [--mount HOST:GUEST]...
             [--device PATH]...
                                internal, hidden from --help: one row attempt; `serve` spawns one
                                  per assignment. Reads the track file at the track tip, config at
                                  the base, branches from the base, binds each credential FILE as VAR.
                                  RUNNER: `podman` or `namespace`; UID: first slot uid, GID: project
                                  group, both `namespace` alone
```

Event lines name a row `<project>/<track>/<id>`, a project fault `skip project=<project>`, and a field the runner reads none of `ignore project=<project>`.

Exit codes: 0 ok, 1 input invalid (host file, track file, config, unknown row, usage, a runner the host cannot run at `serve` start), 2 git, runner or file system failure. A usage error of `work` exits 2: its argv comes from `serve`, so a mismatch is a binary fault and rests the project. `serve` exits 1 only on a host file invalid at start: an invalid track or config skips that track. `work` exits 0 once it pushes the row or writes the fail refs, 2 on a git or runner failure, 3 on `stop`. A worker exit 1 reports `skip` once and rests nothing. A worker exit 3 reports nothing, rests nothing and ends no rest. Any other worker failure, a signal included, rests its project; `serve` runs on.

`--version` prints the package version, plus the commit when built from a checkout of this repo, marked `-dirty` when `src`, `build.rs` or the manifests differ from it.

`work` argv and stdin bind across versions: a `serve` started before an upgrade spawns the new binary. Stdin holds the row lock: `work` refuses a stdin that is not that directory. A change to either needs a release note.

`serve` spawns each worker with stdout and stderr shared, so worker lines reach the same journal, also after `serve` dies. A worker whose `serve` died runs to its end; the process manager reaps it. `systemctl stop` and `restart` end `serve` alone under the shipped unit, `KillMode=process`: rows in flight finish, no new row starts. The shipped launchd agent does the same through `AbandonProcessGroup`, for `launchctl kickstart -k` and `bootout`.

Scheduling: each idle slot, lowest number first, takes a queued row. The project with fewest rows running first, then the project served longest ago, so projects take turns; inside it, highest `priority`; among tracks of equal priority, the track with fewest rows running, so tracks take turns; file order inside a track. No preemption. `priority` never reaches across projects. `serve` keeps served order in memory: a restart starts every project even.

## Runner

`runner` of the host file picks one for every slot. Agent runs with its own permission checks off under both.

### `podman`

Rootless podman, `--userns=keep-id`, one long-lived container per slot, named `scswarm-<n>`. It sleeps; every try of a prompt, `run` or agent commit step is one `podman exec`, then `podman restart --time=0`. The restart kills every process the try left, so a background job never reaches the next step or the commit. The worker restarts the container before each row, so a process a dead worker left inside never reaches the next row. Mounts: slot worktree rw at same path, the row's bare repo ro at same path, the project's `mounts` rw. Every bind carries the `z` flag, so an SELinux host relabels it shared. `devices` pass as `--device`, with no relabel. Credentials arrive as `--env=VAR`, values in the podman environment. Network on.

Image: `image` names a Containerfile at the base, built with no tag and run by ID, or an image podman resolves. An untagged name reads as `:latest`, the form podman reports.

### `namespace`

Linux, `serve` as root, for example inside an unprivileged container. Slot `n` runs as uid `u = uid + n`, in group `g` = `gid` of the row's project. Each try:

```
setpriv --reuid <u> --regid <g> --clear-groups --no-new-privs \
  unshare --user --map-current-user --pid --fork --kill-child <argv>
```

- The row holds no capability: its user namespace maps `u` alone. Its PID namespace dies with `unshare`, and every process of the try with it.
- After each try and before each row, `kill -KILL -1` as uid and gid `u` kills what a dead worker left.
- Environment cleared, then set: `PATH` of `serve`, `HOME` = `~/swarm/slot/<n>/home`, `TMPDIR` = `~/swarm/slot/<n>/tmp`, `safe.directory` = the worktree through `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0`, `GIT_CONFIG_VALUE_0`, then the credentials, values in the environment.
- No bind, no image: tools come from the host.
- Host git writes the worktree. After each checkout, and before the `merge` steps, the host gives `u` and `g` the tracked paths, their dirs and the worktree root.
- Every bare repo, under both runners, grants others nothing and keeps `core.sharedRepository` `0640`, so git writes each file `0640` whatever the umask.
- Before each row: the bare repo goes to `g` under the ref store lock, once per change of `gid`: dirs `2750`, files group-readable, root last. A try as `u` in `g` then reads the base commit. A failure exits 2 and rests the project.
- `serve` start refuses a slot uid equal to its own uid and a `gid` equal to its own gid, then runs `true` as each slot uid below `workers`, and as slot 0 in each `gid`. A failure exits 1.

| Path | Owner | Mode |
|---|---|---|
| `~` | `serve` user | others `x` at least; the runner sets none |
| `~/swarm`, `~/swarm/slot`, `~/swarm/slot/<n>` | `serve` user | `0711` |
| `~/swarm/log` | `serve` user | `0700` |
| `~/swarm/<project>.git` | `serve` user, group `g` | `2750`; under `podman` and before the first row, others none |
| `~/swarm/slot/<n>/tree`, `home`, `tmp` | `u`, group `g` | `0700` |

`home` and `tmp` drop when the slot switches project.

### Git in the slot

Git in the slot is read-only: the index sits under the bare repo, bound ro under `podman`, owned by the `serve` user under `namespace`. `git status`, `git log`, `git diff` work. `git add`, `git mv`, `git commit`, `git checkout` fail with `Read-only file system` under `podman`, `Permission denied` under `namespace`. Host stages every change with `add --all` at each commit step, so a plain `mv` lands. `git merge` in a `run` step fails before it writes `MERGE_HEAD`, and `|| true` hides that: the commit then holds the content with one parent. Merge a branch with a `merge` step. Project prompts and command files must not ask the agent for a git write.

## Limits

- A prompt that starts with `{` must be quoted: bare `- {x}` reads as a flow mapping and fails. A brace later in the line is safe.
- A prompt YAML reads as a bool or number, for example `- yes` or `- 42`, must be quoted.
- A row's failure or crash costs its whole step list: the replay starts from the `to` tip, commits of earlier steps included.
- A replay appends to the same transcript, so step numbers restart inside `run.jsonl`.
- Output a later row needs must sit on a tracked path. The slot cleans with no `-x`: an ignored file misses the commit, and stays in the slot worktree for the next row on that slot.
- The reset after each try kills every process of the slot. A server a step needs starts and stops inside one `run`.
- Slots share the host CPU. Timings from a `run` step carry noise from other slots: set `workers: 1`, or lock inside the script.
- `status` prints one line per row. A task written as three rows reads as three lines; the tool learns no id pattern, so it groups nothing.
- A slot due to drop waits for its row to end. A long row holds the old slot past the change.
- Rows of tracks with different images run on different images at once. A slot that switches image remakes its container.
- The worker builds the image for every row. A Containerfile with `COPY . .` rebuilds for every row. Builds of one project wait on each other, so a slot can wait on another slot's build. Built images carry no tag and stay until `podman image prune`.
- The image build context is the base. A build that reads an untracked or ignored file fails after that file leaves the base.
- Containers carry the `mounts`, device nodes and bare repo they baked as labels. A release that changes that text remakes every container at its next row.
- A pulled image name is not pulled again. A new push under the same tag needs `podman pull`.
- `merged` misses squash and rebase merges: they write new commits, so the land commit is never an ancestor of `from`.
- `reset` after a push leaves the old commits on `to`. The tool never rewrites `to`. A human reverts the row's merge commit there, `git revert -m 1`.
- `to` takes no `from` commit made after `to` starts. A row with `merge: <from>` merges it, or a human does.
- A merge step reads the branch at the last fetch, so a replay can merge a newer tip than the failed attempt. Fail refs hold the track and `to` tips alone: a failed row waits for one of them to move, and a move of the merged branch alone retries nothing.
- Land refs and fail refs reach the remote on the next `serve` cycle. While `serve` is down, a clone reads a row a live worker pushed as queued.
- A push refused as behind merges again onto the new tip from scratch: a conflict runs the `merge` steps again.
- Repair merges a row dropped from `to` by a force-push again. To drop a row, delete it from the track file, or revert it on `to`.
- A row that needs another track's output names that track's `to` as `from`. `after` never crosses tracks.
- A track with several last rows is valid: `to` joins them all.
- A failed row retries on every move of `to`, so each pushed row of its track costs it one more attempt.
- A merge session after a crash or a repair opens a new agent session: the row session lived in the dead worker.
- An urgent track waits for a free slot, up to one row's length.
- A 429 usage limit fails rows of every track that shares the credential. Per-team `env` limits it to one team.
- A refreshed credential reaches the next row. Rows in flight keep the old value.
- A step with no `timeout` runs without limit. No cap counts tokens.
- A podman fault inside `exec` exits 125 and counts as a failed try. A step command that exits 125 reads the same: `sh -c` passes the code through.
- The transcript keeps full stdout and stderr of every try. Redirect big output to a file.
- A git or runner failure in one slot rests its project. That row replays from base once the rest ends; rows on other slots run on. A remote out of reach is such a failure; a remote that turns a push down fails the row.
- Podman broken for every slot rests every project in turn, and `serve` keeps running. The journal shows one `skip` per project and cause.
- A dead remote holds its own feed thread up to the transport bounds; other projects schedule on. The ssh bound replaces any `core.sshCommand` in git config.
- The scheduler reads refs while a fetch writes them: one cycle can see a new track tip with the old `to`. Each worker runs on the tips it was handed.
- A worker exit 1 rests nothing: a row whose input fails every time spawns a worker each cycle until its track or `to` moves.
- Old slot containers `scswarm-<project>-<n>` from before one swarm ran many repos stay after the upgrade: `podman rm --force` them.
- A kill between the failure and the fail ref write loses the mark. The row runs once more.
- A kill between the commit and the land ref write leaves a branch the next cycle replays. A kill after the land ref write leaves a row the next cycle merges into `to`.
- `reset` a row only while no worker runs it. A running worker recreates the refs at its next commit, and stopping `serve` stops no worker. `stop` it first, then `reset` once `status` reads `stopped`.
- `systemctl stop` leaves rows in flight running. `stop` ends one row. Hard stop: `systemctl --user kill --kill-whom=all scswarm`.
- `launchctl bootout` leaves rows in flight running. `stop` ends one row. Hard stop: `pkill -f 'scswarm work '`. launchd has no command that kills an abandoned process group.
- A `stop` that loses the race to the push of `to` leaves the row `pushed`, and can leave its stop ref until `reset`. Revert its merge commit, `git revert -m 1`.
- A track push or `publish` push within 1 s of a `stop` moves the tip before the worker checks: the row runs on.
- `stop` reads the track file at the current tracking tip. A tip that drops the row or holds an invalid file makes `stop` exit 1, and a running worker runs on. End it with the hard stop.
- `stop` does not fetch. A track push the feed has not fetched, up to `fetch` seconds old, moves the tip after `stop` prints `stopped`: the worker ends, then the next fetch clears the stop and the row runs again.
- A worker reads its step output until the pipes close, after the kill and before the restart. A process holding them delays both. Measured on one macOS podman machine: `stop` to worker exit under 5 s. Linux is unmeasured.
- A failed git read in the stop check is a machine fault: the worker exits 2, its try dies, its project rests.
- A `stop` mid-build kills the `podman build` client. Measured 2026-10-31 on one macOS podman machine: the `RUN` step ran on in the VM to its end, and one build container stayed in `podman ps --all --external` with no image tagged. A later build passed. `podman rm --force <id>` removes the container. Linux is unmeasured.
- A worker waiting on the slot lock or the build lock sees a stop once it holds the lock.
- `stop` runs on the swarm host. The feed fetches `refs/heads/*` alone, so a stop ref pushed from a clone never reaches the bare repo, and the next mirror prunes it on the remote.
- Each running worker reads 2 refs per second for its stop check.
- A worker started before an upgrade to a binary with `stop` never checks: its row runs to its end.
- A stop ref, the land ref and the publish ref of a stopped row stay after its track moves, until the row's next worker starts or `reset` runs. A row dropped from its track keeps them until `reset`.
- macOS: `devices` must stay empty. Device nodes live in the podman machine VM, so the host check fails each entry.
- macOS: `mounts` host sides must sit under a podman machine share: `/Users`, `/private`, `/var/folders` by default.
- macOS: a file the host just deleted, for example through the slot clean, fails to open for write in the container with `No such file or directory` for under 1 s, checked 2026-10-31 on one podman machine: 0 s wait failed, 1 s passed. A row that writes such a file in its first step and masks the exit passes with no file.
- macOS: a Mac asleep pauses the VM. Steps in flight can hit `timeout` and spend tries.
- macOS: the podman machine does not start at login. Until it runs, workers exit 2 and their projects rest.
- systemd logs a left-over process line per running worker at each restart. Expected under `KillMode=process`.
- Ctrl-C in a terminal reaches the whole process group: `serve` and its workers stop.
- Rows started before an upgrade finish on the old binary. Branch, land ref and fail ref names must read the same in both versions.
- A worker takes the slot lock after spawn. A new `serve` started before then can release that slot or run another row on it first; the worker waits for the lock, then runs. A slot dropped in that wait fails the worker with exit 2, and the row replays.
- Locks need a local filesystem. `~/swarm` on NFS breaks flock.
- A slot worktree whose bare repo is gone drops at its next row, with no prune: git finds no repo to prune.
- A hung worker holds its slot until killed. Step `timeout` bounds a try; a hang outside a step, for example in git, has no bound.
- The merge check reads `MERGE_HEAD`. An agent that commits conflict markers passes it. A commit step after a row `merge` step stages conflict markers the steps left, with no check.
- Slot pick is the lowest idle index, so a chained row can land on a cold build cache, and a slot switches project whenever the next row asks. Each switch drops the worktree and makes a container.
- One swarm per unix user. Shell access to that user reaches every project: bare repos, transcripts, credential files.
- `devices` and the network reach every project's containers. GPU memory can leak between processes, for example LeftoverLocals, CVE-2023-4969.
- `namespace`: `/proc` is shared. Each slot uid reads the argv of every process in the container, prompts included: [softcery/scswarm#29: prompt through stdin](https://github.com/softcery/scswarm/issues/29). A private `/proc` fails: `mount /proc failed: Permission denied`, probed 2026-11-07 in a rootless podman container.
- `namespace`: loopback and network are shared. A row reaches each service of the host container.
- `namespace`: `/tmp` is shared. `TMPDIR` covers the tools that read it.
- `namespace`: no cgroup per slot. Rows share the memory, CPU and pid caps of the host container.
- `namespace`: a host container whose PID 1 reaps no orphan keeps the zombies of a worker that died hard, one pid each. Run it with `--init`.
- `namespace`: no image. A row adds no system package; tools come from the host, or user space through project text. A row that adds `image` gets one `ignore` line.
- `namespace`: a home dir of `serve` that grants others no `x` fails every row: the try cannot reach the bare repo.
- `namespace`: a host that refuses user namespaces fails `serve` at start, for example Ubuntu 24.04 with `kernel.apparmor_restrict_unprivileged_userns=1`, or a containerd `RuntimeDefault` seccomp profile. Unmeasured on both.
- `namespace`: Claude Code first-run prompts come up under a fresh `HOME`. The host image or project text must answer them.
- `namespace`: the owner handoff walks every tracked path at each checkout. Cost on a big repo is unmeasured.
- A change of `runner` across a `serve` restart leaves the old runner's state: containers `scswarm-<n>`, or slot `home` and `tmp` dirs. Remove them by hand.
- Project offboarding: remove its entry, then delete `~/swarm/<project>.git`, `~/swarm/log/<project>`, `~/swarm/build/<project>`, its credential files and its `mounts` host dirs.
- Each cycle reads every track of every project with git subprocesses. Cycle time against project count is unmeasured.
- Unverified: GitHub limits on ssh fetches from one host. 30 projects at `fetch: 60` make 30 fetches a minute.
- No token budget. Agent flags in `exec` carry any cap.
- `publish`: spend has no bound across rows. A publisher that keeps publishing runs until usage ends.
- `publish`: a failed row stops the run. Nothing alerts on a stop or an end: `status` shows `failed` or every row `pushed`.
- `publish`: any human push of the track during a publisher row drops its file, a small note included. The event line and the transcript alone say so, and the run stops until someone pushes a new file.
- `publish`: of two publishers on one track tip, the first push wins and the second file drops. The second row still lands, but a failed merge leaves it off the new file: no retry.
- `publish`: a change to `scswarm.yaml` on `to` during the row, after the base, can skip the track after the push, until a push to the track or `to` makes it valid.
- `publish`: each publish moves the track tip, so each failed row kept in the file retries once.
- `publish`: `reset` of a publisher runs the carried row as the current file writes it, and any file it publishes replaces the track.
- `publish`: a file that fails its check spends the whole row, and the agent gets no second try.
- `publish`: wrong `after` links are valid. New rows with no `after` on the publisher start before its task files stand on `to`.
- `publish`: a new row with an id whose land commit is on `to` reads `pushed` and never runs. The run looks stalled. The project command must pick new ids.
- `publish`: `status` prints the current track file alone. Old row ids come from the track log.
- `publish`: the agent can edit code in a publisher row, and any row can edit the project command. No tool check stops either.
- `publish`: other files on the track branch drop. The root holds `SWARM.yaml`.
- `publish`: a remote that protects track branches declines the push and fails the row.
- `publish`: the agent can change `priority`. It orders tracks inside one project alone.
- `publish`: the host reads the file with no size cap, so a big file costs host memory.
- `publish`: land refs and row branches of past rounds stay. Each `serve` cycle reads every kept ref. Cost at hundreds of rows is unmeasured.
- GitHub accepts `refs/swarm/*` from a write deploy key: create, fetch in a fresh clone, delete, all checked 2026-10-22, private repo on a personal account, ssh. The refs stay out of the web UI branch list. Unverified: organization repos, GitHub Enterprise, branch rulesets that target all refs, and the delete of a ref the remote lacks, which git 2.39 over a local path accepts with exit 0.
