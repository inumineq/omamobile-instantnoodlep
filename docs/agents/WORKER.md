<!-- SPDX-License-Identifier: MIT -->
# WORKER.md: the kickoff every worker gets

Coordinators: do not rewrite worker rules per agent; fill in the template at
the bottom and start the worker with its first line. The rules are fixed
because they let many agents land work in parallel [V: on 2026-11-25 eight
agents opened eight PRs in 25 minutes, 4 of the 11 then-open PRs conflicted,
all on shared files — audit-2026-12-05/07-proces-sporing-kapacitet.md:8,57].

`AGENTS.md` wins over this file; a kickoff overrides a rule here only when it
says so in so many words.

## Start

A worker that knows nothing starts from this file and its kickoff alone:

1. `git fetch origin`, then `scripts/trail-lite brief` — it prints
   `docs/agents/state.md`, `docs/agents/active/` and the learnings in
   `.trail/learnings/` (AGENTS.md, "Project memory").
2. Read the learnings whose `touches` cover the files you will change
   (AGENTS.md:50-54).
3. Read your package rows in the audit and plan (cited `section:id`,
   e.g. `07:A19`, plus dependent rows); decisions and ruled-out paths live
   there [V: nine learnings stranded on unmerged branches, audit 07:34,59].
4. Branch from `origin/main` as `inumineq/<slug>` (push
   `HEAD:refs/heads/inumineq/<slug>` if your tool named it otherwise).
5. Add `docs/agents/active/<slug>.md` in your first commit and never
   delete it; removal is a coordinator landing step (audit 07:A3;
   docs/agents/LANDING.md).

## Hard limits

1. Never touch the phone: no `adb`, `fastboot` or `ssh` to it, no step
   needing its screen (AGENTS.md 1; swarm RULES 1). Phone tests go through
   the coordinator — the project's real bottleneck [V: audit 07:55].
2. Work only in your own worktree — never in the main checkout or another
   agent's worktree (swarm RULES.md rule 3).
3. Edit only the files your kickoff lists as yours — your own
   `docs/agents/active/<slug>.md` included (Start step 5). Never touch
   `docs/agents/state.md`, `docs/agents/where.md`,
   `device/instantnoodlep/NOTES.md`, `AGENTS.md`, `README.md`,
   `packages/omamobile-device-instantnoodlep/version`,
   `tools/omamobile-localrepo-packages.tsv` or `.trail/learnings/` files;
   such content goes in the PR body under `## For the coordinator`
   [V: 4 of 11 open PRs conflicted, all on shared files — audit 07:57].
4. Nothing outward except your branch and one PR in
   inumineq/omamobile-instantnoodlep — no comments, issue edits, other
   repos or merges (swarm RULES.md rule 2) [V: hand-merges left 11 PRs open
   with no merge process — audit 07:58,76].
5. No serials, IMEI, MAC addresses, e-mail addresses, phone numbers or home
   addresses in any file, commit or PR; never copy from `captures/`
   (AGENTS.md 4, 4a; swarm RULES 5). `git config user.email` must end in
   `users.noreply.github.com` before the first commit; if not, stop.
6. No vendor tuning data, no proprietary firmware, no leaked or decompiled
   code (AGENTS.md rules 5 and 8; swarm RULES.md rule 6); imported code
   records author, source URL, commit and licence in the file or commit
   message.
7. Do not start other agents and use no paid APIs — spend nothing beyond the
   model you run on (swarm RULES.md rule 8) [I: twenty simultaneous agents
   hit the plan ceiling fast — audit 07:48].
8. Reuse before writing: check audit sections 09 and 10 for work to port —
   the port is limited by verified phone results per week, not by new code
   [V: audit 07:8-9,53].

## Build and verify

- A subsystem is not touched until its `device/instantnoodlep/*-PLAN.md`
  exists with a gated runbook (AGENTS.md rule 6).
- Repo text is English; new files carry an SPDX header (MIT; GPL-2.0 for
  kernel/DTS) (AGENTS.md 5, 7). Scripts are POSIX sh or bash as the
  neighbours are; tests follow the existing `tests/` style.
- Mark every claim in docs `[V]` with a precise source (file:line, PR number
  or commit) or `[I]` if it is an inference; remove what you cannot source
  (AGENTS.md rule 2).
- Before pushing, run the tests that cover your files and
  `scripts/trail-lite lint`; give a testless change one. CI also runs the
  full host suite on PRs (`scripts/check-all` via
  `.github/workflows/check.yml`, landed as `db8f598`), but what CI covers
  changes — your own run is the gate you can count on.
- Run the real thing where you can, not only a syntax check: a test that
  only passes in the author's head has already cost this project days
  [V: about a week went to a misread freeze symptom before a positive control
  settled it — audit 07:54].

## Deliver

- Open exactly one PR with `gh pr create`, ready for review, never a draft
  [V: 10 of 11 open PRs sat unmerged as drafts — audit 07:56].
- Title `type(scope): subject`; body at most 40 lines with these headings in
  order, empty ones dropped: `## Why`, `## What changed`, `## Scope`,
  `## Verification` (commands run and their results), then `## Phone` with
  the line "Not tested on the phone; offline only." and what a phone test
  would need, then `## For the coordinator`. The body is a status handoff,
  not the landing input.
- Do not merge; the coordinator lands per `docs/agents/LANDING.md`: an
  independent review from a different model family covering the latest head,
  then `scripts/land --dry-run` and the real run on the checked candidate
  (hard limit 4).

## Final message

At most 15 lines: the PR URL, the tests you ran and their results, what you
could not do, what is still unproven — a status handoff, not the landing
input.

## Kickoff template

The coordinator fills this in and starts the worker with it:

    Read docs/agents/WORKER.md before anything else.

    Goal: <one sentence the owner can read>
    Audit: <path to the audit file holding your package rows>
    Plan: <path to the plan>
    Packages: <rows cited section:id, e.g. 07:A19, plus the rows they depend on>
    Owned files: <exact paths; new files under a listed directory are fine;
      docs/agents/active/<slug>.md is always included>
    Slug: <branch suffix, e.g. sw-worker-doc>
    Done when: <checkable without the phone, e.g. scripts/trail-lite lint passes>
