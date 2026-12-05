<!-- SPDX-License-Identifier: MIT -->
# 023-dock-gates-3-5

- id: 023-dock-gates-3-5
- title: Dock gates 3 and 5 — 30 min load, charge trend, suspend in dock, five plug/unplug cycles
- source: audit 02:S7; DUAL-USE-PLAN gates 3 and 5; POWER-M5-PLAN (3 A source)
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes
- est-minutes: 60
- flash-gate: no
- unblocks: daily use in the dock

## Commands

```sh
# owner docks on the Dell with the 3 A source
ssh root@172.16.42.1 'cat /sys/class/power_supply/*/online /sys/class/power_supply/*/current_now 2>/dev/null | paste - - ; uptime' > dock-load.log
# 30 min load: compile or stress loop on the phone, zone log
ssh root@172.16.42.1 'for i in $(seq 1 30); do cat /sys/class/thermal/thermal_zone*/temp; sleep 60; done' &
# suspend in dock, then five plug/unplug cycles
ssh root@172.16.42.1 'systemctl suspend'   # owner wakes after 60 s
ssh root@172.16.42.1 'for i in 1 2 3 4 5; do echo cycle $i; done; ls /sys/class/typec/; dmesg | grep -iE "dwc3|typec" | tail -30' > dock-cycles.log
```

## Expect

Charge trend stable under load (gauge responds); suspend in dock resumes cleanly; after five cycles the typec state and gadget are back to the docked baseline.

## Stop condition

Thermal trip; suspend does not resume in 60 s (owner Power + Volume Up); gadget lost after unplug and not back in 60 s.

## Rollback

Read-only measurements; undock. No flash.
