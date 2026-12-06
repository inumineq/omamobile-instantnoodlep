<!-- SPDX-License-Identifier: MIT -->
# RAM boot the ADSP-only audio candidate

class: ram-boot
source: [V] device/instantnoodlep/AUDIO-M5-PLAN.md:510
preflight: [I] Stage the G1 package at /var/tmp/phone-queue/boot-daily2-adsp.img. Match its manifest SHA-256 and expected release. Use the existing bootloader connection to the single attached phone and check slot flags before boot.

## Step slot-preflight

### Commands

```sh
fastboot getvar current-slot
fastboot getvar slot-successful:b
fastboot getvar slot-unbootable:b
```

### Expect

> [I] Current slot b, successful yes and unbootable no.

### Stop

> [I] Stop on any missing or unexpected answer.

### Rollback

> [I] Leave the phone in the bootloader for the coordinator to recover under the bench runbook.

## Step boot-adsp

### Commands

```sh
fastboot boot /var/tmp/phone-queue/boot-daily2-adsp.img
ssh root@172.16.42.1 'uname -r'
```

### Expect

> [I] Booting OKAY and SSH within two minutes with release 7.3.0-rc6-instantnoodlep-k3-daily2-adsp. This is the headless boot subset of G1.

### Stop

> [I] Stop on refusal, freeze, missing SSH at two minutes, or a release mismatch. Record a freeze as invalid.

### Rollback

> [I] Follow the bench runbook to return to the installed daily. If unresponsive, the owner handles the Power and Volume Up recovery from G1. Cold-reboot to the bootloader before another RAM attempt after a refusal.
