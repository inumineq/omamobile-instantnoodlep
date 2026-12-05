<!-- SPDX-License-Identifier: MIT -->
# 039-flash-daily-noclk

- id: 039-flash-daily-noclk
- title: T5 — flash the new daily without `clk_ignore_unused` + B5 in the same go (owner step)
- source: audit 04:T5; PR #208 (same change); docs/runbooks/DAILY-K3-RUNBOOK.md Part F
- image: ~/android/build/k3-req23/boot-typec-noclk.img (or the rebased daily equivalent)
- image-sha256: fa1a2d09… [V: docs/agents/state.md]
- owner-present: yes (owner go)
- est-minutes: 30
- flash-gate: yes: fastboot flash boot_b ~/android/build/k3-req23/boot-typec-noclk.img (owner runs it personally after the explicit go, together with the B5 mark below)
- unblocks: PR #208, smaller distance to upstream

## Commands

```sh
(cd ~/android/build/k3-req23 && sha256sum -c SHA256SUMS)
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
# OWNER GO: the flash gate line above, exactly as written, then B5 in the same sitting
scp tools/instantnoodlep-slot-b-mark root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-slot-b-mark'
fastboot reboot
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; cat /proc/cmdline | tr " " "\n" | grep -c clk_ignore_unused'   # expect 0
```

## Expect

Flash OKAY; B5 exact-LBA change with read-back match; boots from flash; `clk_ignore_unused` absent from the live cmdline (count 0).

## Stop condition

B5 refusal/read-back mismatch; flash error; boot failure from flash; no SSH within 2 min.

## Rollback

Owner go: `fastboot flash boot_b ~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img` (c431ddb9… [V: docs/agents/state.md]) + B5 again; `orig/` sectors first if B5 misbehaves [V: DAILY-K3-RUNBOOK F5].
