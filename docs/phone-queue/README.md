<!-- SPDX-License-Identifier: MIT -->
# Phone test queue: `docs/phone-queue/`

Phone test requests used to live only in chat history [V: audit
2026-12-05, section 07 row "Telefonens testkø (anmodning 1-26)": the queue
existed in Orca messages only]. This directory is the queue in git: one file
per queued phone test, one file per result, and a generated register of every
gate and runbook step id in the plans and runbooks. Package `07:A13` and
`07:A14` of the audit.

Everything here is documentation and tooling. No phone is touched by the lint
or the tests; the commands written in an entry are run by an agent or the
owner on the bench, under AGENTS.md rule 1.

## Layout

```
docs/phone-queue/
├── README.md            this file (the format)
├── NNN-slug.md          one queued phone test per file (001, 002, ...)
├── gates.tsv            generated gate register (scripts/phone-gates extract)
└── results/
    ├── README.md        the result format
    └── NNN-slug.md      one result per executed queue entry
```

`NNN` is a three-digit serial, unique, assigned in queue order. The slug is
lowercase `[a-z0-9-]+`. A queue file and its result share the stem
`NNN-slug`.

## Queue entry format (`NNN-slug.md`)

A markdown file with an SPDX header, a title, a fixed field list, and four
fixed sections. `scripts/phone-gates lint` enforces every rule below and
fails on any violation.

```markdown
<!-- SPDX-License-Identifier: MIT -->
# 004-pr208-g1-suspend-idle

- id: 004-pr208-g1-suspend-idle          # must equal the file stem
- title: one line, what the test decides
- source: audit/plan/PR citation, e.g. `PR #208 G1; audit 03:S2; PM-PLAN §4.3 G1-G2`
- image: path on the bench laptop, or `none` (runs on the installed daily)
- image-sha256: 64-hex, a >=8-hex prefix + `…` as recorded in
  docs/agents/state.md, or `at-run-time: <SHA256SUMS path>`; `none` only
  when the entry has no image at all
- owner-present: yes | no | partial: <what the owner does, e.g. cable in/out>
- est-minutes: positive integer
- flash-gate: no | yes: <the exact flash command the owner personally runs after an explicit go>
- unblocks: what this test decides or frees

## Commands

```sh
# every agent-run command, exactly as run; read-only or RAM boot unless flash-gate is yes
```

## Expect

## Stop condition

## Rollback
```

Rules the lint checks:

1. File name matches `^[0-9]{3}-[a-z0-9-]+\.md$`; serials are unique; `id:`
   equals the file stem.
2. All nine fields are present exactly once, with valid values. A value may
   carry a trailing annotation (`yes (pairing)`, `fa1a2d09… [V: ...]`); the
   lint checks the base value: `owner-present` in `yes|no|partial: ...`;
   `est-minutes` a positive integer; `flash-gate` either `no` or
   `yes: <command>`; if `flash-gate` is `yes`, `owner-present` must be `yes`.
3. `image-sha256` must always be given: a 64-hex hash, a >=8-hex prefix
   followed by `…` (as recorded in `docs/agents/state.md`), or
   `at-run-time: <SHA256SUMS path>`. `none` only when the entry has no image
   at all; an entry with `image: none` that runs on the installed daily still
   records that image's sha256.
4. The four sections `## Commands`, `## Expect`, `## Stop condition`,
   `## Rollback` exist and are non-empty. All agent-run commands live in
   `## Commands`.
5. Safety (AGENTS.md rule 1): every command in `## Commands` must be
   read-only or RAM-only — allowed: `adb shell` reads, `adb push`/`pull`/
   `install`, `fastboot getvar`, `fastboot boot`, `fastboot reboot`, reboots,
   `ssh` reads, package installs via `pacman -U` of a named local archive.
   The lint fails the file if a `## Commands` block contains
   `fastboot flash|erase|oem|set_active|flashing|snapshot-update`,
   `--set-active`, `dd ... of=/dev/<block device>`, or a wipe, unless
   `flash-gate: yes` is set. A `flash-gate: yes` entry is the owner's step:
   the owner runs the named flash command personally, after an explicit go,
   with the rollback image named in `## Rollback` (per AGENTS.md rule 1 the
   runbook must show the exact command block, expected output, stop
   condition and rollback before the session).
