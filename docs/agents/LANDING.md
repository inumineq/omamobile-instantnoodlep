<!-- SPDX-License-Identifier: MIT -->
# Land a PR locally

1. Add one [device package fragment](../../packages/omamobile-device-instantnoodlep/changes.d/README.md) for a device payload or recipe change. Leave the version file for landing.
2. For code changes, have a reviewer from a different model family add
   `docs/agents/reviews/<PR number>.md` to the PR. Record the reviewed
   revision, reviewer and model family, findings and their resolution, host
   verification, and phone status. The coordinator checks that the review
   covers the latest changes and is independent.
3. Confirm the PR is open and targets `main` on `origin`. Start in a
   clean local `main` that includes `origin/main`, with Git's
   `user.name` and GitHub noreply `user.email` set. Run
   `scripts/land --dry-run <PR number>`, then `scripts/land <PR number>`.
4. Inspect the local squash commit before publishing `main`. Arrange
   review-branch and worktree cleanup separately.

[V] [scripts/land](../../scripts/land) fetches the PR head from
`refs/pull/<PR number>/head` and checks the PR diff from its merge base.
Changes outside Markdown files and the top-level `LICENSE` require a new,
nonempty regular review file. The script checks the file's presence and the
coordinator checks its contents. A Git-directory lock with `flock` covers
linked worktrees in one clone. A concurrent invocation exits immediately.

[V] The candidate is built and checked in a temporary worktree.
`scripts/check-all` runs there when present, so run landing only for PRs
whose code is trusted to run on the landing host. A conflict or failed
check leaves local `main` at its original commit. A dry run performs the
same checks without advancing `main`. The real run advances local `main`
by one squash commit and leaves publication to the operator.
See [scripts/land](../../scripts/land).

[V] `tests/land` creates a throwaway repo with its own local origin and
tests all six orders for three sibling PRs, refusal paths, and an actual
second invocation while the first is running its checks.
