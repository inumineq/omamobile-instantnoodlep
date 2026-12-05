<!-- SPDX-License-Identifier: MIT -->
# 036-toolchain-matrix

- id: 036-toolchain-matrix
- title: T2 — toolchain matrix: same commit, three compilers, three RAM boots
- source: audit 04:T2; audit 07 A17 (locked toolchain, clang/LLD 23.1.3); learning 2026-11-18 clang 23
- image: one commit built with three compilers (clang 23.1.3 omabook, clang 23.1.6 MBP, clang 19 docker)
- image-sha256: at-run-time: each build dir's SHA256SUMS
- owner-present: yes (agent runs)
- est-minutes: 45
- flash-gate: no
- unblocks: issue #180 and upstream's compiler choice

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
for img in <clang2313 img> <clang2316 img> <clang19 img>; do
  (cd $(dirname $img) && sha256sum -c SHA256SUMS)
  ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
  fastboot boot "$img"
  ssh root@172.16.42.1 'uname -r; systemctl is-system-running; dmesg | tail -5' > "$(basename $img).log"
done
```

## Expect

Each of the three boots reaches `running` (or the freeze is reproduced identically [V: MBP clang 19 froze on the splash — learning 2026-11-18]); `image_size` and boot behavior recorded per compiler.

## Stop condition

A boot hangs > 2 min without SSH (owner Power + Volume Up, then next compiler); ABL freeze with cable in during reboot.

## Rollback

RAM only: `fastboot reboot` to the installed daily.
