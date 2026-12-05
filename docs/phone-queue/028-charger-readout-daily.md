<!-- SPDX-License-Identifier: MIT -->
# 028-charger-readout-daily

- id: 028-charger-readout-daily
- title: Charger readout on the wall charger (A-to-C) and USB-C PD brick on the daily kernel — `usb_type`, limit, TCPM psy
- source: audit 03:S5; POWER-M5-PLAN §7 (P1 gauge, charger rows); TYPEC-DP-PLAN TCPM rows
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (swaps the chargers)
- est-minutes: 15
- flash-gate: no
- unblocks: CDP/DCP status, replan of K1

## Commands

```sh
# owner plugs the wall charger with the A-to-C adapter
ssh root@172.16.42.1 'cat /sys/class/power_supply/usb/usb_type 2>/dev/null; cat /sys/class/power_supply/*/online; cat /sys/class/typec/port0/../pdo* 2>/dev/null | head; dmesg | grep -iE "tcpm|tcpci|psy" | tail -15' > charger-a2c.log
# owner swaps to the USB-C PD brick with C-to-C
ssh root@172.16.42.1 'cat /sys/class/power_supply/usb/usb_type 2>/dev/null; cat /sys/class/power_supply/*/current_now /sys/class/power_supply/*/voltage_now | paste - -; dmesg | grep -iE "pd|pps|tcpm" | tail -15' > charger-pd.log
```

## Expect

`usb_type` shows the expected class per charger (SDP/CDP/DCP or PD contract); current/voltage plausible at ≤ 500 mA without a meter (all above 500 mA is locked until the meter exists [V: audit 03 question 1]); TCPM log lines sane.

## Stop condition

Heat or abnormal current (gauge > 45 °C or > 4.45 V → unplug [V: DAILY-K3-RUNBOOK R7 stop]); charger negotiation loop.

## Rollback

Read-only; unplug. No flash.
