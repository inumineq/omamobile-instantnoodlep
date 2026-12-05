<!-- SPDX-License-Identifier: MIT -->
# 019-otg-t5-keyboard

- id: 019-otg-t5-keyboard
- title: OTG T5 — keyboard directly in the port, back to laptop
- source: audit 02:S3; TYPEC-DP-PLAN (T5); audit PLAN.md §S5
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (handles the OTG adapter)
- est-minutes: 15
- flash-gate: no
- unblocks: host mode in the daily; the VBUS question (A9)

## Commands

```sh
# owner plugs the USB-C OTG adapter with a keyboard into the phone
ssh root@172.16.42.1 'lsusb; libinput list-devices | grep -i keyboard; evtest /dev/input/event* --query ... 2>/dev/null | head'
ssh root@172.16.42.1 'cat /sys/class/typec/port0/power_role; dmesg | grep -iE "dwc3|otg|vbus" | tail -10' > otg-t5.log
# back to laptop: unplug adapter, plug to laptop
ssh root@172.16.42.1 'ip addr show usb0; ping -c 2 172.16.42.2'   # gadget side reachable from the laptop
```

## Expect

Keyboard enumerates in host mode (power_role flips to source); events visible; back on the laptop the gadget side answers.

## Stop condition

No enumeration after replug; VBUS negotiation failure; hang (owner Power + Volume Up).

## Rollback

Read-only; unplug/replug. No flash.
