<!-- SPDX-License-Identifier: MIT -->
# 018-camera-b2-b3

- id: 018-camera-b2-b3
- title: Camera bisect — b2-completion, then b2-master0, optionally b2-off; if passed: B3-completion and one RAW10 image
- source: audit 02:S2; device/instantnoodlep/CAMERA-BISECT.md (B1-B3 ladder, build dirs ~/android/build/k3-cam-b*)
- image: ~/android/build/k3-cam-b2/ then ~/android/build/k3-cam-b3/
- image-sha256: at-run-time: ~/android/build/k3-cam-b2/SHA256SUMS and ~/android/build/k3-cam-b3/SHA256SUMS
- owner-present: partial: on call for an ABL freeze
- est-minutes: 30
- flash-gate: no
- unblocks: front camera, B5, the whole camera track

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
(cd ~/android/build/k3-cam-b2 && sha256sum -c SHA256SUMS)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-cam-b2/boot-*.img
ssh root@172.16.42.1 'dmesg | grep -iE "camcc|cci" | tail; v4l2-ctl --list-devices' > b2.log
# b2-master0 and b2-off variants per CAMERA-BISECT; then B3 + one RAW10 frame
(cd ~/android/build/k3-cam-b3 && sha256sum -c SHA256SUMS)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-cam-b3/boot-*.img
ssh root@172.16.42.1 'v4l2-ctl -d /dev/video0 --stream-mmap --stream-count=1 --stream-to=/tmp/frame.raw10; ls -l /tmp/frame.raw10'
```

## Expect

Each rung boots (modules keep a probe hang from blocking boot [V: CAMERA-PLAN §9.5]); B2 binds CCI; B3 enumerates the sensor and delivers one RAW10 frame.

## Stop condition

Hang at any rung (owner on call, Power + Volume Up); no SSH within 2 min; bootloader freeze with cable in during reboot.

## Rollback

RAM only: `fastboot reboot` to the installed daily. Frame stays private (captures/ or redacted).
