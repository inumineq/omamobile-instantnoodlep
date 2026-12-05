<!-- SPDX-License-Identifier: MIT -->
# 045-shell-settings-ownertest

- id: 045-shell-settings-ownertest
- title: T6 — owner test of shell and Settings after rebase: home, Back from both edges, Security page with PIN change
- source: audit 05:T6; SHELL-UX-PLAN; MORNING-PKG-RUNBOOK V5
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes
- est-minutes: 15
- flash-gate: no
- unblocks: audit 05 rows 8-10; the upstream PR of the shell patches

## Commands

```sh
ssh root@172.16.42.1 'omamobile-settings --version; omamobile-settings --check; test ! -e /etc/omamobile/lock-pin-users && echo "no lock-pin roster"' > settings-check.log
# owner on screen: home strip, Back gesture from both edges, Settings > Security > PIN change (test PIN), then back
ssh root@172.16.42.1 'hyprctl dispatch ... 2>/dev/null | head -2; journalctl --user -u omamobile-shell --since "-10 min" | tail -20' >> settings-check.log
```

## Expect

Settings version/check OK [V: MORNING-PKG-RUNBOOK V5 expect]; no lock-pin roster; home and Back work from both edges; Security page opens and the PIN change flow completes.

## Stop condition

Shell crash on gesture (the 0.2.133-1.2 launcher regression class [V: state.md]); Settings page missing.

## Rollback

Read-only apart from the PIN test (owner reverts it on screen); shell restart if needed. No flash.
