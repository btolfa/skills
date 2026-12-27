---
"mattpocock-skills": minor
---

Skills now run on bb. The new `bb-threads` skill holds the mechanics, and the skills that delegated to subagents spawn child threads in bb environments instead. `handoff` opens a new thread, replacing the in-progress `claude-handoff`. Reports, prototypes and lessons open in bb, wizards run in a bb terminal, `retro` reads bb threads, and `setup-matt-pocock-skills` can write the worktree setup files.
