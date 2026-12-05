<!-- SPDX-License-Identifier: MIT -->
# 003-s3-camera-in-ram

- id: 003-s3-camera-in-ram
- title: S3 camera in RAM — control boot, B2, B3, then B3 with only Nura 0170; CCI bind log, sensor id, one RAW10 frame
- source: audit PLAN.md §Telefonsessioner S3; device/instantnoodlep/CAMERA-BISECT.md B1-B3; audit 02:S2
- image: per CAMERA-BISECT.md: ~/android/build/k3-cam-b2/ and ~/android/build/k3-cam-b3/ (B2 = CAMCC+CCI, IMX471 client off; B3 = full front path)
- image-sha256: at-run-time: ~/android/build/k3-cam-b2/SHA256SUMS and ~/android/build/k3-cam-b3/SHA256SUMS
- owner-present: partial: on call for a bootloader freeze
- est-minutes: 30
- flash-gate: no
- unblocks: decides whether patch 0170 changes B3, whether 0169 must be investigated, and the whole camera track (front camera, B5, camera milestone)

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
(cd ~/android/build/k3-cam-b2 && sha256sum -c SHA256SUMS)
(cd ~/android/build/k3-cam-b3 && sha256sum -c SHA256SUMS)
# control boot (installed daily), then B2, then B3; stop at a B2 hang before the first transfer
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-cam-b2/boot-*.img
ssh root@172.16.42.1 'dmesg | grep -iE "camcc|cci|imx471"; echo ---; cat /sys/kernel/debug/*/dmesg 2>/dev/null | tail -5' > b2-cci.log
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-cam-b3/boot-*.img
# B3 with only Nura 0170: boot the same B3 image with the 0170 patch cherry-picked (CAMERA-BISECT §B3 delta)
ssh root@172.16.42.1 'v4l2-ctl --list-devices; v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=1 --stream-to=frame.raw10'  # one RAW10 frame to RAM
```

## Expect

Each image boots to USB SSH; B2 logs CCI bind without the sensor client; B3 logs the IMX471 sensor id; one RAW10 frame lands in the phone's /tmp (pulled to the laptop, kept out of git); `dmesg` shows no camera-stack hang.

## Stop condition

Hang in B2 before the first transfer — stop there [V: audit PLAN.md S3]; bootloader freeze (owner Power + Volume Up); no SSH within 2 min; sensor probe hangs (camera stack is modules, so boot itself must not hang [V: CAMERA-PLAN §9.5]).

## Rollback

RAM only: `fastboot reboot` back to the installed daily; no flash, no slot writes. Frames and logs stay in `captures/` (private) or are redacted before any commit.
