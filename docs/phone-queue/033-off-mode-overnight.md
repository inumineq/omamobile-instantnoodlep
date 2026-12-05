<!-- SPDX-License-Identifier: MIT -->
# 033-off-mode-overnight

- id: 033-off-mode-overnight
- title: Off-mode current over one night (cable out)
- source: audit 03:S10; state.md off-mode-charge learning l-838f7998
- image: none (installed daily on `boot_b`, powered off, cable out)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes
- est-minutes: 5
- flash-gate: no
- unblocks: the off-mode decision

## Commands

```sh
# owner powers the phone off with the cable out (it stays off only then [V: state.md])
ssh root@172.16.42.1 'cat /sys/class/power_supply/bq27411-0/capacity; poweroff'
# next morning, before any cable: owner reads the gauge on the powered-off phone via the meter, or boots and reads immediately
ssh root@172.16.42.1 'cat /sys/class/power_supply/bq27411-0/{capacity,voltage_now,current_now,temp} | paste - - - -'   # after a cable-less boot, first thing
```

## Expect

Capacity delta over the night recorded once; phone stayed off (no silent reboot) [V: off-mode-charge:1 behavior, state.md].

## Stop condition

Phone rebooted overnight (record, stop the series); gauge missing.

## Rollback

Read-only; no flash. `fastboot oem off-mode-charge` changes are NOT tested here — they are a write and need the owner's separate go [V: audit 07 proposal table, "usikkert"].
