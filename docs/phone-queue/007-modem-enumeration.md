<!-- SPDX-License-Identifier: MIT -->
# 007-modem-enumeration

- id: 007-modem-enumeration
- title: Modem enumeration (gates E-G) on the M5 image, no private state: link, MSI, Sahara hello, requested image ids
- source: audit 01 row 2; device/instantnoodlep/MODEM-M5-DELTA.md gates E/F/G (§6.2, table at line ~331)
- image: ~/android/build/k3-slim-modem-ram/boot-slim-modem.img
- image-sha256: ea68defc1973583be8724ea1c4cd40414b2135507670ecf1880a784ab424beb2 [V: MODEM-M5-DELTA §6.2 RAM image row]
- owner-present: partial: short — SIM out (owner removes the SIM before the session)
- est-minutes: 30
- flash-gate: no
- unblocks: gate A facts on real hardware; the requirements list for M4; the SIM session (013) and GNSS (014)

## Commands

```sh
# gate E: slot state, read-only
fastboot getvar current-slot; fastboot getvar slot-successful:b; fastboot getvar slot-unbootable:b
# gate F: one RAM boot, one owner go
fastboot boot ~/android/build/k3-slim-modem-ram/boot-slim-modem.img
# gate G: read-only enumeration block from MODEM-M5-DELTA (link, MSI, Sahara hello, image-id requests)
ssh root@172.16.42.1 'lspci -nn | grep -i 17cb; dmesg | grep -iE "mhi|sdx55|sahara|modem"; ls /devipa /dev/wwan* 2>/dev/null; mmcli -L 2>/dev/null' > modem-enum.log
```

## Expect

Slot B active/successful/bootable; boots once to USB SSH; `17cb:0306` present; reviewed flashless profile; AMSS/mission mode; IPCR/QRTR; HWIP netdev and WWAN control nodes; the modem's requested image-id list logged (ids only, no NV content).

## Stop condition

Wrong profile, firmware failure, SBL stall, IOMMU/MSI errors, sync dump or modem reset loop [V: MODEM-M5-DELTA gate G stop]; refusal or lost USB on the RAM boot (owner cold-reboots to bootloader after a refusal, no repeated attempts, no slot writes [V: gate F rollback]). Private EFS/NV/DDR is never read — the loader rejects private mode, risk assessed low [I: audit 01 row 2].

## Rollback

RAM only: `fastboot reboot` to the installed daily; no slot writes, no NV access. Private logs stay in `captures/`.
