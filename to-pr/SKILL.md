---
name: to-pr
description: "Deliver the current branch as a PR for all its tickets. Use when opening or updating a PR for ticket work, or at the end of /implement and /implement-spec. Safe to re-run."
---

# To PR

Use one PR per branch. Read Git, the PR and the tracker afresh on every run. Verify the full scope before promotion. Never close or reopen tickets here.

## Process

### 1. Identify the tickets

Read `docs/agents/issue-tracker.md`. If missing, tell the user to run `/setup-matt-pocock-skills`. Stop if there is no remote. Resolve `<default>` with `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`, then `git fetch origin` before comparing branches.

Read the current branch's open PR, with `gh pr view --json number,url,isDraft,body,baseRefName,headRefOid,closingIssuesReferences`. Detached HEAD has no PR. Distinguish confirmed absence from a failed lookup. Stop on an unreadable or ambiguous PR.

1. Keep the existing PR's closing references (including outside the managed section), linked issues and non-closing references in `## Tickets`. Ignore examples and incidental mentions.
2. Add supplied tickets, including those passed by the calling workflow. Deduplicate by repository and number, or full local path, preserving existing order. A subset is a retry, not a replacement. Remove only tickets the user explicitly excludes. If that requires changing a manual link or unrelated body text, report the conflict and stop.
3. Only when neither source supplies tickets, use `Refs: #<n>` trailers on `origin/<default>..HEAD`. Never re-add explicit exclusions. If the set is empty, stop and ask which ticket this delivers.

### 2. Check the tree

Stop and report, changing nothing, when:

- the tree has staged or unstaged changes: commit them first;
- `HEAD` has no commits ahead of `origin/<default>`: there is nothing to deliver.

### 3. Get onto a feature branch

- **A feature branch** → use it for its verified scope. Stop if the ticket arguments conflict with the branch's ownership.
- **Detached `HEAD`** → `git switch -c issue-<n>`, `<n>` being the first ticket.
- **The default branch** → `git switch -c issue-<n>` the same way, and report that local `<default>` is now ahead of the remote by those commits. Never reset it: moving the user's branch back is their call.

If `issue-<n>` already exists, locally or on the remote, at another commit → stop and report. Never overwrite a branch. For local paths use a unique branch name including the feature slug. After a switch, repeat the PR lookup and reconcile the ticket set before verification.

### 4. Verify the tickets

Use the actual PR base (default for a new PR). Read its **required checks**, the merge gate:

```bash
gh api repos/{owner}/{repo}/branches/<base>/protection/required_status_checks --jq '.contexts'
gh api repos/{owner}/{repo}/rules/branches/<base>   # rulesets: type "required_status_checks"
```

A criterion is **merge-gated** when its text asks for exactly this: this PR passing some or all of those required checks. GitHub enforces it before merge, so it need not be earned first. Unreadable protection or no required checks → nothing is merge-gated. Pass the exact matches to the verifier. Optional CI needs passing evidence for the actual commit to be pushed, never an older remote SHA. A failed required check observed on this head still blocks delivery.

Re-read every ticket from the tracker. A ticket is a **parent** when another ticket in the set belongs to it, the way `docs/agents/issue-tracker.md` records that (on GitHub: a sub-issue, or a child naming it in `Part of #<n>` or a `## Parent` section). A spec delivered with its tickets is the usual parent, and it usually has no region of its own.

Record the revision being checked. For each non-parent and each parent with its own region, call the Skill tool with "verify-acceptance" on this revision. Recheck even checked boxes. Collect the result for every criterion, including missing evidence, candidates and mismatches. On a local tracker, perform the caller handoff in `write-back-local.md` after each changed pass, before a second pass. Only commits limited to these ticket edits may advance HEAD during verification. Verify the tested code tree still matches. Recheck SHA-dependent evidence on the final head. Restart verification if the implementation or scope changes.

### 5. Decide draft or ready

Use this run's evidence. A leaf needs a non-empty, unambiguous region with every item passed, confirmed for unchanged content or merge-gated. A parent needs every included child ready and the same check on its own region if present. Missing a parent region alone is allowed. Missing results, blocked checks, unresolved judgements and ambiguous regions keep the PR draft, even with old ticks.

Apply this rule as soon as an outcome is known, including before waiting for a human decision. For any non-ready outcome, including a missing region or insufficient evidence, return an existing ready PR to draft (`gh pr ready <pr> --undo`), before pushing or stopping. If the downgrade fails, stop and warn that the PR may still be ready. Never promote on a partial run. If outcomes differ across tickets, a failure or interruption always stops the push.

