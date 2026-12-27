# Write-back: local markdown tracker

For repos whose `docs/agents/issue-tracker.md` configures **local markdown**. One file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`.

Prepare edits on a private copy. The caller commits each pass on top of the work it verifies.

## The acceptance-criteria region

The local ticket template gives the criteria no heading, so shape delimits the region:

- **It starts** at the first checkbox below the `**Status:**` line.
- **It ends** at the first line that is neither a checkbox nor blank: prose, a heading, anything.
- **Nested checkboxes** neither end the region nor get ticked. Step past them.

```markdown
**Status:** ready-for-agent

- [ ] Criterion 1      ← region starts
  - [ ] Sub-item       ← skipped, region continues
- [ ] Criterion 2      ← region ends here

Scratch notes:         ← terminator
- [ ] Hand-written todo  ← outside; never touched
```

This cuts the region short rather than long on purpose. A stray line between criteria costs a tick you then report as unverified; the other way round silently ticks somebody's todo list. A lost tick is visible, so when in doubt, don't tick.

## The comment

Append it under a `## Comments` heading at the bottom of the file, per the local conventions in `docs/agents/issue-tracker.md`. **The ticket template does not create that heading**: on a ticket's first write-back it will not be there, so add it at the end of the file, then append under it.

Drop the sha from the comment's first line and keep the branch: the file lands *in* that commit, so `git log --follow` recovers it.

The `**Status:**` line stays as it is: this skill never closes or reopens a ticket.

## Before each local write-back

Treat ticks, unticks and the comment (including a new heading) as **one pass on one ticket**. After the fresh read, set `ticket` to the exact repo-relative path of a regular file without symlinks or hard links and `pass=$(mktemp -d)` to a fresh private directory outside the repo. Use these same paths for the caller. Run each block from the repo root in Bash with `set -eu` and `export GIT_LITERAL_PATHSPECS=1`. Stop on any error.

```bash
test "$(find "$ticket" -prune -type f -links 1 -print)" = "$ticket"
(stat -c '%d:%i:%f' -- "$ticket" 2>/dev/null || stat -f '%d:%i:%p' "$ticket") > "$pass/identity"
git rev-parse --verify HEAD > "$pass/head"
git ls-files -v --stage -z -- "$ticket" > "$pass/index"
cp "$ticket" "$pass/before"
cp "$pass/before" "$pass/after"
git --no-optional-locks status --porcelain=v1 -uall -- "$ticket" > "$pass/status"
git hash-object --no-filters "$pass"/{head,index,status,before} "$pass/identity" > "$pass/original"
```

Edit **only** `$pass/after` against that snapshot. On a mismatch or no change, leave the ticket and index alone. Before writing, verify the diff contains only this pass. If the live file has changed, stop without writing.

```bash
test "$(find "$ticket" -prune -type f -links 1 -print)" = "$ticket"
(stat -c '%d:%i:%f' -- "$ticket" 2>/dev/null || stat -f '%d:%i:%p' "$ticket") > "$pass/live"
cmp "$pass/identity" "$pass/live"
git hash-object --no-filters "$pass"/{head,index,status,before} "$pass/identity" > "$pass/check"
cmp "$pass/original" "$pass/check"
test "$(git rev-parse --verify HEAD)" = "$(cat "$pass/head")"
git ls-files -v --stage -z -- "$ticket" > "$pass/current"
cmp "$pass/index" "$pass/current"
cmp "$pass/before" "$ticket"
git hash-object --no-filters "$pass/after" > "$pass/after-id"
cp "$pass/after" "$ticket"
cmp "$pass/after" "$ticket"
```

## Caller handoff

This skill never stages or commits. Give the caller the snapshot directory and ticket path. For a commit, start only with a clean tracked ticket or a new, untracked ticket intended for this commit. If the ticket already has unrelated edits, conflicts or special index flags, stop before staging. Other paths never belong in this commit.

**Caller only**, before attempting the follow-up commit, record exactly what this pass staged. Never reconstruct this record after a failure.

