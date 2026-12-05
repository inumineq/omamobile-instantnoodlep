<!-- SPDX-License-Identifier: MIT -->
# 009-wifi-rest-r2c-r3

- id: 009-wifi-rest-r2c-r3
- title: Wi-Fi rest — R2c (OUI only), R3 live-DT, reconnect after suspend, soak note
- source: audit 01 row 4; device/instantnoodlep/WIFI-BT-M5-PLAN.md (R2c/R3, W5, WBT closure)
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no
- est-minutes: 20
- flash-gate: no
- unblocks: closes WBT (Wi-Fi/BT milestone); W5

## Commands

```sh
ssh root@172.16.42.1 'iw dev wlp1s0 info; iw phy; ethtool -i wlp1s0 2>/dev/null | head -3' > wifi-r2c.log
# OUI only: never log the full address (AGENTS.md rule 4)
ssh root@172.16.42.1 'iw dev wlp1s0 link; nmcli device wifi list | head -5; nmcli -f SSID,SIGNAL,SECURITY device wifi list | head -5'
ssh root@172.16.42.1 'systemctl suspend'   # owner/agent wakes after 60 s; then reconnect check
ssh root@172.16.42.1 'nmcli device wifi rescan; nmcli networking on; sleep 5; nmcli device show wlp1s0 | grep -E "STATE|CONNECTION"'
```

## Expect

R2c: OUI-level identity only, no full MAC in any log; R3 live-DT values match the plan; after suspend+reconnect the AP is back and `nmcli` shows connected; 24 h soak note recorded (continues without the owner [V: audit PLAN.md]).

## Stop condition

No link after suspend; board-data error; empty scan after 60 s. Do not repeat suspend more than twice before reviewing dmesg.

## Rollback

Read-only; `nmcli networking on` restores. No flash.
