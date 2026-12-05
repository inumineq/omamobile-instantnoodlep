<!-- SPDX-License-Identifier: MIT -->
# 042-first-pkg-from-main

- id: 042-first-pkg-from-main
- title: T3 — first package built from `main` via the signed repo: key in, repo section, device package as `pacman -S`, reboot, rerun of T1
- source: audit 05:T3; LOCAL-REPO-PLAN; MORNING-PKG-RUNBOOK (P0-P4, V1-V5, R1-R4); audit 07 T3 note (#208 G1/G2 can use the same package)
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (go for each transaction)
- est-minutes: 30
- flash-gate: no
- unblocks: no more loose files; the signed-repo path for every later package

## Commands

```sh
# owner: install the signing key and add the repo section per LOCAL-REPO-PLAN (owner go per transaction)
scp <signed .pkg.tar.zst + SHA256SUMS> root@172.16.42.1:/root/
ssh root@172.16.42.1 'sha256sum -c /root/<pkg>.SHA256SUMS && pacman -U /root/<pkg>.pkg.tar.zst'   # owner watches the transaction
ssh root@172.16.42.1 'systemctl reboot'
ssh root@172.16.42.1 'pacman -Q omamobile-device-instantnoodlep; pacman -Qkk | head; rerun of 040 census' > after-pkg.log
```

## Expect

`pacman -S`/`-U` of the signed package succeeds with hash check; after reboot the package version matches `main`; the T1 census rerun shows no new unowned files.

## Stop condition

Signature/hash mismatch (stop, do not substitute [V: MORNING-PKG-RUNBOOK R1 stop]); dependency damage (restore from /var/cache/pacman/pkg by hand per LOCAL-REPO-PLAN §4.5).

## Rollback

`pacman -U` of the exact previous archives captured in P0.2 (MORNING-PKG-RUNBOOK R1), or `pacman -R` for packages not installed before (R2); `pacman -Dk` check (R4). All owner-approved per the runbook.
