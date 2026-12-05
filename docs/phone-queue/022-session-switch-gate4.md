<!-- SPDX-License-Identifier: MIT -->
# 022-session-switch-gate4

- id: 022-session-switch-gate4
- title: Session-switch gate 4 — reconcile and Settings, dock/undock, locked and unlocked
- source: audit 02:S6; DUAL-USE-PLAN gate 4; DOCK-DESKTOP-PLAN
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (Dell, keyboard, mouse, screen interactions)
- est-minutes: 45
- flash-gate: no
- unblocks: the dual-use set from the user's side

## Commands

```sh
# owner docks (Dell + keyboard + mouse), works locked and unlocked, undocks
ssh root@172.16.42.1 'hyprctl monitors; loginctl list-sessions; loginctl show-session <id> -p Type -p State' > dock-gate4.log
ssh root@172.16.42.1 'omarchy-restart-shell'   # owner-attended shell restart per runbook
ssh root@172.16.42.1 'hyprctl monitors; systemctl --user is-active omamobile-instantnoodlep-scaling.service; omamobile-settings --check' > gate4-after.log
```

## Expect

Monitor set switches docked/undocked per DOCK-DESKTOP-PLAN; session reconcile clean; Settings opens on the Dell; scaling service active; no shell crash after restart.

## Stop condition

Shell crash on dock/undock (the 0.2.133-1.2 launcher regression class [V: state.md]); session stuck; owner Power + Volume Up if hung.

## Rollback

Read-only apart from the shell restart (normal operation); undock returns to phone-only. No flash.
