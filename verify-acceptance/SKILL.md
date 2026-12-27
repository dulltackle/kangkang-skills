---
name: verify-acceptance
description: "Verify a ticket's acceptance criteria against the current commit and tick the earned ones on the ticket. Use when delivering ticket work, when the user asks whether a ticket's criteria pass, or wants acceptance written back to an issue."
---

# Verify Acceptance

Check each acceptance criterion of a ticket against the current commit, then record the earned ones on the ticket itself.

An `[x]` is a claim that somebody checked, and a wrong one is a lie that sits on the ticket forever. So every tick this skill writes is **earned**: you ran something and watched it pass, you read evidence you can point to, or the user gave their word on a judgement that is theirs to make. **When in doubt, don't tick, and say why.**

This skill never commits, pushes, opens a PR, or closes or reopens a ticket. It runs against work that is already committed; on a local tracker the caller commits the ticket edits.

## Which tracker

Read `docs/agents/issue-tracker.md`, then only the write-back file it points to. If the file is missing, tell the user to run `/setup-matt-pocock-skills`.

- **GitHub or another external tracker** → [write-back-remote.md](write-back-remote.md)
- **Local markdown** → [write-back-local.md](write-back-local.md)

Each file defines the **acceptance-criteria region** for its tracker and how to write to it.

## Process

### 1. Read the criteria

Re-read the ticket and its comment history from the tracker, even when a region exists. Record the verified HEAD. Take the boxes inside the region. For a local write, use the per-pass snapshot and caller handoff in the local guide. Every box outside it (task lists, sub-issue lists, hand-written todos) is out of scope.

**A ticket with no region** (hand-filed issues often have none): tick nothing, then scan the whole ticket, body and comments, for checkboxes. Those boxes are **candidates**: criteria somebody may have meant, written under a heading or in a place the region rule does not cover. Report each group with where it sits and how many boxes it holds, so the gap shows before anyone relies on the ticket:

```
#42 has no acceptance criteria region, nothing written back
Candidates outside the region: 6 boxes under "### Done when" in comment https://github.com/o/r/issues/42#issuecomment-123
```

Candidates are reported, never verified, ticked, or moved: whether they are the criteria is the user's call, and the fix is putting them into a region. With no box anywhere, say `#42 has no acceptance criteria region and no candidate boxes, nothing written back`.

The criteria are the ticket's, never yours: writing your own is setting your own exam, sitting it, and marking it.

### 2. Verify and classify

Assess every item on this revision, including `[x]`. Never infer a pass from a tick. Return one outcome per criterion.

- **Passed (ran):** execute the check on this revision and observe success. For external CI match the exact head SHA.
- **Passed (read):** for a non-executable fact without a prior judgement requirement, cite a file and section for every part. Re-read on every run. Insufficient evidence on a new item is blocked. Loss of previously verified evidence is a regression.
- **Confirmed or pending (judge):** approval, subjective quality and previously declined reading criteria require the user's word. Reuse confirmation only for the same criterion and unchanged judged content. If changed or uncertain, leave pending and ask in step 4. When torn between read and judge, choose judge.
- **Failed:** a check ran and failed, or previously verified reading evidence disappeared. A failure of a previously checked item is a regression.
- **Blocked:** evidence is incomplete, or an executable check could not run or has no current result. Probe its entry point first and name the missing prerequisite. Neither reading nor human approval substitutes for execution.
- **Merge-gated:** only checks explicitly identified by the caller as required on this PR's base. Leave these unticked for the gate. Never use a gate to hide an observed failure.

Match each judgement to the latest recorded user decision for the exact criterion in chronological order. Read the stable prefixes below in any language context. Accept unambiguous older translated records of the user's decision. When history conflicts or cannot be mapped reliably, ask only about that item. A checked box or third-party assertion alone cannot establish approval. When recording a decision, include the judged revision and evidence in the surrounding prose so later runs can compare the content.

Give one line of evidence or a reason per result. Distinguish a failed run from missing evidence. Continue checking independent criteria. Report every lost tick with the old and new evidence. Preserve a closed ticket's state.

### 3. Write back the results

1. Re-read the body and comments. Align against the fresh copy. If the scope or judged content changed, reassess before writing.
2. Match by exact text in the acceptance region. A missing or ambiguous match stops the run. Write nothing back and report the mismatch.
3. Flip only boxes inside the region. Tick passes and retain valid confirmations. Clear stale ticks for failures, blocks, unverified facts, pending decisions and merge gates. Record each reason, reserving regression language for actual regressions.
4. Append an evidence comment when a box changes or a judgement newly awaits confirmation. An unchanged re-run writes nothing unless the user gives a new decision in step 5. Never repeat an identical pending notice.

Tell the caller about failures, missing evidence or pending decisions before waiting for input. Report a write-back mismatch immediately. For local tickets, hand each changed pass to the caller immediately. If committing, the caller completes that pass before the next write. On write failure, stop and report the interruption and any partial writes to the caller, even when rollback succeeded.

### 4. Ask about the judgements

If none are pending, skip to step 6. Otherwise ask one question listing only the pending items and what you read. Neither blocked executable checks nor evidence you can read need user approval.

### 5. Write back the confirmations

After an answer, recheck the content and apply step 3 to those decisions only. Tick confirmed items, leave declined items open and record both decisions. Do not apply approval to changed content or repeat an unchanged decision comment. A later run asks again about declined items.

### 6. Report

Return the verified revision, per-item outcomes and evidence, changed ticks, unresolved reasons and write-back status. Report a missing or ambiguous region explicitly. A caller must never use old ticks as a substitute for this result.

## Templates

Write the comment, the question, and the report in the language the user's instructions or the repo's history use. Keep the exact English decision prefixes `Confirmed by the user:` and `Declined by the user:` followed by a space and the unmodified criterion text, one decision per line. Localize all other prose.

First comment. Omit any line that does not apply:

<comment-template>
abc1234 (feat/items)

Verified by running: POST /items returns 201 and persists; list page shows a skeleton
Verified by reading: README documents the install steps (README.md#install)
Unticked on regression: concurrent writes lose no orders (passed last run, items.test.ts fails on this run)
Blocked: integration test (database unavailable on this revision)
Awaiting confirmation: error messages read clearly; the design is approved by the team
</comment-template>

The question:

<question-template>
These 2 criteria need your judgement and are not ticked yet:
  · Error messages read clearly          (read the messages in src/errors.ts)
  · The design is approved by the team   (read docs/design/items.md)

Do you accept them?
</question-template>

Confirmation comment:

<confirmation-template>
Confirmed by the user: error messages read clearly
Declined by the user: the design is approved by the team
</confirmation-template>

Omit either line when it does not apply.

A local-markdown tracker varies the first comment slightly: see its file.
