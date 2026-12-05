<!-- SPDX-License-Identifier: MIT -->
# 005-pr208-g2-flash-boot-b

- id: 005-pr208-g2-flash-boot-b
- title: PR #208 gate G2 — flash the no-clk_ignore_unused image to `boot_b` (owner step, explicit go) and re-mark B5
- source: PR #208 "Not done yet" (step G2 needs the owner's explicit go); audit 07:T3; docs/runbooks/DAILY-K3-RUNBOOK.md Part F
- image: ~/android/build/k3-req23/boot-typec-noclk.img
- image-sha256: fa1a2d09… [V: docs/agents/state.md; full hash in ~/android/build/k3-req23/SHA256SUMS]
- owner-present: yes
- est-minutes: 30
- flash-gate: yes: fastboot flash boot_b ~/android/build/k3-req23/boot-typec-noclk.img (run by the owner personally, after the explicit go, only after 004 passed)
- unblocks: device package 0.0.11 on `boot_b`, first of the two flags gone, distance to upstream shrinks

## Commands

```sh
# owner runs the flash personally after the explicit go; agent prepares and verifies only
(cd ~/android/build/k3-req23 && sha256sum -c SHA256SUMS)
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
# OWNER GO: the flash gate line above, exactly as written
# B5 success mark, per BRINGUP-M1b-PLAN §7 B5 / tools/instantnoodlep-slot-b-mark
scp tools/instantnoodlep-slot-b-mark root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-slot-b-mark'   # writes exactly LBAs 1, 3, 655356, 655359 (bit 54 of entry 34)
fastboot reboot
ssh root@172.16.42.1 'uname -r; systemctl is-system-running'
```

## Expect

`flash` returns OKAY; the B5 tool reports exactly LBAs 1, 3, 655356, 655359 changed and read-back sha256 equal to the manifest [V: docs/runbooks/DAILY-K3-RUNBOOK.md F5]; after `fastboot reboot` the phone boots from flash to `running` with the req23 release.

## Stop condition

The B5 tool refuses; any read-back mismatch; flash error or slot var changed; no SSH within 2 min after the flash boot.

## Rollback

Owner go for the rollback flash: `fastboot flash boot_b ~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img` (sha256 `c431ddb9…` [V: docs/agents/state.md "Rollback image"]), then B5 again — without B5 the bootloader falls back to slot A and the recovery language picker [V: docs/agents/state.md]. Write the four `orig/` sectors back the same way before any reboot if B5 itself misbehaves [V: DAILY-K3-RUNBOOK F5 rollback].
