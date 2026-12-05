<!-- SPDX-License-Identifier: MIT -->
# 041-rootfs-backup-tar

- id: 041-rootfs-backup-tar
- title: T2 — backup: tar of the root over USB-SSH to omabook with sha256 and trial unpack
- source: audit 05:T2; PLAN.md §S1 (same session block as 001)
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no
- est-minutes: 55
- flash-gate: no
- unblocks: risk 1; prerequisite for encryption and any `userdata` write

## Commands

```sh
ssh root@172.16.42.1 'tar --zstd -cf - --one-file-system --exclude=/proc --exclude=/sys --exclude=/dev --exclude=/run /' \
  | cat > ~/android/build/backup/rootfs-$(date -u +%Y%m%dT%H%M%SZ).tar.zst
sha256sum ~/android/build/backup/rootfs-*.tar.zst | tee ~/android/build/backup/rootfs-*.sha256
mkdir -p /tmp/unpack-trial && tar --zstd -xf ~/android/build/backup/rootfs-*.tar.zst -C /tmp/unpack-trial && ls /tmp/unpack-trial
```

## Expect

One tar.zst plus its sha256 on the laptop; trial unpack lists the root tree without errors.

## Stop condition

Transfer stalls > 10 min (retry once); tar lists a path outside the rootfs (abort, record); disk full on the laptop.

## Rollback

Read-only on the phone; delete the partial archive on the laptop and retry. No flash.
