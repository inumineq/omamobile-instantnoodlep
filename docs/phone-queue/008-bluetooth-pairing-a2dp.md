<!-- SPDX-License-Identifier: MIT -->
# 008-bluetooth-pairing-a2dp

- id: 008-bluetooth-pairing-a2dp
- title: Bluetooth after cold start — helper, pairing, A2DP to a headset
- source: audit 01 row 3; WIFI-BT-M5-PLAN (BT section); state.md BT address helper
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (pairing)
- est-minutes: 20
- flash-gate: no
- unblocks: issue #160; first audio without ADSP

## Commands

```sh
ssh root@172.16.42.1 'systemctl restart bluetooth; sleep 2; bluetoothctl power on; btmgmt --index 0 info | head -5'
ssh root@172.16.42.1 'bluetoothctl --timeout 15 scan on | grep -c Device'
# owner pairs the headset on screen; agent records only counts
ssh root@172.16.42.1 'bluetoothctl devices; bluetoothctl info <mac-of-test-headset> | grep -E "Paired|Connected"' > bt-pair.log
```

## Expect

hci0 up after cold start (`QCA setup on UART is completed` in dmesg [V: DAILY-K3-RUNBOOK R6]); scan sees devices > 0; the test headset pairs and connects (A2DP sink appears in `pactl list sinks` if audio is up).

## Stop condition

hci0 missing or firmware error; index does not return after power on; pairing loop. Owner: Power + Volume Up if the UI hangs.

## Rollback

Read-only apart from the pairing record in `/var/lib/bluetooth` (normal system state); `bluetoothctl remove <headset>` unpairs. No flash.
