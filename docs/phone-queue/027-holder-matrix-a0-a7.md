<!-- SPDX-License-Identifier: MIT -->
# 027-holder-matrix-a0-a7

- id: 027-holder-matrix-a0-a7
- title: Holder-matrix, full run A0-A7 (90 min unattended after a 5-min owner setup)
- source: audit 03:S4; docs/runbooks/HOLDER-MATRIX-RUNBOOK.md; tools/instantnoodlep-holder-matrix; tests/instantnoodlep-holder-matrix
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: partial: cable only
- est-minutes: 5
- flash-gate: no
- unblocks: package standards for BT and USB

## Commands

```sh
scp tools/instantnoodlep-holder-matrix root@172.16.42.1:/root/
ssh root@172.16.42.1 'tmux new -s holder -d && tmux send -t holder "/root/instantnoodlep-holder-matrix --rows A0-A7 --out /root/holder-$(date -u +%Y%m%dT%H%M%SZ).md" Enter'
# owner plugs/unplugs the cable when the run asks; agent collects the report after 90 min
```

## Expect

One report with rows A0-A7 each PASS/FAIL; the tool is read-only apart from its own report file [V: HOLDER-MATRIX-RUNBOOK ground rules, same class as POWER-BASELINE-RUNBOOK].

## Stop condition

Phone needed back (Ctrl-C in tmux); reboot (rerun; nothing changed); any row that writes sysfs — the tool must not (host test enforces it [V: tests/instantnoodlep-holder-matrix]).

## Rollback

Read-only; keep the redacted report.
