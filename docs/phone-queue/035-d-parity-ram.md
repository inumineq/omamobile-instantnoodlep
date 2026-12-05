<!-- SPDX-License-Identifier: MIT -->
# 035-d-parity-ram

- id: 035-d-parity-ram
- title: T1 — parity: rebuilt and rebased D from RAM; screen, Wi-Fi, BT, USB both ways
- source: audit 04:T1; audit 04 integration order (D rebase); DAILY-K3-RUNBOOK Part R checks
- image: the rebuilt+rebased D candidate (RAM image)
- image-sha256: at-run-time: <D build dir>/SHA256SUMS
- owner-present: yes (agent runs, owner at the cable)
- est-minutes: 30
- flash-gate: no
- unblocks: the recipe and the base; everything later

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
(cd <D build dir> && sha256sum -c SHA256SUMS)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <D RAM image>
# DAILY-K3-RUNBOOK R2-R7 checks: display, touch, GPU, Wi-Fi, BT, gauge
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; hyprctl monitors; nmcli device wifi list | head -3; bluetoothctl show | head -3; ls /sys/class/power_supply/' > d-parity.log
# USB both ways: gadget to laptop, host with a stick
ssh root@172.16.42.1 'ip addr show usb0; lsusb' 
```

## Expect

Boots to `running`; display + touch + GPU + Wi-Fi + BT + gauge all as in R2-R7 [V: DAILY-K3-RUNBOOK]; USB gadget and host both work.

## Stop condition

Any R check fails against the known control; no SSH within 2 min; bootloader freeze (owner).

## Rollback

RAM only: `fastboot reboot` to the installed daily.
