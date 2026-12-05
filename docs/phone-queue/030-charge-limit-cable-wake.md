<!-- SPDX-License-Identifier: MIT -->
# 030-charge-limit-cable-wake

- id: 030-charge-limit-cable-wake
- title: Charge limit and cable-wake (K3 rebase)
- source: audit 03:S7; POWER-M5-PLAN T3.5/T1.6; package runbook inumineq/power-charge-limit-runbook
- image: the rebased K3 charge-limit candidate
- image-sha256: at-run-time: <build dir>/SHA256SUMS
- owner-present: yes
- est-minutes: 60
- flash-gate: no
- unblocks: T3.5, T1.6

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <charge-limit image>
ssh root@172.16.42.1 'echo <limit> > /sys/class/power_supply/battery/charge_control_limit 2>/dev/null || cat /sys/class/power_supply/battery/*limit* 2>/dev/null; cat /sys/class/power_supply/bq27411-0/capacity' > limit.log
# cable-wake: unplug, suspend, replug after 30 s (PM-PLAN G4 pattern)
ssh root@172.16.42.1 'systemctl suspend'
```

## Expect

The charge limit is accepted and the gauge trend respects it; one wake on cable attach, no heat/current abnormality, no repeated attach wake [V: PM-PLAN §4.3 G4].

## Stop condition

No wake on attach; abnormal current/heat on replug; repeated attach wakes → unplug, wake by power key, do not test higher PD [V: PM-PLAN G4 rollback].

## Rollback

RAM only: `fastboot reboot` to the installed daily; remove any limit written (the candidate's own sysfs write is part of the tested feature — record it, reset to default after).
