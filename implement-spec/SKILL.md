---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph. Collect confirmed test seams from Testing Decisions, tickets or the user handoff. Pass each worker the relevant public interface, covered behaviour, exclusions and confirmation source. Resolve missing or changed seams once with the user before affected tests. Workers reuse those decisions.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open or reuse a draft PR after the first merge in step 5. List the spec and all tickets using the ticket section rules in `to-pr`, including its GitHub link limit. Keep it draft until final validation.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - starts from the integration tip in a fresh worktree, preserving any pre-existing work;
   - calls the Skill tool with `tdd` to build the ticket;
   - commits only its ticket changes and merges the integration branch tip into its own branch before reporting done

5. Once an **implementer subagent** completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, spawn one read-only subagent that calls the Skill tool with `open-code-review-delegate` on the integration branch. If the `ocr` CLI is missing, stop and report that review is blocked. Fix all valid issues raised by the code review in a single fresh **implementer subagent**. Merge the resulting fixes back into the integration branch.

8. Have a fresh subagent run the project's build and full test suite on the final clean integration commit, after all merges and fixes. Record the SHA, commands and results. Report genuinely inapplicable targets. A required check that fails or cannot run blocks delivery and ticket resolution. Keep the PR draft, report the blocker and preserve unfinished work. Revalidate after any code change.

9. On the validated revision, if PR delivery is required or a PR already exists, call the Skill tool with "to-pr", passing the spec and complete ticket set for verification and readiness. Only for non-PR delivery, resolve each ticket the way the tracker closes work and report the integration branch.

10. Clean up only this run's clean, fully merged implementer worktrees.
