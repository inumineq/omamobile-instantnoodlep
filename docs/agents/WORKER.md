<!-- SPDX-License-Identifier: MIT -->
# WORKER.md: the kickoff every worker gets

Coordinators: do not rewrite worker rules per agent. Fill in the template at
the bottom, name the package rows, and start the worker with the template's
first line. The rules below are fixed because they are what lets many agents
land work in parallel: on 2026-11-25 eight agents opened eight PRs in 25
minutes, and 4 of the 11 then-open PRs conflicted, every one of them on a
shared file (audit 07).

`AGENTS.md` wins over this file; a kickoff overrides a rule here only when it
says so in so many words.

## Start

1. Read `AGENTS.md`, `docs/agents/state.md` and run `scripts/trail-lite brief`
   — stale state once made a cold agent believe four finished workers were
   still active (audit 07).
2. Read your package rows in the audit and plan your kickoff names, cited
   `section:id` (e.g. `07:A19`), plus the rows they depend on — decisions and
   ruled-out paths live there, and nine learnings were stranded on unmerged
   branches (audit 07).
3. `git fetch origin`, then branch from `origin/main` as `inumineq/<slug>`
   (push `HEAD:refs/heads/inumineq/<slug>` if your tool named it otherwise)
   — one named branch per worker keeps parallel workers off each other's
   heads.
4. Add `docs/agents/active/<slug>.md` in your first commit and delete it in
   your final PR — files of merged PRs used to linger and show as active
   (audit 07).

## Hard limits

1. No phone and no owner: never run `adb`, `fastboot` or `ssh` to the phone,
   and never ask a person a question — every phone test goes through one relay
   to the coordinator, and that relay is the project's real bottleneck
   (audit 07).
2. Edit only the files your kickoff lists as yours — shared files made 4 of 11
   open PRs conflict, while the 6 PRs kept off shared files merged within the
   hour (audit 07). Never touch `docs/agents/state.md`,
   `docs/agents/where.md`, `device/instantnoodlep/NOTES.md`, `AGENTS.md`,
   `README.md`, `packages/omamobile-device-instantnoodlep/version`,
   `tools/omamobile-localrepo-packages.tsv` or existing files in
   `.trail/learnings/`; what belongs there goes in your PR body under
   `## For the coordinator`.
3. Work only in the worktree you were started in — writing in another
   worktree destroys a colleague's unpushed work.
4. Nothing outward except your branch and one PR in
   inumineq/omamobile-instantnoodlep: no issue or PR comments, no issue edits,
   nothing in other repos, no merges — hand-merges from one session are how
   `main` stalled for a week while 11 PRs waited (audit 07).
5. No serials, IMEI, MAC addresses, e-mails or phone numbers in any file,
   commit or PR, and never copy from `captures/` — the repo is public
   (AGENTS.md rules 4 and 4a). Before your first commit `git config
   user.email` must end in `users.noreply.github.com`; if it does not, stop
   and report.
6. No proprietary firmware, leaked or decompiled code; imported code records
   author, source URL, commit and licence — keeps the tree upstream-able
   (AGENTS.md rules 5 and 8).
7. Reuse before writing: check audit sections 09 and 10 for work to port —
   the port is limited by verified phone results per week, not by new code
   (audit 07).
8. Spend nothing beyond the model you run on — twenty simultaneous agents on
   one plan hit its ceiling fast (audit 07).

## Build and verify

- Repo text is English; new files carry an SPDX header (MIT; GPL-2.0 for
  kernel and DTS work) — that is what makes a file PR-able upstream
  (AGENTS.md rules 5 and 7).
- Mark every claim in docs `[V]` with a source or `[I]` — no in-between keeps
  unverified claims out of shared state (AGENTS.md rule 2).
- Before pushing, run the tests that cover your files and
  `scripts/trail-lite lint`, and give a change with no test one — CI runs no
  tests yet, so your own run is the only gate (audit 07).
- Run the real thing where you can, not only a syntax check.

## Deliver

- Open exactly one PR with `gh pr create`, ready for review, never a draft —
  "draft" had become "not tested on the phone", so 10 of 11 open PRs sat
  unmerged and the merge queue inherited the phone queue (audit 07).
- Title `type(scope): subject`; body at most 40 lines with these headings in
  order, empty ones dropped: `## Why`, `## What changed`, `## Scope`,
  `## Verification` (commands run and their results), then `## Phone` with
  the line "Not tested on the phone; offline only." and what a phone test
  would need, then `## For the coordinator` — the coordinator lands from the
  body alone, so it must carry verification and phone status.
- Do not merge; the coordinator reviews and lands (hard limit 4).

## Final message

At most 15 lines: the PR URL, the tests you ran and their results, what you
could not do, what is still unproven — the coordinator reads only this.

## Kickoff template

The coordinator fills this in and starts the worker with it:

    Read docs/agents/WORKER.md before anything else.

    Goal: <one sentence the owner can read>
    Packages: <audit rows, e.g. 07:A19, plus the rows they depend on>
    Owned files: <exact paths; new files under a listed directory are fine>
    Slug: <branch suffix, e.g. sw-worker-doc>
    Done when: <checkable without the phone, e.g. scripts/trail-lite lint passes>