- **Failure or regression:** report the failing item and stop before pushing. Leave the existing body unchanged.
- **Incomplete without failure:** continue as draft. Report the reason and how to recheck.
- **Verification or write-back interrupted (takes precedence over incomplete):** stop before pushing. Report partial writes. Multiple region headings detected before verification count as an incomplete draft result. A mismatch during write-back interrupts delivery.

### 6. Write the body

- **No PR yet** → call the Skill tool with "pr" for the body, then append the ticket section from the template below.
- **The branch has a PR** → keep its body and replace only the ticket section. Do not call "pr" again: the body already says what the change is.

Keep the literal `## Tickets` heading, `Closes` and `Refs:` markers in every language. Replace the managed section only, appending it when absent. Re-read the PR before push and again before editing. Preserve text outside the ticket section. If scope, base or head changed unexpectedly, reconcile and reverify before continuing. Never overwrite a concurrent edit. Use a private per-run body file (`$body_file`).

Keep the ticket section short: the PR is a pointer to the tickets, not a copy of them.

### 7. Push

`git push -u origin <branch>` the first time, `git push` after.

**A refused push** (non-fast-forward, protected branch, pre-push hook) stops the run. Report it and hand back the command to retry. `pull --rebase` rewrites the user's commits and `--force` is off the table: the remote is the user's gate, exactly as a pre-commit hook is.

### 8. Open or update the PR

```bash
gh pr view --json number,url,isDraft,body,baseRefName,headRefOid,closingIssuesReferences
gh pr create --base <default> --title "<title>" --body-file "$body_file" [--draft]
gh pr edit <pr> --body-file "$body_file"
gh pr ready <pr>             # draft → ready
```

Immediately after push and before creating or editing the PR, confirm the remote tip matches the validated HEAD. For an existing draft, update the body successfully and check the PR head again before promotion. On any error stop and report the actual state. Do not repeat a completed transition.

Title: the commit subject when there is one commit, otherwise the ticket's title. An existing PR keeps its title.

For another tracker or forge, take the equivalent commands from `docs/agents/issue-tracker.md`; where it gives none, stop and ask.

Do not wait for CI and do not merge. Merging is the user's decision.

### 9. Report

```
PR #57 (draft) https://github.com/o/r/pull/57 ← branch issue-42, pushed
#42 open: concurrent writes lose no orders (not verified)
#43 ready: acceptance 4/4 ticked
Guaranteed by the merge gate: PR passes check
```

A run that stopped says where and why instead of the PR line:

```
⚠ #46 "export keeps column order" fails on HEAD (export.test.ts), unticked
Stopped before pushing: PR #71 marked back to draft, body unchanged
```

One line per ticket, in the ticket section's wording. Add any line from step 3, such as `local main is 2 commits ahead of the remote, not reset`. When an open criterion waits on the PR's own non-required CI, add `re-run to-pr once CI has finished`.

## Template

Write the ticket section and the report in the language the user's instructions or the repo's history use. The template fixes the structure, not the language. `Closes` is GitHub's keyword, so it stays as it is.

<ticket-section>
## Tickets

Closes #42

- #42: acceptance 3/4 ticked. Open: concurrent writes lose no orders (not verified)
- Guaranteed by the merge gate: PR passes check, process-trace
</ticket-section>

- On GitHub targeting the default branch, use one `Closes #<n>` per eligible issue, retaining existing links first. Count distinct links, including manual links and closing references elsewhere in the body, against [GitHub's ten-issue limit](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue). Re-emit existing managed closing lines exactly once. Do not duplicate manual links or lines preserved outside the section. Use qualified names for other repos. If capacity is unknown, retain existing links and use non-closing references for additions.
- Use `Refs: #<n>` for overflow or non-default bases and `Refs: <full local path>` for local tickets. Keep these lines in the managed section on retries. Verify every item and list manual follow-up in both the PR and the report. Never convert local numbers to GitHub issues.
- Per ticket, one line: ticks earned, then what is still open and why.
  - every criterion verified: `acceptance 4/4 ticked`
  - only merge-gated boxes open: `acceptance 5/6 ticked, the remaining 1 guaranteed by the merge gate`
  - blocked: `Open: integration test (database unavailable on this revision)`
  - a criterion the user declined: `Open: error messages read clearly (declined by the user)`
  - no region: `no acceptance region`, plus any candidates verify-acceptance reported: `no acceptance region. Candidates outside it: 6 boxes under "### Done when" in comment <link>, not recognised`
  - a parent: `ready: children #11, #12 are ready` or `waiting on children: #21`, plus its own ticks if it has a region
- Drop the merge-gate line when nothing is merge-gated.
