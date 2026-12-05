<!-- SPDX-License-Identifier: MIT -->
# 016-flash-boot-b-audio-bt

- id: 016-flash-boot-b-audio-bt
- title: Flash the audio+BT kernel to `boot_b`, then B5 (owner step, explicit go)
- source: audit 01 row 11; docs/runbooks/DAILY-K3-RUNBOOK.md Part F; BRINGUP-M1b-PLAN §7 B5
- image: the qualified audio/BT candidate image (named by AUDIO-M5-PLAN after 006-011 pass)
- image-sha256: at-run-time: <candidate build dir>/SHA256SUMS
- owner-present: yes (go)
- est-minutes: 20
- flash-gate: yes: fastboot flash boot_b <qualified audio-BT image> (owner runs it personally after the explicit go)
- unblocks: audio and Bluetooth as the daily

## Commands

```sh
(cd <candidate-dir> && sha256sum -c SHA256SUMS)
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
# OWNER GO: the flash gate line above, exactly as written
scp tools/instantnoodlep-slot-b-mark root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-slot-b-mark'
fastboot reboot
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; aplay -l | head -3; bluetoothctl show | head -3'
```

## Expect

Flash OKAY; B5 changes exactly LBAs 1, 3, 655356, 655359 with read-back match [V: DAILY-K3-RUNBOOK F5]; boots from flash to `running`; audio and BT present on the flashed kernel.

## Stop condition

B5 refuses or read-back mismatch; flash error; no SSH within 2 min after flash boot; regression only seen from flash.

## Rollback

Owner go: `fastboot flash boot_b ~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img` (sha256 `c431ddb9…` [V: docs/agents/state.md]), then B5 again; write back the four `orig/` sectors first if B5 misbehaves [V: DAILY-K3-RUNBOOK F5 rollback].
