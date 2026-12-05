<!-- SPDX-License-Identifier: MIT -->
# 014-gnss-outdoors

- id: 014-gnss-outdoors
- title: GNSS outdoors — fix acquisition
- source: audit 01 row 9; device/instantnoodlep/GNSS-M5-PLAN.md
- image: none (installed daily on `boot_b`, or the qualified modem/GNSS RAM image)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (carries the phone outdoors)
- est-minutes: 20
- flash-gate: no
- unblocks: GNSS, maps

## Commands

```sh
ssh root@172.16.42.1 'ls /dev/gnss*; gpspipe -w -n 10 2>/dev/null | head -20 || qmicli... ' > gnss.log 2>&1 || true
ssh root@172.16.42.1 'cat /sys/class/gnss/gnss0*/fix 2>/dev/null; dmesg | grep -i gnss | tail -10'
```

## Expect

GNSS device node present; a fix (lat/lon class only, coordinates stay private) within the plan's timeout outdoors; dmesg clean.

## Stop condition

No device node; no fix after the plan's timeout twice; owner stops the walk.

## Rollback

Read-only; no flash. Coordinates are never committed (AGENTS.md rule 4).
