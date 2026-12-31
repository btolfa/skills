---
name: bb-threads
description: "Run work in bb: child threads, worktree environments, and showing the user pages, dev servers and interactive scripts. Use when another skill says to spawn a child thread or to show something in bb, or when delegating work the user should be able to watch."
---

A **child thread** is a subagent the user can open, read and answer. It starts with a fresh context window, so its prompt carries everything it needs, mostly as **context pointers**: paths, issues, commits. Keep quick fact lookups on your built-in subagents; a thread per lookup buries the sidebar.

## Spawn

```sh
bb status --json   # .project.id, .thread.environment.display.id, .thread.parentThreadId

bb thread spawn --project <project-id> --parent-self <environment flags> \
  --parent-notifications <auto, stuck or off> --title "<task>" --prompt-file <file> --json   # .id
```

Write the prompt file in `$BB_THREAD_STORAGE`. Provider, model and permissions follow the parent unless you pass `--provider`, `--model` or `--permission-mode`.

**Always pass environment flags.** Without them the child gets a fresh worktree of the default branch, which holds neither your branch nor your uncommitted changes.

- **It reads this checkout, or leaves a file in it** (review, exploration, research notes): `--environment <this thread's environment id>`.
- **It writes code beside other work**: `--new-environment worktree --base-branch refs/heads/<branch>`. `refs/heads/` takes the local branch as it is. Only commits travel, so commit what the child needs first.
- **It joins an existing worktree**: `--environment <that environment's id>`.
- **It runs on another machine**: `--new-environment worktree --machine <name>`. The project needs a source there. Nothing on this machine's disk is visible to it, `$BB_THREAD_STORAGE` included, so push the branch, pass `--base-branch origin/<branch>`, and put the rest in the prompt.

A worktree needs a Git repository with commits. In any other project, the child shares this thread's environment.

A `/skill` in the prompt loads only in a Claude child. For another provider, give the path of that `SKILL.md` and tell the child to follow it.

To share files outside the repo, use this thread's storage directory and write its expanded absolute path into the prompt: inside the child, `$BB_THREAD_STORAGE` is the child's own.

### A worktree you hold

An environment created on its own outlives the threads that join it, which suits a branch that several threads merge into:

```sh
bb environment create --project <project-id> --name <slug> --json
bb environment show <id> --json   # repeat until .status is "ready", then read .branchName and .path
```

An `error` status is final: read `.statusMessage` and fix the cause. The branch starts from the default branch; for another base add `--provider git-worktree --inputs '{"branch":{"kind":"named","name":"<base>"}}'`. `bb environment delete <id>` removes the worktree and keeps a branch with unmerged, unpushed commits.

## Collect

Check `.thread.parentThreadId` before you spawn.

- **Null (the user drives this thread)**: spawn with `--parent-notifications auto`, do whatever doesn't depend on the children, then end your turn. A `[bb system]` message wakes you as each one finishes.
- **Set (this thread is itself a child)**: ending your turn tells the parent you are done, so stay in the turn. Spawn with `--parent-notifications stuck`, then run `bb thread wait <id> --timeout 9m` in the foreground for all of them at once, acting on each as it returns. Exit 2 is a timeout: wait again, after checking `bb thread interactions list <id>` for a question it is holding. Exit 4 is a failed child.

Read each report whole with `bb thread output <id>`; the wake-up message cuts long ones.

- **A child asks a question**: answer it with `bb thread interactions answer` when your context settles it. Otherwise give the user its `@thread:<id>` link.
- **A child failed**: read `bb thread log <id>`, fix the cause, then `bb thread retry <id>`. If the cause isn't yours to fix, tell the user.
- **The user stopped a child**: leave it stopped until they ask you to continue it.
- **A finished child needs more**: `bb thread tell <id> --message-file <file>`.

## Threads the user works in

**A thread of the user's own** (a handoff, a ticket they will drive) has no parent: leave out `--parent-self` and `--parent-notifications`. It then inherits nothing, so pass `--provider`, `--model`, `--reasoning-level` and `--permission-mode` from `.executionOptions` and `.thread.providerId` in `bb thread show $BB_THREAD_ID --json`. In another project, use that `--project` id with `--new-environment worktree`. Give the user its `@thread:<id>` link.

**A child the user talks to.** When the user has to talk to the child (an interview, a prototype to judge), spawn it with `--parent-notifications off` (`stuck` would wake you on every question it asks them) and end its prompt with: send the outcome to this thread, by id, with `bb thread tell <id> --message-file <file>`. Give the user the `@thread:<id>` link and end your turn. bb won't report a failure of this child to you either; the user sees it in the thread. When the user takes over a running child, switch it with `bb thread update <id> --parent-notifications off` and tell it to send its outcome the same way.

## Close

Once a child's report is used and its commits are merged, run `bb thread archive <id>`; its own children go with it. A few minutes later bb removes its worktree, and the branch too if every commit is merged or pushed. Leave open any thread the user is still working in.

## Read a past thread

`bb thread log <id> --format verbose --all` prints the whole conversation. `bb thread list --parent-thread <id> --include-archived` lists its children; repeat on each for theirs.

## Show

The user may be on another device, so `open` and localhost URLs don't reach them.

- **HTML page**: call the Skill tool with "inline-vis", then place its directive in your reply. The page is a file in the workspace or in `$BB_THREAD_STORAGE`. For a page with links to sibling pages, run `bb thread open <path>` instead, which opens it in the side panel.
- **Dev server**: `bb terminal create --thread $BB_THREAD_ID --title "<name>" --command "<command>" --json` prints its `.id`. Wait with `bb terminal wait <terminal-id> --from-start --contains "<ready text>" --timeout 2m`, then `bb connect expose <port>` and give the user the URL it prints as a link. When finished, `bb connect unexpose <port>` and close the terminal.
- **Interactive script**: start it with the same `bb terminal create`, and tell the user which terminal waits for them. `bb terminal wait <terminal-id> --timeout 9m` returns when it exits (exit 124 means the user is still working in it: wait again), and `bb terminal output <terminal-id> --plain` prints what it captured.
