---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Before editing, check the worktree, branch commits, upstream and open PR against the requested work. Reuse a feature branch only when the user, PR or commit references establish ownership and there is no conflicting work. A matching name alone is insufficient. On the clean default branch or detached HEAD, create `issue-<n>` from the verified task base. For an unrelated branch or unrelated edits, use a separate clean worktree from the fetched default branch or agreed base. Never carry edits across, reset, overwrite or repurpose an existing branch. If the target name is taken by unverified work or isolation is unsafe, stop and explain. Resolve a missing ticket or base before starting PR delivery.

Recover the confirmed test seams from the spec's Testing Decisions, ticket or user handoff. Record the public interface, covered behaviour, exclusions and confirmation source in the task handoff. Reuse unchanged decisions. Ask only about missing or changed seams, together, before writing those tests.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, spawn one read-only subagent with the ticket context that calls the Skill tool with "open-code-review-delegate" to review the work. If the `ocr` CLI is missing, stop and report that review is blocked. Validate its findings, fix the valid ones, and rerun the affected tests.

Recheck branch ownership and the diff. Commit only this task's work on its verified branch. Then call the Skill tool with "to-pr", passing the ticket reference, to deliver it as a pull request.
