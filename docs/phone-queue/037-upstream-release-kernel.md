<!-- SPDX-License-Identifier: MIT -->
# 037-upstream-release-kernel

- id: 037-upstream-release-kernel
- title: T3 — upstream's release kernel from RAM, if A10 says it fits
- source: audit 04:T3; audit 04 A10 (config comparison); upstream releases (U/docs/RELEASES.md)
- image: upstream linux-omamobile release boot image for instantnoodlep if published, else the closest omamobile release image
- image-sha256: at-run-time: <download dir>/SHA256SUMS (upstream-published hash)
- owner-present: yes (agent runs)
- est-minutes: 20
- flash-gate: no
- unblocks: milestone 4: can upstream take the port without our own kernels

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
sha256sum <upstream release image>; sha256sum -c <its published SHA256SUMS>   # verify against the published hash, never trust the download
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <upstream image>
ssh root@172.16.42.1 'uname -r; systemctl is-system-running; hyprctl monitors; nmcli device status' > upstream-boot.log
```

## Expect

Boots (or fails in a way A10 predicted); `uname -r` = upstream release; the feature delta vs our daily recorded.

## Stop condition

No SSH within 2 min; hang; any slot var changed (stop, record, ask the owner — per DAILY-K3-RUNBOOK R9 stop).

## Rollback

RAM only: `fastboot reboot` to the installed daily.
