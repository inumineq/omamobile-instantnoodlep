<!-- SPDX-License-Identifier: MIT -->
# 034-proc-config-parity

- id: 034-proc-config-parity
- title: T0 — read `/proc/config.gz` and `uname -r`, compare with the artifact
- source: audit 04:T0; DAILY-K3-PLAN §6 fixed values
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no (agent, read-only)
- est-minutes: 2
- flash-gate: no
- unblocks: A1 rests on [V] instead of [I]

## Commands

```sh
ssh root@172.16.42.1 'uname -r; zcat /proc/config.gz > /tmp/running.config; sha256sum /tmp/running.config' > t0.log
# on the laptop: compare with the artifact's .config (kernel.release + config hash per DAILY-K3-PLAN §6)
diff <(ssh root@172.16.42.1 'zcat /proc/config.gz' | sort) <(sort ~/android/build/k3-daily2-qce-gmu-typec/.config) > t0.diff || true
```

## Expect

`uname -r` equals the artifact release; the sorted running config equals the artifact `.config` (diff empty or explained).

## Stop condition

Mismatch beyond explained lines — record and stop; do not change anything on the phone.

## Rollback

Read-only; remove /tmp/running.config on the phone. No flash.
