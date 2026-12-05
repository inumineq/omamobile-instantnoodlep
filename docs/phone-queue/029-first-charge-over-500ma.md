<!-- SPDX-License-Identifier: MIT -->
# 029-first-charge-over-500ma

- id: 029-first-charge-over-500ma
- title: First charge session over 500 mA (package 1) with the USB-C meter
- source: audit 03:S6; POWER-M5-PLAN charger P2 rows; owner decision D5 (meter)
- image: the charger candidate image (package 1, k3-slim-p2 family)
- image-sha256: at-run-time: <p2 build dir>/SHA256SUMS
- owner-present: yes (with the USB-C meter)
- est-minutes: 60
- flash-gate: no
- unblocks: 1.5/3 A, charge time

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <p2 candidate image>
# owner inserts the USB-C meter between charger and phone, starts the log
ssh root@172.16.42.1 'cat /sys/class/power_supply/bq27411-0/{status,capacity,voltage_now,current_now,temp} | paste - - - - -; dmesg | grep -iE "bq27|charger|chg" | tail -15' > charge-500.log
# repeat for 60 min, sampling every 5 min
```

## Expect

Charging above 500 mA on the meter (start from 500 mA [V: audit PLAN.md S6]); gauge agrees within tolerance; no STOP event; temp < 29.7 °C class behavior [V: state.md P2 RAM result]; no hang.

## Stop condition

STOP event or gauge cfgupdate write line; temp/voltage out of range [V: DAILY-K3-RUNBOOK R7]; hang (owner Power + Volume Up).

## Rollback

RAM only: `fastboot reboot` to the installed daily; unplug the charger.