```bash
test "$(find "$ticket" -prune -type f -links 1 -print)" = "$ticket"
(stat -c '%d:%i:%f' -- "$ticket" 2>/dev/null || stat -f '%d:%i:%p' "$ticket") > "$pass/live"
cmp "$pass/identity" "$pass/live"
git hash-object --no-filters "$pass"/{head,index,status,before} "$pass/identity" > "$pass/check"
cmp "$pass/original" "$pass/check"
test "$(git rev-parse --verify HEAD)" = "$(cat "$pass/head")"
git ls-files -v --stage -z -- "$ticket" > "$pass/current"
cmp "$pass/index" "$pass/current"
if test -s "$pass/index"; then
    test "$(head -c 1 "$pass/index")" = H
fi
test -f "$pass/status"
if test -s "$pass/status"; then
    test ! -s "$pass/index"
    grep -q '^?? ' "$pass/status"
fi
git diff --cached --quiet HEAD -- "$ticket"
after=$(git hash-object --no-filters "$pass/after")
test "$after" = "$(cat "$pass/after-id")"
cmp "$pass/after" "$ticket"
touch "$pass/staging"
git add -- "$ticket"
expected=$(git hash-object --path="$ticket" "$pass/after")
git ls-files -v --stage -z -- "$ticket" > "$pass/candidate"
test "$(git rev-parse --verify ":$ticket")" = "$expected"
git ls-files -v --stage -z -- "$ticket" > "$pass/current"
cmp "$pass/candidate" "$pass/current"
test "$(head -c 1 "$pass/candidate")" = H
mv "$pass/candidate" "$pass/staged"
git hash-object --no-filters "$pass/staged" > "$pass/staged-id"
cmp "$pass/after" "$ticket"
```

Commit only that path (`--only -- "$ticket"`) as a follow-up `chore:` commit, never amend. Retire this snapshot once committed. A later confirmation gets a new snapshot. If that pass fails, report which criteria are behind, leaving the earlier commit intact.

## Rolling back

On failure **before commit**, undo only this pass. If nothing was written, do nothing. Check file identity, mode, index flags and all snapshot hashes before changing either layer, even if the index already matches its original state. If the commit outcome is unknown, a snapshot is damaged, or ownership is unclear, stop without restoring. Never roll back a whole tree or copy the index over the worktree.

```bash
test "$(find "$ticket" -prune -type f -links 1 -print)" = "$ticket"
base=$(git rev-parse --verify HEAD)
test "$base" = "$(cat "$pass/head")"
(stat -c '%d:%i:%f' -- "$ticket" 2>/dev/null || stat -f '%d:%i:%p' "$ticket") > "$pass/live"
cmp "$pass/identity" "$pass/live"
git hash-object --no-filters "$pass"/{head,index,status,before} "$pass/identity" > "$pass/check"
cmp "$pass/original" "$pass/check"
after=$(git hash-object --no-filters "$pass/after")
test "$after" = "$(cat "$pass/after-id")"
cmp "$pass/after" "$ticket"
git ls-files -v --stage -z -- "$ticket" > "$pass/current"
if test -e "$pass/staging" || test -e "$pass/staged" || test -e "$pass/staged-id"; then
    test -f "$pass/staging"
    test -s "$pass/staged"
    staged=$(git hash-object --no-filters "$pass/staged")
    test "$staged" = "$(cat "$pass/staged-id")"
fi
if ! cmp -s "$pass/index" "$pass/current"; then
    test -s "$pass/staged"
    cmp "$pass/staged" "$pass/current"
    git restore --source="$base" --staged -- "$ticket"
fi
git ls-files -v --stage -z -- "$ticket" > "$pass/current"
cmp "$pass/index" "$pass/current"
cmp "$pass/after" "$ticket"
cp "$pass/before" "$ticket"
cmp "$pass/before" "$ticket"
```

Only the caller can have recorded a staged version, after checking the original index against the base. A new ticket becomes untracked again and keeps its original contents. On any failed check or partial write, stop, keep the snapshots and report their location and what remains in the index and worktree. Never force a restore or delete the ticket. Remove only this pass's temporary files after verified success or rollback.