6. Privacy (AGENTS.md rules 4 and 4a): no MAC addresses, IMEI, serials,
   e-mail addresses or phone numbers anywhere in the file. `captures/` is
   private; quote the fact, not the file. The lint scans for these patterns.

## Result format (`results/NNN-slug.md`)

One result per executed entry, same stem. Required fields (lint-checked):

```markdown
<!-- SPDX-License-Identifier: MIT -->
# 004-pr208-g1-suspend-idle

- id: 004-pr208-g1-suspend-idle     # must match an existing queue entry
- date: 2026-12-10
- outcome: pass | fail | blocked
- image-sha256: <full 64-hex actually booted>
- gates-closed: PM-PLAN G1, PR #208 G1   # ids that must exist in gates.tsv
- evidence: redacted summary; no identifiers, no captures
```

The lint fails when a result's `id` has no queue entry, when a required field
is missing, when `gates-closed` names an id absent from `gates.tsv`, or when a
private pattern appears.

## Gate register (`gates.tsv`)

`gates.tsv` is generated, never hand-edited: `scripts/phone-gates extract`
rewrites it from `device/instantnoodlep/*-PLAN.md` and `docs/runbooks/`, and
`scripts/phone-gates lint` fails when the file and the documents disagree
(any added, removed or renamed step id, or any changed derived field).

Columns (tab-separated, header row first):

```
id	file	needs-phone	needs-owner	status	evidence
```

- `id` — the step id, `[A-Z]{1,3}[0-9]+[a-z]?(\.[0-9]+[a-z]?)?` (G1, B2, R0.2b).
- `file` — repo-relative path of the defining document.
- `needs-phone` — `yes` when the defining block names phone-side work
  (`fastboot`, `adb`, `172.16.42.1`, `ssh root@`, `(phone`, `on the phone`,
  `over SSH`, `USB-SSH`); `no` when it names host-only work (`laptop`,
  `offline`, `omabook`, `omaserver`, `host`); `yes` otherwise (a step in a
  device plan or runbook is phone work unless it says otherwise).
- `needs-owner` — `yes` when the block names owner participation
  (`owner go`, `OWNER GO`, `explicit go`, `owner present`, `owner-attended`,
  `owner-run`, `owner must`, `owner uses/presses/looks/taps/holds`, `ejer`),
  else `no`.
- `status` — `done` only when the block carries a `[V` evidence mark together
  with a success word (`passed`, `done`, `completed`, `closed`, `verified`);
  `open` otherwise. Status is claimed by the documents, not by this table.
- `evidence` — `L<line>` of the definition plus the first `[V: ...]` citation
  in the block, if any.

A step id is *defined* by a line that starts a table row's first cell
(`| G1: ... |`, `| **F5 OWNER GO** |`, `| R0.2b |`), or a heading
(`### B0. Before ...`, `### D4: ...`, `### R2-R7. ...`). Heading ranges with a
shared letter prefix (`R2-R7`, `D6-D7`) expand to their members. Prose
mentions (`steps R1-R6`, `A0-A7`) are references, not definitions, and are not
extracted. The definition block is the table row itself, or the heading plus
its section text up to the next heading.

`scripts/phone-gates count` prints the row counts, including the number of
open phone-gated steps (`status=open` and `needs-phone=yes`).

## Commands

```sh
scripts/phone-gates extract   # regenerate gates.tsv from the documents
scripts/phone-gates lint      # default: queue + results + gates.tsv vs documents
scripts/phone-gates count     # row counts (open phone-gated steps, ...)
tests/phone-queue             # host test, including the failing mutations
```

`PHONE_GATES_ROOT=<dir>` overrides the repo root (used by the host test).
