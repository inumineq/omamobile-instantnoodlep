<!-- SPDX-License-Identifier: MIT -->
# 032-s2idle-r5b-r6

- id: 032-s2idle-r5b-r6
- title: s2idle R5b, R6 and 20 of 20 per wake source
- source: audit 03:S9; PM-PLAN §3.1 wake-source switches, §4.3 G2/G3 pattern; PLAN.md §Søvn og vækning
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (keys)
- est-minutes: 45
- flash-gate: no
- unblocks: auto-sleep (package 5)

## Commands

```sh
ssh root@172.16.42.1 'cat /sys/power/mem_sleep; cat /sys/power/wakeup_count; cat /sys/kernel/debug/qcom_stats/*/count 2>/dev/null'
# per qualified wake source: suspend, wake, 20 of 20
ssh root@172.16.42.1 'for i in $(seq 1 20); do systemctl suspend; sleep 35; done' &   # owner presses Power each cycle
ssh root@172.16.42.1 'cat /sys/power/wakeup_count; dmesg | grep -iE "suspend|resume|wake" | tail -40' > s2idle-20.log
```

## Expect

`s2idle` selected; suspend success increments each cycle; 20/20 wakes by the intended source; no oops, no wake storm; `cxsd`/`aosd` counts recorded (currently 0 [V: PM-PLAN §4.4]).

## Stop condition

Any cycle without resume in 60 s → owner Power + Volume Up, review logs before repeating [V: PM-PLAN G2 stop]; wake storm (repeated dark resumes, growing wake counts) → disable auto-suspend for the session [V: PM-PLAN G5 rollback].

## Rollback

Read-only; `systemctl reboot` if wedged. No flash.
