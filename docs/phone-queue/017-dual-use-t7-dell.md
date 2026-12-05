<!-- SPDX-License-Identifier: MIT -->
# 017-dual-use-t7-dell

- id: 017-dual-use-t7-dell
- title: T7 on the A1 rung 2 with rung 0 as control — role, pin assignment, xHCI, hub, HID, detach, gadget at 60 s (Dell U3219Q)
- source: audit 02:S1; device/instantnoodlep/DUAL-USE-PLAN.md (T7); TYPEC-DP-PLAN §7
- image: per DUAL-USE-PLAN rung 2 candidate (A1 image family)
- image-sha256: at-run-time: <rung build dir>/SHA256SUMS
- owner-present: yes
- est-minutes: 55
- flash-gate: no
- unblocks: the whole dual-use core; decides whether A3 and more fixes are needed

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <rung2 image>
ssh root@172.16.42.1 'lsusb -t; lspci -nn | grep -i xhci; hyprctl monitors; ls /sys/class/typec/' > t7-rung2.log
# owner plugs the Dell U3219Q; pin assignment + DPAltMode check
ssh root@172.16.42.1 'cat /sys/class/typec/port0/power_role; cat /sys/class/typec/port0/data_role; dmesg | grep -iE "dwc3|typec|dp" | tail -20'
# hub + HID: Logitech receiver in the Dell's USB hub
ssh root@172.16.42.1 'libinput list-devices | grep -i logitech; evtest --query ... 2>/dev/null | head -3'
# detach, then gadget recovery at 60 s
ssh root@172.16.42.1 'lsusb; ip addr show usb0'   # unplug Dell; wait 60 s; gadget must return
```

## Expect

Correct role/pin assignment on the Dell; xHCI up; hub enumerates the HID receiver; DP picture; after detach the USB gadget returns within 60 s [V: the rung-0 control defines "correct" — DUAL-USE-PLAN T7].

## Stop condition

Gadget does not return by 60 s (the known Fix1 failure [V: docs/agents/state.md]); USB2 behind a 4-lane DP monitor does not enumerate [V: learning 2026-11-18 slim-all]; hang → owner Power + Volume Up.

## Rollback

RAM only: `fastboot reboot` to the installed daily. No dock state persists.
