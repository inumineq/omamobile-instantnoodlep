<!-- SPDX-License-Identifier: MIT -->
# 025-overnight-part-b

- id: 025-overnight-part-b
- title: Overnight measurement — Part B, sleep current 30 + 120 min, screen on at three brightness levels
- source: audit 03:S1; tools/instantnoodlep-power-baseline; docs/runbooks/POWER-BASELINE-RUNBOOK.md Parts B/C
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: partial: cable out and in only
- est-minutes: 5
- flash-gate: no
- unblocks: day battery life, whether cxsd is needed, all PPP §2 targets (runs 4 h unattended after the 5-min setup)

## Commands

```sh
scp tools/instantnoodlep-power-baseline root@172.16.42.1:/root/
ssh root@172.16.42.1 'tmux new -s power -d'
ssh root@172.16.42.1 'tmux send -t power "cd /root && ./instantnoodlep-power-baseline --part all --out /root/power-$(date -u +%Y%m%dT%H%M%SZ).md" Enter'
# owner unplugs the cable; SSH stays over Wi-Fi per the runbook if UFW allows, else USB-SSH observer is not acceptable for suspend (PM-PLAN note)
ssh root@172.16.42.1 'for d in /sys/class/power_supply/*; do echo "$d online=$(cat $d/online 2>/dev/null)"; done'
# screen-on samples at three brightness levels, owner sets them on screen
```

## Expect

Report file with Parts A/B/C; Part B ends with `median current: ... mA` and `all samples Discharging: yes` (or a labeled WARNING); the 30+120 min sleep-current numbers; three brightness-level screen-on currents.

## Stop condition

Any supply `online=1` after unplug (label the result, do not quote it as the floor [V: POWER-BASELINE-RUNBOOK Phase 2]); phone needed back → Ctrl-C in tmux; reboot → rerun Phase 3, nothing was changed.

## Rollback

Read-only; the tool never writes sysfs/debugfs and never requests suspend [V: POWER-BASELINE-RUNBOOK header]. Detach tmux; keep the report (redacted before any commit).
