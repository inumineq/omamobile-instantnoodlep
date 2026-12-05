<!-- SPDX-License-Identifier: MIT -->
# Promote the Dell-qualified daily kernel on slot B

class: write
source: [V] device/instantnoodlep/DUAL-USE-PLAN.md:195, device/instantnoodlep/BRINGUP-M1b-PLAN.md:221
owner-action: [I] The owner handles bootloader menu and cable actions, including starting the flashed daily to reach SSH for B5 and subsequent Dell checks.
preflight: [I] Wait for DUAL-USE Gate 3 RAM qualification. Stage those exact tested bytes at /var/tmp/phone-queue/qualified-dell.img and the current daily recovery image at /var/tmp/phone-queue/known-good-daily.img. Verify both hashes and slot B using F1 in the daily runbook.

## Step flash-boot-b

### Commands

```sh
fastboot flash boot_b /var/tmp/phone-queue/qualified-dell.img
```

### Expect

> [I] Sending boot_b and Writing boot_b each return OKAY.

### Stop

> [I] Stop before rebooting on any FAILED or unconfirmed write status. Confirm slot B can still boot before starting the candidate once for B5.

### Rollback

> [I] Stay in the bootloader. Prepare a separate recovery gate for /var/tmp/phone-queue/known-good-daily.img and a following B5 gate for that install. Use the recovery path in DUAL-USE Gate 7.

## Step b5

### Commands

```sh
ssh root@172.16.42.1 'set -e; trap "blockdev --setro /dev/sde" EXIT; blockdev --setrw /dev/sde; for l in 1 3 655356 655359; do dd if=/tmp/b5/sde-lba$l.bin of=/dev/sde bs=4096 seek=$l count=1 conv=notrunc,fsync oflag=direct; done; blockdev --setro /dev/sde; trap - EXIT'
```

### Expect

> [I] Before requesting this gate, take fresh GPT reads from the newly booted candidate and prepare the sectors and original-sector manifest per BRINGUP-M1b B5. Stage and checksum only the four new sectors at /tmp/b5 on the phone.
> [I] All four writes complete. Verify each read-back SHA-256 against the manifest and confirm that sde is read-only again before reboot.

```sh
ssh root@172.16.42.1 'set -eo pipefail; for l in 1 3 655356 655359; do dd if=/dev/sde bs=4096 skip=$l count=1 iflag=direct | sha256sum; done'
ssh root@172.16.42.1 'blockdev --getro /dev/sde'
```

> [I] After the read-back and read-only checks pass, enter the bootloader. Confirm active slot b, successful yes and unbootable no before returning to daily. Keep the raw output private.

```sh
fastboot getvar all
```

### Stop

> [I] Stop on preparation refusal, unexpected candidate release, sector or read-back mismatch, any command error, or failure to restore read-only mode. Avoid reboot on a GPT mismatch.

### Rollback

> [I] Before reboot, prepare a separate B5 rollback gate using the four original sectors from the same private capture and verify each read-back per BRINGUP-M1b B5. If the owner needs to reinstall the known-good image, that recovery flash also needs a subsequent separate B5 gate.
