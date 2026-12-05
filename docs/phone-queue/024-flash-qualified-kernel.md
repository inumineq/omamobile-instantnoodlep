<!-- SPDX-License-Identifier: MIT -->
# 024-flash-qualified-kernel

- id: 024-flash-qualified-kernel
- title: Flash the qualified kernel to `boot_b` plus B5 (owner step, explicit go)
- source: audit 02:S8; docs/runbooks/DAILY-K3-RUNBOOK.md Part F; BRINGUP-M1b-PLAN §7 B5
- image: the dual-use-qualified candidate named after 017/022/023 pass
- image-sha256: at-run-time: <candidate build dir>/SHA256SUMS
- owner-present: yes (explicit go)
- est-minutes: 20
- flash-gate: yes: fastboot flash boot_b <qualified candidate image> (owner runs it personally after the explicit go)
- unblocks: dual use as the daily

## Commands

```sh
(cd <candidate-dir> && sha256sum -c SHA256SUMS)
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
# OWNER GO: the flash gate line above, exactly as written
scp tools/instantnoodlep-slot-b-mark root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-slot-b-mark'
fastboot reboot
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; hyprctl monitors'
```

## Expect

Flash OKAY; B5 exactly LBAs 1, 3, 655356, 655359 with read-back match; boots from flash to `running` with the candidate release and the dock monitor set.

## Stop condition

B5 refusal/read-back mismatch; flash error; no SSH within 2 min; regression only from flash.

## Rollback

Owner go: `fastboot flash boot_b ~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img` (c431ddb9… [V: docs/agents/state.md]), B5 again; `orig/` sectors back first if B5 misbehaves [V: DAILY-K3-RUNBOOK F5].
