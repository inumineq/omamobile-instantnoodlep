<!-- SPDX-License-Identifier: MIT -->
# 004-pr208-g1-suspend-idle

- id: 004-pr208-g1-suspend-idle
- title: PR #208 open gate G1 — RAM boot of the no-clk_ignore_unused image, screen-off idle current, one suspend/resume
- source: PR #208 "Not done yet" (runbook step G1); audit 03:S2; device/instantnoodlep/PM-PLAN.md §4.3 G0-G2; audit PLAN.md §Søvn og vækning
- image: ~/android/build/k3-req23/boot-typec-noclk.img
- image-sha256: fa1a2d09… [V: docs/agents/state.md; full hash in ~/android/build/k3-req23/SHA256SUMS]
- owner-present: yes (go and cable)
- est-minutes: 45
- flash-gate: no
- unblocks: PR #208 merge, the G2 flash (entry 005), device package 0.0.11, and the SoC low-power investigation

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
(cd ~/android/build/k3-req23 && sha256sum -c SHA256SUMS)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-req23/boot-typec-noclk.img
# G0 identify state (PM-PLAN §4.3 G0)
ssh root@172.16.42.1 'uname -r; cat /sys/power/mem_sleep; cat /sys/power/state; cat /sys/power/wakeup_count; grep -H . /sys/class/power_supply/*/current_now'
# G1 baseline: sampler 15 min, display off, Wi-Fi on, aggregates only (PM-PLAN §4.3 G1)
ssh root@172.16.42.1 'tools path: /root/instantnoodlep-pm-sample --duration 900 --interval 5'   # push the sampler first, per its header
# idle current with the cable out: unplug USB, keep an external log observer (PM-PLAN §4.2 B1)
ssh root@172.16.42.1 'for d in /sys/class/power_supply/*; do echo "$d online=$(cat $d/online 2>/dev/null)"; done'
# G2: one suspend, owner presses Power once after 30 s (PM-PLAN §4.3 G2)
ssh root@172.16.42.1 'systemctl suspend'
```

## Expect

`uname -r` = the req23 release; `s2idle` present/selected; gauge answers with stable units; sampler CSV under /tmp with current/voltage/temp and wake deltas; with the cable out all USB supplies `online=0`; one `systemctl suspend` enters s2idle, success count increments, the power key resumes to a usable lock screen, no oops.

## Stop condition

No resume within 60 s, hard hang, reboot or unexplained repeated wake → owner uses the known hard-reboot method (Power + Volume Up [V: PR #209]) and logs are reviewed before any repeat [V: PM-PLAN §4.3 G2]; gauge path vanishes or current/temperature anomaly; USB SSH is the only observer (not acceptable for suspend [V: PM-PLAN §4.3 note]); bootloader freeze with the cable in during reboot.

## Rollback

RAM only: `fastboot reboot` returns to the installed daily on `boot_b`. Stop the sampler with Ctrl-C, remove the private CSV after recording redacted aggregates [V: PM-PLAN §4.2 B1 rollback]. No device state persists.
