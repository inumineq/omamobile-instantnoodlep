<!-- SPDX-License-Identifier: MIT -->
# 015-call-to-test-contact

- id: 015-call-to-test-contact
- title: First outgoing call to the agreed test contact (owner's network)
- source: audit 01 row 10; PLAN.md §S7-S8
- image: none (installed daily on `boot_b` with the qualified audio/modem path from 006-013)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (owns the call and the test contact)
- est-minutes: 30
- flash-gate: no
- unblocks: the call/no-go decision, emergency-call criteria

## Commands

```sh
ssh root@172.16.42.1 'mmcli -m any; mmcli -m any --voice-list-calls'
# owner places the call from the dialer UI; agent records only call state and audio routing
ssh root@172.16.42.1 'mmcli -m any --voice-list-calls; pactl list sources short; pactl list sinks short' > call.log
```

## Expect

Call connects (outgoing leg registered in `mmcli --voice-list-calls`); two-way audio if the audio chain from 010/011 is up; call state transitions clean.

## Stop condition

No registration, call drops immediately, no audio path, or modem crash — stop and record; do not retry more than once without reviewing logs.

## Rollback

Hang up; read-only otherwise; no flash.
