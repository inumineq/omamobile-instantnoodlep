<!-- SPDX-License-Identifier: MIT -->
# Phone test queue

[V] This directory tracks one phone test per file and one result per run.
Run `scripts/phone-queue-lint` from the repository root before filing either.
The lint checks requests, results and tracked files. Host tests use temporary
fixtures. See [the lint](../../../scripts/phone-queue-lint).

## Requests

[I] Choose a date and unique lowercase slug for `requests/YYYY-MM-DD-slug.md`.
Copy a checked-in example and cite the plan and line for the proposed test.
The three examples cover a [read](requests/2026-12-05-daily-suspend-baseline.md),
a [RAM boot](requests/2026-12-05-adsp-ram-baseline.md) and a
[conditional write](requests/2026-12-05-dell-daily-promotion.md).

[V] After the SPDX header and title, set `class:` and `source:`. Use optional
`preflight: [I]` for prerequisites and `owner-action: [I]` for required
screen, button or cable work. Each `## Step <slug>` has four subsections in
order: Commands, Expect, Stop, Rollback. Put one complete literal command
per line in an unindented three-backtick `sh` fence, including any commands
listed under Expect, Stop or Rollback. Put observations and instructions
in `> [I]` prose lines in those three sections. Owner-only steps may leave
Commands empty and describe the action in `owner-action:`. [Lint grammar](../../../scripts/phone-queue-lint).

| Class | Allowed work [V] |
| --- | --- |
| `read` | Allowlisted SSH or ADB reads. |
| `ram-boot` | The same reads plus the bench-style fastboot slot preflight and RAM boot using an absolute image path. |
| `owner-hands` | Required screen, button or cable action and any allowlisted reads or RAM boot. |
| `write` | The allowlisted reads and RAM boots, plus the specific write forms below. Each write requires its own gate. |

[V] The lint requires ASCII request files. In free text it reports lines
with write-capable tools, write operation tokens or block device paths.
A whole-line match to a normalized read-only command is exempt from this
scan. Put commands in fences, where the lint checks whole invocations.
Put each writing
invocation in its own Commands block with expected output, a stop condition
and rollback. Plan writing rollback commands as separately gated steps or
recovery requests. The coordinator checks prerequisites, image paths and
command effects before requesting permission. [Lint](../../../scripts/phone-queue-lint).

[V] The write allowlist accepts these exact forms.

- `fastboot flash boot_b IMAGE`, `fastboot --slot=b flash boot IMAGE`, or
  `fastboot --slot b flash boot IMAGE`, with an absolute image path under
  `/var/tmp/phone-queue/` and no `.` or `..` path components.
- `fastboot --set-active=b`.
- `fastboot erase userdata` or `fastboot format userdata`.
- The exact B5 GPT transaction shown in the write example.

[V] The coordinator obtains the owner's explicit permission for each write.
A boot B flash or slot B activation requires B5 as the next write, in a
separate step. Between them, follow the plan to boot the candidate once and
prepare B5 from fresh reads. A rollback boot B flash needs its own B5.
[Hardware rules](../../../AGENTS.md) · [B5 learning](../../../.trail/learnings/2026-11-25-run-b5-after-every-boot-b-claude.md).

## Results

[I] The coordinator chooses the next positive run number for that request
and saves `results/YYYY-MM-DD-slug.run-N.md`. Record the full image SHA-256,
kernel release, complete kernel command line with each identifier-bearing
argument replaced by `[redacted]`, and the bench or manual command used. Record
`kernel-observed: yes` only with evidence that the kernel ran. For a run that
could not reach the kernel, record `no` and use the expected release and full
command line from the image. Capture logs in
a private path under `captures/` and copy only concise redacted evidence.

[V] Before the first write, the coordinator opens `RUN-ID.md` under
`~/.local/state/omamobile/phone-ledger/` with an SPDX header, a title and
`outcome: pending`. Keep the ledger outside Git worktrees. After the owner
gives the go for a specific step, record the step slug, run ID, SHA-256 of
the prepared request, UTC timestamp and owner's exact words in double
quotes, with private identifiers redacted. The record has the form
`step-go: STEP RUN-ID REQUEST-SHA256 YYYY-MM-DDTHH:MM:SSZ "OWNER WORDS"`.

[I] Before executing each write, the coordinator runs the gate check with
that run ID and step and stops if it fails.

```sh
scripts/phone-queue-lint --check-go docs/agents/phone-queue YYYY-MM-DD-slug.run-N STEP
```

[V] The check requires a matching go in the selected pending local ledger.
A go is valid from its timestamp through 12 hours later. The lint rejects
ledger files and go records in Git. Tests can set
`PHONE_QUEUE_LEDGER_DIR` to an external fixture directory when `CI` is
unset. The bench accepts RAM jobs and refuses partition writes at its
runner boundary.

[V] The ledger relies on the coordinator account's filesystem permissions.
Any process running as the owner can write it. [Ledger path check](../../../scripts/phone-queue-lint).

[I] After the run, close the local ledger by replacing `pending` with the
outcome. File a separate redacted result in Git and name the last step
reached in evidence for an incomplete run.
[Lint](../../../scripts/phone-queue-lint) · [Bench](../../../tools/instantnoodlep-bench).

[V] Interpret bench outcomes using this table. Strip a journal's `done-`
prefix before mapping. Use `fail` only with evidence that the kernel ran and
a check failed. A freeze is `invalid: bootloader-freeze` when confirmed,
or `invalid: no-handover-unknown` when the evidence is inconclusive.
[Bench outcomes](../../runbooks/BENCH-RUNBOOK.md#run) · [Bench implementation](../../../tools/instantnoodlep-bench).

| Bench result | Queue outcome |
| --- | --- |
| `pass` | `pass` |
| `fail` | `fail` |
| `invalid-bootloader-frozen` | `invalid: bootloader-freeze` |
| `invalid-no-kernel-handover`, `invalid-handoff-unknown`, `invalid-no-ram-ssh`, legacy `fail-no-ram-ssh` | `invalid: no-handover-unknown` |
| `invalid-test-transport`, `invalid-late-ssh` | `invalid: transport` |
| `invalid-interrupted` | `invalid: interrupted` |
| `invalid-image-checksum` | `invalid: image-checksum` |
| `invalid-slot-preflight` | `invalid: slot-preflight` |
| `invalid-ram-boot` | `invalid: ram-boot` |

[I] Copy the example structure for
`results/2026-12-05-adsp-ram-baseline.run-1.md` and replace the illustrative
values with evidence from the actual run.

<!-- example: results/2026-12-05-adsp-ram-baseline.run-1.md -->
```markdown
<!-- SPDX-License-Identifier: MIT -->
# ADSP RAM boot stopped before kernel handoff was established

outcome: invalid: no-handover-unknown
image-sha256: abcdefabcdefabcdefabcdefabcdefabcdefabcdefabcdefabcdefabcdefabcd
kernel-release: 7.3.0-rc6-instantnoodlep-k3-daily2-adsp
kernel-command-line: console=tty0
kernel-observed: no
command: fastboot boot /var/tmp/phone-queue/boot-daily2-adsp.img
capture: captures/2026-12-05-adsp-ram-baseline/run-1
evidence: [I] Example only. Fastboot returned OKAY. No candidate SSH by the deadline. The release and command line are illustrative image values, unobserved on the phone.
```

[V] The privacy scan runs before the lint checks structure. Check the
redacted result by hand as well. Keep raw logs, serials, MACs, IMEIs, SSIDs
and personal contact details out of Git. [Privacy scanner](../../../scripts/phone-queue-privacy) · [Hardware rules](../../../AGENTS.md).
