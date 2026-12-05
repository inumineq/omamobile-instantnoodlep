<!-- SPDX-License-Identifier: MIT -->
# 040-package-census-ssh

- id: 040-package-census-ssh
- title: T1 — read-only census over SSH: packages, `pacman -Qkk`, unowned files, units, modules, firmware names, storage rule, `/dev/sda` mask
- source: audit 05:T1; audit 05 A17 + #181 block
- image: none (installed daily on `boot_b`, phone on and cabled)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no
- est-minutes: 20
- flash-gate: no
- unblocks: audit 05 rows 4, 6, 19, 20; A2, A11; decides risks 2 and 4

## Commands

```sh
ssh root@172.16.42.1 'pacman -Q | sort; pacman -Qkk 2>&1; pacman -Qm; systemctl list-unit-files --state=enabled; lsmod; ls -l /lib/firmware | head -30; lsblk; test ! -e /dev/sda && echo "no /dev/sda"' > census-05t1.log
ssh root@172.16.42.1 'cat /etc/fstab; cat /proc/cmdline; findmnt -no OPTIONS /; ls /etc/mkinitcpio.conf >/dev/null && grep -E "^MODULES|^HOOKS" /etc/mkinitcpio.conf' >> census-05t1.log
```

## Expect

Complete census: package list, verify output, foreign packages, enabled units, modules, firmware names, block layout, the `/dev/sda` mask present, root mount options.

## Stop condition

Phone unreachable; any command hangs (skip it, record). Nothing is written on the phone.

## Rollback

Read-only; no rollback needed.
