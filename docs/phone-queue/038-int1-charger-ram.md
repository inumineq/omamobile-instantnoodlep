<!-- SPDX-License-Identifier: MIT -->
# 038-int1-charger-ram

- id: 038-int1-charger-ram
- title: T4 — int-1 from RAM: charger loaded by hand, cpuicc counters, modem untouched
- source: audit 04:T4; POWER-M5-PLAN (charger driver int-1); KERNEL-SIZE / daily2 notes
- image: the int-1 candidate (daily2 family with the charger driver as a module)
- image-sha256: at-run-time: <int-1 build dir>/SHA256SUMS
- owner-present: yes (charging, owner)
- est-minutes: 60
- flash-gate: no
- unblocks: the new daily kernel

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <int-1 image>
ssh root@172.16.42.1 'modprobe <charger module>; ls /sys/class/power_supply/; cat /sys/class/power_supply/bq27411-0/current_now; dmesg | grep -iE "cpuicc|charger|qcom" | tail -20' > int1.log
# cpuicc counters, read-only
ssh root@172.16.42.1 'cat /sys/kernel/debug/qcom_stats/*/count 2>/dev/null; cat /sys/bus/platform/devices/*cpuicc*/stats 2>/dev/null | head' >> int1.log
# modem untouched: verify no modem NV access happened
ssh root@172.16.42.1 'dmesg | grep -iE "modem|qmi|rmnet" | tail -5' >> int1.log
```

## Expect

Charger module loads by hand (P2-class behavior: SDP 500 mA from the laptop, no STOP [V: state.md P2 RAM result]); cpuicc counters readable; modem log shows no unexpected access.

## Stop condition

Module load hangs the boot (camera-class rule: modules must not block boot); charger STOP event; temp anomaly → unplug.

## Rollback

RAM only: `fastboot reboot` to the installed daily; unplug the charger.
