<!-- SPDX-License-Identifier: MIT -->
# 021-sensors-c1-slpi

- id: 021-sensors-c1-slpi
- title: Sensors — C1 image, SLPI up, ssccli, rotation
- source: audit 02:S5; device/instantnoodlep/SENSORS-M5-PLAN.md (C1)
- image: per SENSORS-M5-PLAN C1 candidate build dir
- image-sha256: at-run-time: <C1 build dir>/SHA256SUMS
- owner-present: yes (moves the phone)
- est-minutes: 30
- flash-gate: no
- unblocks: autorotation, auto brightness, proximity

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <C1 image>
ssh root@172.16.42.1 'dmesg | grep -iE "slpi|qcom,smem|smp2p" | tail -10; ls /dev/iio:device*; ssccli ... 2>/dev/null || cat /sys/bus/iio/devices/iio:device*/name' > sensors-c1.log
# owner rotates the phone; agent logs accel/gyro deltas
ssh root@172.16.42.1 'for i in 1 2 3; do cat /sys/bus/iio/devices/iio:device0/in_accel_x_raw /sys/bus/iio/devices/iio:device0/in_accel_y_raw 2>/dev/null; sleep 1; done'
```

## Expect

SLPI up in dmesg; IIO devices enumerated with names; rotation produces correct accel deltas; `ssccli` (or the plan's equivalent) reports the sensor set.

## Stop condition

SLPI crash/hang; no IIO devices; boot hang (owner Power + Volume Up).

## Rollback

RAM only: `fastboot reboot` to the installed daily.
