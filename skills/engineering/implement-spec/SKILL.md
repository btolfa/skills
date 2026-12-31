---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Call the Skill tool with "bb-threads": it holds the commands for everything below. Delegate all hands-on work, including debugging, to child threads, so that your context lasts the whole spec. The one exception is a clean merge (step 5), which takes you a few git commands.

Communication to and from child threads should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers. Tickets that live as local files are passed by absolute path in the main checkout.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration thread**, in this thread's environment, to conduct any exploration required by the tickets - relevant codebase files or external documentation. It saves its markdown notes in this thread's storage directory, and every later prompt points at them. This lets **implementer threads** focus on implementation rather than exploration.

3. Create the **integration environment**: a worktree you hold, named after the spec, whose branch is the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Spawn an **implementer thread** for every ticket on the frontier, all at once, each in a new worktree with the integration branch as its base branch and the ticket's name as its title. Each implementer thread:
   - calls the Skill tool with `tdd` to build the ticket;
   - commits, merges the integration branch tip into its own branch, and gets the project's checks passing on the result before reporting done. If the merge brings nothing in, checks the commit hook ran on that same tree count, so only the others are run;
   - reports its branch name

5. Once an **implementer thread** completes, merge its branch yourself in the integration environment's worktree with `git merge --no-ff <ticket branch>`, then compare the result with `git diff --quiet <ticket branch> HEAD`:
   - **Same tree**: the implementer's checks still hold, so the merge is done without a second run.
   - **Conflict** (run `git merge --abort`) or **different tree** (the integration branch moved after the implementer merged it): spawn a **merger thread** in the integration environment. It redoes the conflicted merge, if there was one, and gets the checks passing on the result.

   Finish one merge, including its merger thread, before you start the next, since they share that worktree. Then archive the ticket's threads, which cleans up its worktree and branch.

6. If the finished merge changes the **frontier** of available tickets, spawn more **implementer threads** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, spawn a **review thread** in the integration environment that calls the Skill tool with `code-review` against the integration branch's base, and give it the spec. Fix all issues it raises in a single fresh **implementer thread** in the same environment.

8. If a draft PR exists, rewrite its body (keeping the closing references), comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work.

9. Archive every remaining child thread. Report the integration branch and its environment, which stays for the user to try the result in, with the command that deletes it.
