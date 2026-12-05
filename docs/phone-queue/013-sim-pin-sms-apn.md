<!-- SPDX-License-Identifier: MIT -->
# 013-sim-pin-sms-apn

- id: 013-sim-pin-sms-apn
- title: SIM in — PIN, registration, SMS, APN and ping, read IMS services
- source: audit 01 row 8; PLAN.md §S7; MODEM-M5-PLAN IMS rows
- image: none (installed daily on `boot_b`, or the qualified modem RAM image if 012 failed on daily)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: yes (inserts the physical SIM, owns the test contact)
- est-minutes: 45
- flash-gate: no
- unblocks: SMS, data, the VoLTE answer, go/no-go for real calls (015)

## Commands

```sh
# owner inserts the SIM first
ssh root@172.16.42.1 'mmcli -m any --command="AT+CPIN?" 2>/dev/null; mmcli -L; mmcli -m any --enable-pin <PIN> 2>/dev/null || true'
ssh root@172.16.42.1 'mmcli -m any; mmcli -m any --location-status; nmcli device show wwan0 2>/dev/null | grep -E "STATE|IP"' > sim-reg.log
ssh root@172.16.42.1 'nmcli connection add type gsm apn <operator-apn>; nmcli connection up gsm; ping -c 3 1.1.1.1' > sim-data.log
# SMS to the agreed test contact, sent from the phone UI by the owner; agent records delivery only
ssh root@172.16.42.1 'mmcli -m any --messaging-list-sms' > sms.log
# IMS services, read-only
ssh root@172.16.42.1 'mmcli -m any --voice-list-calls; dmesg | grep -i ims | tail -10' > ims.log
```

## Expect

PIN accepted, modem registered on the operator network (`mmcli -m any` shows registration state); APN up, ping OK; one SMS delivered to the test contact; IMS service list readable. SIM id/ICCID never written down (AGENTS.md rule 4).

## Stop condition

No registration after 3 min; SIM rejected (wrong PIN attempts — stop, do not brute force); data fails; any modem crash. Owner removes the SIM on stop.

## Rollback

Read-only on the phone apart from the APN connection profile (delete it: `nmcli connection delete gsm`); no flash. Owner removes the SIM at the end of the session block.
