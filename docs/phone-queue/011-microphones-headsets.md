<!-- SPDX-License-Identifier: MIT -->
# 011-microphones-headsets

- id: 011-microphones-headsets
- title: Microphones, earpiece, USB-C headset
- source: audit 01 row 6; AUDIO-M5-PLAN §9 (rest of the mic chain)
- image: none (installed daily) after 010 passes, else the same A4 RAM image
- image-sha256: ce752094… [V: docs/agents/state.md] (daily) — RAM image at-run-time if 010 failed
- owner-present: yes
- est-minutes: 30
- flash-gate: no
- unblocks: the rest of AUDIO §9 (call audio path)

## Commands

```sh
ssh root@172.16.42.1 'arecord -l; pactl list sources short'
ssh root@172.16.42.1 'arecord -D hw:0,0 -f S16_LE -r 48000 -d 3 mic-test.wav && aplay mic-test.wav'   # record/playback loopback check
# USB-C headset: plug in, owner confirms enumeration on screen
ssh root@172.16.42.1 'aplay -l | grep -i usb; pactl list sinks short | grep -i usb'
```

## Expect

Capture devices listed; the 3 s recording plays back; USB-C headset enumerates as an ALSA card and a PulseAudio/PipeWire sink.

## Stop condition

No capture device; USB-C headset not enumerated after replug; any hang (owner Power + Volume Up).

## Rollback

Read-only; delete `mic-test.wav` from the phone. No flash.
