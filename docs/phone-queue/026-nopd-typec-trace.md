<!-- SPDX-License-Identifier: MIT -->
# 026-nopd-typec-trace

- id: 026-nopd-typec-trace
- title: nopd on K-typec with control boot and trace (package 2)
- source: audit 03:S3; TYPEC-DP-PLAN (nopd rows, T1.4, mmcx hypothesis); branch inumineq/power-nopd-trace
- image: the nopd K-typec candidate (package 2)
- image-sha256: at-run-time: <nopd build dir>/SHA256SUMS
- owner-present: yes (go and cable)
- est-minutes: 40
- flash-gate: no
- unblocks: T1.4, the mmcx hypothesis

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <nopd image>
ssh root@172.16.42.1 'dmesg | grep -iE "pd|typec|tcpm|tcpci|usb" | tail -40' > nopd-trace.log
# control boot on the same cable with the daily, same trace
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-daily2-qce-gmu-typec/boot-daily2-qce-gmu-typec.img
ssh root@172.16.42.1 'dmesg | grep -iE "pd|typec|tcpm|tcpci|usb" | tail -40' > control-trace.log
```

## Expect

Both traces captured; the PD/trace delta between nopd and control explains (or rules out) the mmcx hypothesis; no hang.

## Stop condition

Hang or bootloader freeze (owner Power + Volume Up, cable-in freeze rule [V: state.md]); no SSH within 2 min.

## Rollback

RAM only: `fastboot reboot` to the installed daily.
