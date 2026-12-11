<!-- SPDX-License-Identifier: MIT -->
# Land a PR locally

1. Add one [device package fragment](../../packages/omamobile-device-instantnoodlep/changes.d/README.md) for a device payload or recipe change. Leave the version file for landing.
2. For code changes, get an independent review from a different model family.
   Record the reviewed revision, reviewer and model family, findings and their
   resolution, host verification, and phone status in the swarm review folder.
   The coordinator checks that the review covers the latest code changes, then
   copies it from that folder into `docs/agents/reviews/<PR number>.md` and
   commits and pushes it on the PR branch.
3. Confirm the PR is open and targets `main` on `origin`. Start in a
   clean local `main` that includes `origin/main`, with Git's
   `user.name` and GitHub noreply `user.email` set. Obtain the PR title and
   the full SHA of the pushed PR branch, including its review commit. Run
   `scripts/land --dry-run --title "$title" --expected-head "$sha" "$pr"`, then
   repeat without `--dry-run`. [V] If GitHub still serves an older PR head,
   the command reports both SHAs and asks you to retry. The `--title` value
   must be a nonempty single line not starting with `-`, and `--expected-head`
   must be a 40- or 64-hex SHA not starting with `-`. If you omit
   `--title`, it reads the title with `gh pr view`. See [scripts/land](../../scripts/land).
4. Inspect the local squash commit and publish `main`. [V] The squash has a
   different SHA and does not include the PR branch's commits. Close the PR
   by hand on GitHub and include the published landing commit SHA in the
   closing message. Arrange review-branch and worktree cleanup separately.

[V] [scripts/land](../../scripts/land) fetches the PR head from
`refs/pull/<PR number>/head` and checks the PR diff from its merge base.
Changes outside Markdown files and the top-level `LICENSE` require a new,
nonempty regular review file. The script checks the file's presence and the
coordinator checks its contents. A Git-directory lock with `flock` covers
linked worktrees in one clone. A concurrent invocation exits immediately.

[V] The candidate is built and checked in a temporary worktree.
`scripts/check-all` is read from the landing root's checked-out `main` and
runs against the candidate tree. If a PR edits, deletes, or introduces the
checker, verify that change separately as part of review. The land command
uses the existing checker if present. Run landing only for PRs whose code
is trusted to run on the landing host. A conflict or failed
check leaves local `main` at its original commit. A dry run performs the
same checks without advancing `main`. The real run advances local `main`
by one squash commit and leaves publication to the operator.
See [scripts/land](../../scripts/land).

[V] `tests/land` creates a throwaway repo with its own local origin and
tests all six orders for three sibling PRs, PR titles, stale heads, a
missing `flock`, inherited Git context, checker edits and deletion, and a
second invocation while the first is running its checks.
