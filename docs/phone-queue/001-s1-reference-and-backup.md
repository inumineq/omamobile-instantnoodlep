<!-- SPDX-License-Identifier: MIT -->
# 001-s1-reference-and-backup

- id: 001-s1-reference-and-backup
- title: S1 reference and backup — package/security census, running config, rootfs copy, trial unpack
- source: audit PLAN.md §Telefonsessioner S1; audit 05:T1-T2 (census and backup rows)
- image: none (runs on the installed daily on `boot_b`: ~/android/build/k3-daily2-qce-gmu-typec/boot-daily2-qce-gmu-typec.img)
- image-sha256: ce752094… [V: docs/agents/state.md "The phone right now"]
- owner-present: partial: connects/disconnects the USB cable on request
- est-minutes: 60
- flash-gate: no
- unblocks: a reproducible baseline (package and security census, running config, rootfs copy) for every later comparison

## Commands

```sh
# slot pre-check, read-only (expect b / yes / no — see 004 for the full set)
ssh root@172.16.42.1 'true'   # phone reachable over USB SSH at 172.16.42.1
adb shell 'uname -r'          # expect the daily2 release string
# census, read-only, per audit 05:T1 and tools/instantnoodlep-hw-check
scp tools/instantnoodlep-hw-check root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-hw-check --out /root/hw-census-$(date -u +%Y%m%dT%H%M%SZ).md'
ssh root@172.16.42.1 'pacman -Q | sort; pacman -Qkk; systemctl --failed; systemctl list-units --state=running; lsmod; ls -l /lib/firmware' > census.txt
# running config
ssh root@172.16.42.1 'sysctl -a; cat /proc/cmdline; ufw status' > running-config.txt
# rootfs backup over USB-SSH with sha256, per audit 05:T2
ssh root@172.16.42.1 'tar --zstd -cf - --one-file-system --exclude=/proc --exclude=/sys --exclude=/dev --exclude=/run /' \
  | cat > ~/android/build/backup/rootfs-$(date -u +%Y%m%dT%H%M%SZ).tar.zst
sha256sum ~/android/build/backup/rootfs-*.tar.zst | tee ~/android/build/backup/rootfs-*.sha256
# trial unpack into scratch, never over /
mkdir -p /tmp/unpack-trial && tar --zstd -tf ~/android/build/backup/rootfs-*.tar.zst | head -50
tar --zstd -xf ~/android/build/backup/rootfs-*.tar.zst -C /tmp/unpack-trial
```

## Expect

hw-check report file written on the phone; `census.txt` and `running-config.txt` complete on the laptop; one `rootfs-*.tar.zst` plus its `.sha256` in `~/android/build/backup/`; the trial unpack lists the root tree; `uname -r` equals the daily2 typec release.

## Stop condition

Phone unreachable over SSH for 2 min; bootloader freeze with the cable in during a reboot [V: docs/agents/state.md — cold-reboot to the bootloader first]; any hash mismatch; the tar listing shows a path outside the rootfs; the phone hangs (owner: Power + Volume Up [V: PR #209]).

## Rollback

Read-only session: nothing on the phone is changed. Remove `/root/hw-census-*.md`, `/root/instantnoodlep-hw-check` and `/tmp/unpack-trial` from the phone afterwards; keep the backup and its sha256 on the laptop. No flash, no slot change, no rollback image needed.
