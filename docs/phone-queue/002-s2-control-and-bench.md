<!-- SPDX-License-Identifier: MIT -->
# 002-s2-control-and-bench

- id: 002-s2-control-and-bench
- title: S2 control and bench — known control, cable in/out, RAM boot of the rebuilt daily, Wi-Fi log, return to daily
- source: audit PLAN.md §Telefonsessioner S2; audit 07:T1-T2
- image: ~/android/build/k3-daily-ram/boot-daily.img (rebuilt daily, RAM boot); control = installed daily on `boot_b`
- image-sha256: at-run-time: ~/android/build/k3-daily-ram/boot-daily.SHA256SUMS
- owner-present: yes (cable in/out and forced restart)
- est-minutes: 60
- flash-gate: no
- unblocks: qualifies the RAM bench (unattended RAM tests, the whole T5 ladder) and the baselines for all later comparisons

## Commands

```sh
# slot pre-check before any RAM boot
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b; fastboot getvar slot-retry-count:b
(cd ~/android/build/k3-daily-ram && sha256sum -c boot-daily.SHA256SUMS)
# control boot: the installed daily from boot_b (plain reboot, no RAM boot)
ssh root@172.16.42.1 'systemctl reboot' ; sleep 45; ssh root@172.16.42.1 'uname -r; systemctl is-system-running'
# RAM boot of the rebuilt daily
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-daily-ram/boot-daily.img
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; systemctl --failed'
# cable in/out (port-controlled hub if available: uhubctl), Wi-Fi log
ssh root@172.16.42.1 'iw dev wlp1s0 scan | grep -c "^BSS"; nmcli device wifi list | head; dmesg | tail -50' > wifi-log.txt
# return to the installed daily
ssh root@172.16.42.1 'systemctl reboot'   # boots from boot_b again
```

## Expect

Slot vars `b`, `yes`, `no`; `sha256sum -c` all OK; control boot reaches `running`; RAM boot reaches `running` with the rebuilt release string; Wi-Fi log captured with the AP list; after the final reboot the phone is back on the installed daily (`uname -r` = daily2 typec).

## Stop condition

RAM boot refused or no SSH within 2 min (cold-reboot to the bootloader before retrying [V: docs/runbooks/DAILY-K3-RUNBOOK.md R1]); bootloader freeze with the cable in during the reboot [V: docs/agents/state.md]; `degraded` with a unit the control boot does not fail on; any slot var changed. A hardware stop postpones the rest of the queue [V: audit PLAN.md §Telefonsessioner].

## Rollback

RAM only: `fastboot reboot` (or owner Power + Volume Up) returns to the installed daily on `boot_b`; slot A untouched, no `--set-active` sent, nothing flashed. Record the run in `device/instantnoodlep/NOTES.md` (masked).
