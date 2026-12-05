<!-- SPDX-License-Identifier: MIT -->
# 010-first-speaker-tone

- id: 010-first-speaker-tone
- title: First speaker tone (A4 kernel in RAM), one speaker at a time, low level
- source: audit 01 row 5; AUDIO-M5-PLAN §9/§10 (A4), §3.4 speaker-vendor decision; owner question D7 (first tone vs protection)
- image: per AUDIO-M5-PLAN A4 candidate (k3-daily2-adsp family with the A4 codec wiring)
- image-sha256: at-run-time: ~/android/build/k3-daily2-adsp/SHA256SUMS (or the A4 build dir named in AUDIO-M5-PLAN)
- owner-present: yes
- est-minutes: 40
- flash-gate: no
- unblocks: speaker, earpiece, UCM verification

## Commands

```sh
fastboot getvar current-slot; fastboot getvar slot-successful:b
ssh root@172.16.42.1 'systemctl reboot --reboot-argument=bootloader'
fastboot boot <A4 image>
ssh root@172.16.42.1 'aplay -l; aplay -D <ucm-device> /usr/share/sounds/alsa/Front_Center.wav'   # one short tone, lowest volume
```

## Expect

`aplay -l` lists the card; one audible tone from the selected speaker only, at the lowest mixer level; no oops, no amp fault in dmesg.

## Stop condition

Amp fault/error in dmesg; hang; no resume path. Owner: Power + Volume Up. Stop before any higher volume — the speaker-protection decision D7 is still open [I: audit 01 question 4].

## Rollback

RAM only: `fastboot reboot` to the installed daily. Volume state resets with the reboot.
