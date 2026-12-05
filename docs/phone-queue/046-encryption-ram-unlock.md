<!-- SPDX-License-Identifier: MIT -->
# 046-encryption-ram-unlock

- id: 046-encryption-ram-unlock
- title: T7 — encryption: RAM boot of the initramfs with USB unlock against a loop image, no write to `userdata`
- source: audit 05:T7; ENCRYPTION-PLAN; tests/instantnoodlep-cryptroot-qemu; audit 05 A14
- image: the encryption candidate initramfs/boot image (loop-image based, `userdata` untouched)
- image-sha256: at-run-time: <enc build dir>/SHA256SUMS
- owner-present: yes
- est-minutes: 45
- flash-gate: no
- unblocks: audit 05 row 16, after A14 and T2 (041)

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
(cd <enc build dir> && sha256sum -c SHA256SUMS)
# laptop: create the loop image (on the laptop, never on the phone's userdata)
dd if=/dev/zero of=/tmp/enc-loop.img bs=1M count=64; mkfs.ext4 /tmp/enc-loop.img; cryptsetup luksFormat /tmp/enc-loop.img --key-file <(head -c 32 /dev/urandom)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <enc candidate image>
# owner types the unlock passphrase on the phone's screen/keyboard for the loop image over USB mass storage or the debug shell
ssh root@172.16.42.1 'dmesg | grep -iE "crypt|dm-|luks" | tail -10; ls /dev/mapper/' > enc-unlock.log
```

## Expect

Initramfs asks for the passphrase; unlock succeeds against the loop image; `/dev/mapper/` shows the opened volume; `userdata` untouched (slot vars unchanged, no writes — the test target is the loop image).

## Stop condition

Unlock fails twice (stop; do not brute force); boot hang; any write to a real partition (stop immediately, record — that would violate AGENTS.md rule 3).

## Rollback

RAM only: `fastboot reboot` to the installed daily; the loop image lives on the laptop (/tmp) and is deleted there. No flash, no `userdata` write.
