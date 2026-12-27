---
name: handoff
description: Hand the current conversation to a fresh bb thread, seeded with a summary and a link back.
argument-hint: "What will the next thread be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save it as `$BB_THREAD_STORAGE/handoff-<slug>.md`, not in the current workspace.

Start the document with the date and time you wrote it and this thread's `@thread:<id>` link, which the next agent can read when the summary isn't enough (the `bb-threads` skill says how). Tell it that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next thread will focus on and tailor the doc accordingly.

Then deliver it. Call the Skill tool with "bb-threads" for the commands.

- **By default**, spawn a thread of the user's own with the document as its prompt file and a descriptive title. It takes this thread's environment, or a new worktree when both threads will edit code. For another repo or harness, switch the project or provider.
- **Back to an existing thread** (this one was handed off from it, and the user wants the result returned): send the document there as a message.
- **To a person**: stop at the file and link it.

Finish with a link to the receiving thread, or to the file.
