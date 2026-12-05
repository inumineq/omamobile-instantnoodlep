<!-- SPDX-License-Identifier: MIT -->
# 031-load-test-10min

- id: 031-load-test-10min
- title: Load test, 10 min, all kernels, cable in, zone log (agent alone)
- source: audit 03:S8; POWER-M5-PLAN T4.1, trips
- image: none (installed daily on `boot_b`); repeat per kernel via RAM boot if the bench is qualified (002)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no
- est-minutes: 20
- flash-gate: no
- unblocks: T4.1, thermal trips

## Commands

```sh
ssh root@172.16.42.1 'for i in $(seq 1 10); do date -u +%H:%M:%S; cat /sys/class/thermal/thermal_zone*/temp | paste -sd,; cat /sys/class/power_supply/bq27411-0/current_now; uptime; sleep 60; done' > load-10min.log
ssh root@172.16.42.1 'dmesg | grep -iE "thermal|trip|qcom" | tail -20' >> load-10min.log
```

## Expect

10 samples of zone temps + current + load; no thermal trip; temps within the plan's limits.

## Stop condition

Thermal trip in dmesg; current anomaly; hang (owner on call).

## Rollback

Read-only; stop the loop with Ctrl-C. No flash.
