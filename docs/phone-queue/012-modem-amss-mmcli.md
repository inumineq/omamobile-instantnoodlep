<!-- SPDX-License-Identifier: MIT -->
# 012-modem-amss-mmcli

- id: 012-modem-amss-mmcli
- title: Modem up to AMSS with M4/M6, `mmcli -L`, no SIM
- source: audit 01 row 7; MODEM-M5-PLAN (M4/M6); MODEM-M5-DELTA gates after G
- image: ~/android/build/k3-slim-modem-ram/boot-slim-modem.img
- image-sha256: ea68defc1973583be8724ea1c4cd40414b2135507670ecf1880a784ab424beb2 [V: MODEM-M5-DELTA §6.2]
- owner-present: no (owner's go already given for this RAM test per audit 01 row 7)
- est-minutes: 50
- flash-gate: no
- unblocks: the SIM session (013), GNSS (014), SMS/data/VoLTE answers

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-slim-modem-ram/boot-slim-modem.img
ssh root@172.16.42.1 'dmesg | grep -iE "mhi|ipa|wwan" | tail -30; mmcli -L; mmcli --scan-modems' > modem-amss.log
```

## Expect

Modem reaches AMSS/mission mode; `mmcli -L` lists the modem with its ports (no SIM → no registration, expected); no crash loop.

## Stop condition

Modem crash loop or sync dump; `mmcli -L` empty after 60 s; IOMMU faults. Owner Power + Volume Up on hang.

## Rollback

RAM only: `fastboot reboot` to the installed daily; no SIM inserted, no NV access.
