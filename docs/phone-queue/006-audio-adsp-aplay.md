<!-- SPDX-License-Identifier: MIT -->
# 006-audio-adsp-aplay

- id: 006-audio-adsp-aplay
- title: Audio A2-1/A2-2 — RAM boot of the ADSP candidate, ADSP unit check, `aplay -l`; control pair from AUDIO §12 if it hangs
- source: audit 01 row 1; device/instantnoodlep/AUDIO-M5-PLAN.md §11.5 (gate G4) and §12 (hang control pair, PR #148 branch)
- image: ~/android/build/k3-daily2-adsp/ boot image (ADSP-only candidate, branch instantnoodlep-k3-daily2-adsp @ 625fc540c)
- image-sha256: at-run-time: ~/android/build/k3-daily2-adsp/SHA256SUMS
- owner-present: no (agent); owner only for a bootloader freeze
- est-minutes: 40
- flash-gate: no
- unblocks: sound card, UCM work, microphone tests, the answer to the ADSP hang

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
(cd ~/android/build/k3-daily2-adsp && sha256sum -c SHA256SUMS)
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot ~/android/build/k3-daily2-adsp/boot-*.img
ssh root@172.16.42.1 'uname -r; dmesg | grep -iE "adsp|q6core|apr"; aplay -l; ls /dev/snd/' > audio-a2.log
# control pair if it hangs: AUDIO-M5-PLAN §12 steps in the PR #148 branch, same image family
```

## Expect

Boots to USB SSH; ADSP/audio DSP comes up in dmesg; `aplay -l` lists the sound card (or a clean, explained empty list per §11.5 G4); no hang.

## Stop condition

Boot hang (control pair from AUDIO §12 applies); no SSH within 2 min; bootloader freeze → owner Power + Volume Up; audio DSP crash loop in dmesg.

## Rollback

RAM only: `fastboot reboot` back to the installed daily on `boot_b`; nothing flashed. Logs redacted before any commit.
