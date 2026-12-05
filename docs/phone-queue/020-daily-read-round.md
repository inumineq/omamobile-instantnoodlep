<!-- SPDX-License-Identifier: MIT -->
# 020-daily-read-round

- id: 020-daily-read-round
- title: Read round on the daily — hw-check, DRM properties, fftest, touch and screen after s2idle
- source: audit 02:S4; tools/instantnoodlep-hw-check; POWER-BASELINE/PM-PLAN s2idle rows
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: partial: 5 min (label and tap)
- est-minutes: 20
- flash-gate: no
- unblocks: D2, the haptics doubt, the need for D1

## Commands

```sh
scp tools/instantnoodlep-hw-check root@172.16.42.1:/root/
ssh root@172.16.42.1 '/root/instantnoodlep-hw-check --out /root/hw-daily-$(date -u +%Y%m%dT%H%M%SZ).md'
ssh root@172.16.42.1 'systemctl suspend'   # owner wakes after 60 s; then:
ssh root@172.16.42.1 'hyprctl monitors; drmista... 2>/dev/null; cat /sys/class/drm/card0/device/power_state 2>/dev/null; evtest /dev/input/event2 --query ... 2>/dev/null | head -3' > after-s2idle.log
# owner taps the four corners; agent reads libinput events
ssh root@172.16.42.1 'libinput debug-events --device /dev/input/event2' &
```

## Expect

hw-check report complete with all 13 class tables; DRM properties readable; after s2idle the panel and touch still work; corner taps register (coords per DAILY-K3-RUNBOOK R3).

## Stop condition

Panel dead after s2idle; touch dead; hw-check hangs (stop it; the tool is read-only [V: POWER-BASELINE-RUNBOOK ground rules]).

## Rollback

Read-only; `systemctl reboot` if the session wedges. No flash.
