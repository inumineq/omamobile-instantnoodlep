<!-- SPDX-License-Identifier: MIT -->
# Wi-Fi roaming and scan policy for the QCA6390 (ath11k) on instantnoodlep

Date: 2026-12-05. Research note for issue #179. Offline only: no phone
command was run by this worker; the phone checks in the last section are
written for the owner to run later, each with its expected output.

`K/` below is the local kernel checkout `/home/inumineq/src/l`: Linux
v7.3-rc6 plus the instantnoodlep board commits, HEAD `89dc53bbc` (shallow).
That is the same mainline ath11k the daily kernel is built from
[V: `head -5 Makefile` and `git log -1` in that tree; the daily release
string `7.3.0-rc6-instantnoodlep-...` in `docs/agents/state.md`].

Out of scope, deliberately: Wi-Fi power save. It is owned by PR #153 /
device package 0.0.9 [V: `device/instantnoodlep/DEVICE-PACKAGE-PLAN.md`,
section "Wi-Fi power save gate"], and the phone checks below include a
regression check that this note's proposal does not change it.

## 1. What the phone runs today

- [V] NetworkManager manages `wlp1s0` with the default wpa_supplicant
  backend. `wifi.backend` defaults to `wpa_supplicant` (the `iwd` value is
  marked experimental) [V: `NetworkManager.conf(5)`, `[device]` section,
  key `wifi.backend`; local NetworkManager 1.58.1-3 man page]. Omarchy
  ships `/etc/NetworkManager/conf.d/omarchy-wifi-powersave.conf` with
  `wifi.powersave = 2`, and package 0.0.9 installs
  `/etc/NetworkManager/conf.d/zz-omamobile-instantnoodlep-wifi-powersave.conf`
  with `wifi.powersave=3` for `match-device=type:wifi`
  [V: `DEVICE-PACKAGE-PLAN.md:187-205`;
  `packages/omamobile-device-instantnoodlep/NetworkManager/zz-omamobile-instantnoodlep-wifi-powersave.conf`].
- [V] Scanning works on this chip and firmware: `iw reg get` reported DK
  (DFS-ETSI) and `nmcli` listed 30 APs on 2.4 and 5 GHz on the first RAM
  boot [V: `device/instantnoodlep/WIFI-BT-M5-PLAN.md` §7.3, R4 row, line
  218].
- [V] The loaded firmware is the generic linux-firmware `board-2.bin`
  under the name `bus=pci,qmi-chip-id=0,qmi-board-id=255`
  [V: `WIFI-BT-M5-PLAN.md`, I-M5-7, line 229]. Which WMI service bits that
  firmware advertises is not visible in the driver source and is not
  exposed in ath11k debugfs [V: grep of `K/drivers/net/wireless/ath/ath11k/debugfs.c`
  for service/svc: no such debugfs file]; treat firmware-side roam features
  as [I] until observed on the device.

## 2. ath11k driver capability (v7.3-rc6): scanning, 802.11k/v/r, roaming

QCA6390 hw2.0 has been supported by ath11k since Linux v5.10
[V: https://wireless.docs.kernel.org/en/latest/en/users/drivers/ath11k.html,
fetched 2026-12-05; the QCA6390 hw_params entry is `K/drivers/net/wireless/ath/ath11k/core.c:220`].
The same page lists known QCA6390 firmware bugs (32 MSI on kernels ≤ v5.16,
low host memory on old WLAN.HST firmware); neither affects roaming [V].

### Background scanning while associated

- [V] ath11k implements `hw_scan`/`cancel_hw_scan`
  (`K/drivers/net/wireless/ath/ath11k/mac.c:10092-10093`, implementation
  `ath11k_mac_op_hw_scan` at `mac.c:4200`) and
  `remain_on_channel`/`cancel_remain_on_channel` (`mac.c:9705`, `mac.c:9685`),
  and sets `WIPHY_FLAG_HAS_REMAIN_ON_CHANNEL` (`mac.c:10555`). mac80211 sets
  `WIPHY_FLAG_OFFCHAN_TX` for every driver
  (`K/net/mac80211/main.c:866`). Because the driver provides `.hw_scan`,
  mac80211 takes the hardware-scan branch and calls `drv_hw_scan`
  (`K/net/mac80211/driver-ops.h`), i.e. `ath11k_mac_op_hw_scan`, which sends
  `WMI_START_SCAN_CMDID` — the firmware does the RF work, not mac80211. The
  software-scan branch calls `ieee80211_start_sw_scan(local, sdata)`
  in the `else` branch [V: `K/net/mac80211/scan.c:880-882`].
  Scans while associated are possible [V: coordinator phone check
  2026-12-20, scan dump listed 21 BSS while associated].
- [V] QCA6390-specific: when the firmware advertises service bit 357
  `WMI_TLV_SERVICE_SUPPORT_11D_FOR_HOST_SCAN`
  (`K/drivers/net/wireless/ath/ath11k/wmi.h:2142`), the driver sends
  `WMI_11D_SCAN_START_CMDID` before `WMI_START_SCAN_CMDID` — but only while
  the 11d state is `ATH11K_11D_PREPARING` (`ar->state_11d ==
  ATH11K_11D_PREPARING`, `K/drivers/net/wireless/ath/ath11k/mac.c:4219`), not
  before every host scan. This 11d scan offload for QCA6390/WCN6855 went
  through the mailing list:
  https://lkml.kernel.org/linux-wireless/20220106071812.GA3897@kili/T/
  ("[PATCH v3 0/3] ath11k: add 11d scan offload support for QCA6390/WCN6855");
  the PREPARING-state condition is present in the local tree
  [V: `K/drivers/net/wireless/ath/ath11k/mac.c:4219-4222`].

### Roaming: host-driven, not firmware-offloaded

- [V] The WMI roam group exists — command ids `WMI_ROAM_SCAN_MODE`,
  `WMI_ROAM_SCAN_RSSI_THRESHOLD`, `WMI_ROAM_SCAN_PERIOD`,
  `WMI_ROAM_SCAN_RSSI_CHANGE_THRESHOLD`, `WMI_ROAM_AP_PROFILE`,
  `WMI_ROAM_CHAN_LIST`, `WMI_ROAM_SYNCH_COMPLETE`, ...
  (`K/drivers/net/wireless/ath/ath11k/wmi.h:161,400-415`), and the target
  capabilities `roam_offload_max_vdev`/`roam_offload_max_ap_profiles` are
  read from the firmware (`wmi.h:2376-2377`, `wmi.c:4207-4209`) — but the
  driver never sets `WMI_VDEV_PARAM_ROAM_FW_OFFLOAD` (defined at
  `wmi.h:1052`; a grep over all ath11k `.c` files finds no setter). Firmware
  roam offload is therefore NOT enabled.
- [V] Of the firmware roam events, only beacon miss is acted on:
  `ath11k_roam_event` (`wmi.c:7920-7960`) maps `WMI_ROAM_REASON_BEACON_MISS`
  to `ath11k_mac_handle_beacon_miss` (`wmi.c:7947-7949` →
  `mac.c:1807-1815`, which calls `ieee80211_beacon_loss()` and queues a
  connection-loss work), and logs "ignoring not implemented roam event
  reason" for `BETTER_AP`, `LOW_RSSI`, `SUITABLE_AP_FOUND`, `HO_FAILED`
  (`wmi.c:7953-7957`; enum at `wmi.h:5026-5034`). So even if the firmware
  suggests a roam, mainline ath11k ignores it.
- Consequence [I]: on this phone, roaming decisions are made by
  wpa_supplicant from scan results (bgscan), and the handover is a
  host-driven re-association through mac80211 (or FT if the ESS supports
  it, below). The firmware only reports beacon loss.

### 802.11k (radio resource measurements)

- [V] ath11k fills the TPC fields of RRM Link Measurement Request/Report
  action frames (`WLAN_CATEGORY_RADIO_MEASUREMENT`)
  at `K/drivers/net/wireless/ath/ath11k/mac.c:6349-6417` — driver support
  for the link-measurement part of 802.11k.
- [V] FTM responder (802.11mc RTT answering): the driver sets
  `NL80211_EXT_FEATURE_ENABLE_FTM_RESPONDER` (`mac.c:10633-10634`) and
  handles `BSS_CHANGED_FTM_RESPONDER` (`mac.c:3849-3859`).
- [V] Other extended features ath11k advertises: `ACK_SIGNAL_SUPPORT`,
  `CQM_RSSI_LIST`, `STA_TX_PWR`, `BSS_COLOR`, `FILS_DISCOVERY`,
  `UNSOL_BCAST_PROBE_RESP`, `SET_SCAN_DWELL` (`mac.c:10595-10630`).
- [I] Neighbor-report requests — the main 802.11k roaming aid — are sent by
  wpa_supplicant itself as action frames; ath11k contains no
  neighbor-report code (grep "neighbor" over ath11k: no hits [V]) and needs
  none beyond management-frame TX, which it has. So 802.11k works end to end
  when wpa_supplicant enables it and the AP answers; the driver side is in
  place.

### 802.11v (WNM / BSS transition management)

- [V] ath11k has no BSS-transition handling of its own (grep for
  `bss_tm`/`btm`/`transition` over `ath11k/*.c`: no roam-related hits). BSS
  Transition Management Request frames from the AP are handled by
  wpa_supplicant in userspace and answered with ordinary management TX, so
  802.11v steering works if wpa_supplicant allows it; wpa_supplicant has
  `disable_btm=1` to refuse it [V: wpa_supplicant.conf example, lines
  1840-1843, below].

### 802.11r (fast BSS transition, FT)

- [V] WMI defines 11r offload TLVs and a service bit
  (`WMI_TAG_ROAM_11R_OFFLOAD_TLV_PARAM` at `wmi.h:1451`,
  `WMI_TLV_SERVICE_ADAPTIVE_11R_ROAM = 207` at `wmi.h:2122`), but no ath11k
  `.c` file references them (grep) — they are not used by the driver.
- [V] wpa_supplicant supports FT key management in network blocks:
  `FT-PSK`, `FT-EAP`, `FT-EAP-SHA384` [V: wpa_supplicant.conf example, lines
  1088-1090], and opportunistic key caching via `okc=1` /
  `proactive_key_caching=1` [V: example lines 444-448].
- [I] With the nl80211 interface, FT authentication is done by
  wpa_supplicant through the kernel SME (auth/assoc plus action frames),
  which ath11k implements via mac80211; FT-over-the-air is therefore
  expected to work on QCA6390 with an FT-capable AP. Not yet demonstrated on
  this device — covered by phone check 7.

## 3. wpa_supplicant controls (the backend NM uses)

Primary sources: the shipped example configuration (Arch wpa_supplicant
2.12 package: `/usr/share/doc/wpa_supplicant/wpa_supplicant.conf`; upstream
is the same file in hostap.git at w1.fi, mirrored at
https://android.googlesource.com/platform/external/wpa_supplicant_8/+/refs/heads/main/wpa_supplicant/wpa_supplicant.conf)
and the doxygen page for the bgscan module interface
https://w1.fi/wpa_supplicant/devel/bgscan_8h.html ("background scan and
roaming interface") [V: both fetched/read 2026-12-05]. Line numbers below
are in the local example file.

- `bgscan` [V: lines 1049-1071]: per network block or global.
  `bgscan="simple:<short interval s>:<signal threshold dBm>:<long interval s>[:<btm queries before scan>]"`,
  e.g. `bgscan="simple:30:-45:300"` or `bgscan="simple:30:-45:300:3"`;
  module `learn` scans only channels learned from the network;
  `bgscan=""` disables background scanning. The modules exist for roaming
  within one ESS (one SSID, many APs).
- `autoscan` [V: lines 353-363]: scanning while disconnected/inactive
  (e.g. `autoscan=exponential:3:300`); ignored when `sched_scan_plans` are
  configured and supported by the driver (line 362-363).
- `sched_scan_plans` [V: lines 898-911].
- MAC randomisation [V: lines 547-576]: `mac_addr` (MAC used for the
  association; 0 permanent, 1 random per connection, 2 random with OUI
  kept, 3 dedicated `mac_value`), `preassoc_mac_addr` (MAC used while
  scanning/ANQP), `gas_rand_mac_addr`, `rand_addr_lifetime` (default 60 s).
- `ap_scan=1` is the only mode that works with nl80211 [V: lines 106-114].
- `disable_btm` [V: lines 1840-1843], FT key_mgmt [V: lines 1088-1090],
  `okc` [V: lines 444-448] as cited in §2.
- [V] The per-network 802.11k/v/r flags `ieee80211k`, `ieee80211v`,
  `ieee80211r` are fields of `struct wpa_ssid`
  [V: https://hostap.epitest.fi/wpa_supplicant/devel/structwpa__ssid.html].
  Their compiled-in default is disabled [I: the doxygen page was not
  readable in this session; check the field comments there before relying
  on it]. NetworkManager does not pass any of them: a code search for
  `ieee80211k`/`ieee80211v`/`ieee80211r` in NetworkManager `src/core`
  returns nothing [V: GitHub code search, repo NetworkManager/NetworkManager,
  2026-12-05].

## 4. What NetworkManager drives on top

- [V] NM generates the wpa_supplicant configuration itself.
  `nm_supplicant_config_add_bgscan()` in
  `src/core/supplicant/nm-supplicant-config.c` (NetworkManager main branch)
  writes `bgscan="simple:30:-70:86400"` by default and
  `bgscan="simple:30:-65:300"` when the connection has seen more than one
  AP (multi-AP ESS; a single Wi-Fi 7 AP-MLD is excluded) or uses
  WPA-Enterprise key management; it emits no bgscan in AP/adhoc mode or
  when the profile is locked to one BSSID. The multi-AP decision is made in
  `NMDeviceWifi` from the profile's seen BSSIDs
  (`src/core/devices/wifi/nm-device-wifi.c`).
  [V: GitHub code search text matches in those files, 2026-12-05.]
- [V] There is no per-connection bgscan property: a code search for
  `bgscan` in `nm-setting-wireless.c` finds nothing [V: GitHub code search,
  repo NetworkManager/NetworkManager]. With the wpa_supplicant backend the
  bgscan thresholds are therefore NM's fixed values above; overriding them
  means not using NM's generated supplicant config.
- [V] `NetworkManager.conf(5)` (local NM 1.58.1-3): any section whose name
  starts with `device` plus `match-device` configures devices; the `[device]`
  keys `wifi.scan-rand-mac-address` (default **yes** — a random,
  locally administered MAC is used during scans) and `wifi.backend`
  (default `wpa_supplicant`, `iwd` experimental) are listed there. Any
  section starting with `connection` plus `match-device=type:wifi` sets
  default profile properties; the man page's own example is
  `[connection-wifi-other]` / `match-device=type:wifi` /
  `ipv4.route-metric=55`, and the supported-properties list includes
  `wifi.cloned-mac-address`, `wifi.powersave`, `ipv4.route-metric`,
  `ipv6.route-metric` [V: man page, "Sections" under CONNECTION and DEVICE,
  and the [connection] property list].
- [V] `connection.autoconnect-priority` (range -999..999, higher wins;
  nm-settings-nmcli(5)) is NOT accepted inside a `[connection-*]` conf
  section: `NetworkManager --print-config` prints
  `WARNING: unknown key 'connection.autoconnect-priority' ...` for it
  [V: offline run recorded in §6]. It is a per-profile property set with
  `nmcli`.
- [V] `ipv4.never-default=true` on a profile means it never gets the default
  route [V: nm-settings(5), `ipv4.never-default`, local man page line
  2915-2921].
- [V] Connectivity check (`[connectivity]` section, `uri` plus `interval`,
  default 300 s): devices without global connectivity get +20000 added to
  their route metric, so e.g. a WWAN bearer is preferred over a Wi-Fi that
  is behind a captive portal [V: NetworkManager.conf(5), CONNECTIVITY
  SECTION].

## 5. iwd as the alternative backend

- [V] `/etc/iwd/main.conf` (iwd.config(5), e.g.
  https://manpages.debian.org/unstable/iwd/iwd.config.5.en.html, fetched
  2026-12-05): `[General]` `RoamThreshold` (default -70 dBm, 2.4 GHz) and
  `RoamThreshold5G` (default -76 dBm) control how aggressively iwd roams;
  `AddressRandomization` = disabled|once|network; `[Scan]`
  `DisablePeriodicScan` (default false), `InitialPeriodicScanInterval`
  (10 s), `MaximumPeriodicScanInterval` (300 s) and `DisableRoamingScan`
  (default false — iwd scans for roam candidates when the signal gets weak)
  control background scanning. iwd makes its own roaming decisions in the
  daemon.
- [V] NM can use iwd instead via `[device] wifi.backend=iwd`, but the man
  page marks that backend experimental [V: NetworkManager.conf(5)].
- [I] The phone today runs NM with wpa_supplicant, so the proposal below
  stays on that backend; switching to iwd is a larger change (different
  profile storage) and is not proposed now.

## 6. Proposed configuration (NOT installed anywhere)

Rationale: keep NM + wpa_supplicant (what the phone runs), pin scan-MAC
randomisation explicitly, give associated Wi-Fi a stable per-network MAC so
an intra-ESS handover keeps the same L2 identity (DHCP lease, ARP/ND cache),
and make Wi-Fi the preferred bearer over a future GSM profile. Background
scanning and roaming themselves are already driven by NM into wpa_supplicant
as `bgscan="simple:30:-65:300"` on multi-AP ESS (§4), which is a sane
phone policy: scan every 30 s while the signal is below -65 dBm, otherwise
at most every 300 s.

File path on the phone:
`/etc/NetworkManager/conf.d/zz-omamobile-instantnoodlep-wifi-roaming.conf`
(same directory and `zz-` prefix pattern as the power-save file from PR
#153, so it sorts after Omarchy's `omarchy-wifi-powersave.conf`, and `/etc`
shadows `/usr/lib/NetworkManager/conf.d` [V: `DEVICE-PACKAGE-PLAN.md:199-205`]).

```ini
# SPDX-License-Identifier: MIT
# Roaming and scan policy for the QCA6390 (ath11k) on instantnoodlep.
# Power save is deliberately not set here: PR #153 owns wifi.powersave=3 in
# zz-omamobile-instantnoodlep-wifi-powersave.conf, which sorts before this
# file, and a profile value would win over both anyway.
[device-omamobile-instantnoodlep-wifi-scan-mac]
match-device=type:wifi
# Random, locally administered MAC in probe requests while scanning
# (NetworkManager's default, pinned here so it cannot change silently).
wifi.scan-rand-mac-address=yes

[connection-omamobile-instantnoodlep-wifi-roaming]
match-device=type:wifi
# Stable per-network MAC while associated: a handover between APs of one ESS
# keeps the same L2 identity (DHCP lease, ARP/ND cache) across the roam.
wifi.cloned-mac-address=stable
# Explicitly the preferred bearer: low route metric. The future GSM profile
# must use ipv4.never-default=true (or a higher metric) so Wi-Fi carries the
# default route whenever it is up.
ipv4.route-metric=100
ipv6.route-metric=100
```

The per-profile autoconnect priority is set during the owner-gated
installation below (autoconnect-priority is a profile property, §4).

Priority rule vs the future mobile-data (GSM) bearer: keep the GSM
profile's autoconnect-priority at or below 0 and set
`ipv4.never-default=true` / `ipv6.never-default=true` on it [V: nm-settings(5),
`ipv4.never-default`]. Then Wi-Fi carries the default route whenever it is
up, and the GSM bearer takes over automatically when Wi-Fi drops, because
Wi-Fi's route disappears. [I] NM has no RSSI-based "switch to cellular when
Wi-Fi is weak" rule — it only reacts to connectivity-check results with the
+20000 metric penalty (§4) — so a weak-but-working Wi-Fi stays selected and
is handled by intra-ESS bgscan roaming, not by bearer switching.

Offline syntax check run by this worker (NetworkManager 1.58.1-3 on the
agent host, scratch directories, nothing installed):

```sh
NetworkManager --print-config --config="$d/NetworkManager.conf" \
  --config-dir="$d/conf.d" --system-config-dir="$d/sys" \
  --intern-config="$d/intern" --state-file="$d/state"
```

with the ini file above in `$d/conf.d/`: the output prints both
`[device-omamobile-instantnoodlep-wifi-scan-mac]` and
`[connection-omamobile-instantnoodlep-wifi-roaming]` with all four keys and
no `WARNING: unknown key` lines [V: run 2026-12-05, exit 0]. Adding
`connection.autoconnect-priority=10` to the `[connection-*]` section does
produce `WARNING: unknown key 'connection.autoconnect-priority'` [V: same
run with the extra key], which is why the priority goes into the profile via
nmcli instead.

## 7. Phone checks (owner-run later), with expected output

[V: coordinator phone check 2026-12-20] On the daily kernel before
installation, power save was on, the regulatory domain was DK (DFS-ETSI),
an associated scan listed 21 BSS, the debug mask was 0, and the Wi-Fi
default route had metric 600.

### Installation and rollback (owner-gated)

[I] Run from a local root console so Wi-Fi reconnection cannot interrupt
the procedure. Prepare the exact §6 ini content at
`/tmp/zz-omamobile-instantnoodlep-wifi-roaming.conf` on the phone with the
owner's go. Select the active Wi-Fi profile UUID locally and substitute it
for the placeholder below. Keep all identifiers private.

```sh
profile='<wifi-profile-uuid>'
conf=/etc/NetworkManager/conf.d/zz-omamobile-instantnoodlep-wifi-roaming.conf
old_priority=$(nmcli -g connection.autoconnect-priority connection show uuid "$profile")
test -n "$old_priority" && test ! -e "$conf"
```

Expect [I]: an existing profile priority and exit status 0. Stop if the
profile lookup fails or the destination already exists. With explicit
owner go for the configuration and profile writes:

```sh
test ! -e "$conf" &&
  install -m 0644 /tmp/zz-omamobile-instantnoodlep-wifi-roaming.conf "$conf" &&
  nmcli connection modify uuid "$profile" connection.autoconnect-priority 10 &&
  nmcli general reload conf &&
  nmcli connection up uuid "$profile" ifname wlp1s0
```

Expect [I]: exit status 0, Wi-Fi re-associated, checks 1–3 pass when the
profile leaves cloned MAC, power save and route metrics at their default
values. Stop on any command failure, loss of association or failed
regression check. Rollback/uninstall (explicit owner go, using the same
shell variables, only if this procedure created the file):

```sh
rm -f -- "$conf" &&
  nmcli connection modify uuid "$profile" connection.autoconnect-priority "$old_priority" &&
  nmcli general reload conf &&
  nmcli connection up uuid "$profile" ifname wlp1s0
```

Expect [I]: Wi-Fi re-associated with the previous profile priority and
configuration. Stop on failure and report. This procedure changes rootfs
configuration only; B5 remains a separate owner-gated step after any
future boot_b flash.

### Verification

[I] Expected outputs below are acceptance criteria unless individually
marked [V]. Keep addresses and raw logs private.

| # | Command (as root on the phone) | Expected output |
| --- | --- | --- |
| 1 | `NetworkManager --print-config \| grep -A5 'omamobile-instantnoodlep-wifi'` | Both sections with the keys from §6; no "unknown key" warnings |
| 2 | `nmcli -g 802-11-wireless.cloned-mac-address,802-11-wireless.powersave,ipv4.route-metric connection show <wifi-con>` and `nmcli -g connection.autoconnect-priority connection show <wifi-con>`; effective values from `ip -4 route show default` and the associated MAC comparison below (check 4) | Profile values: cloned-mac-address unset (empty), `0`, `-1`, and `10`. [V: nm-settings-nmcli(5), ipv4.route-metric: -1 is automatic; 0 is an explicit IPv4 metric. NetworkManager.conf(5), CONNECTION SECTION: defaults apply to property-specific unset values.] Expect [I] `default via ... metric 100` on Wi-Fi and a stable associated MAC. |
| 3 | `iw dev wlp1s0 get power_save` | `Power save: on` — unchanged by this proposal; regression check against PR #153 |
| 4 | While associated, compare the MAC in `ip link show wlp1s0` before and after `nmcli device wifi rescan`, and across the handover in check 7. Check scan privacy separately using probe requests observed by an external monitor during a scan when the phone is already unassociated. | [I] The associated MAC should remain stable for the same profile. An associated scan need not visibly change the interface address; a scan-time address is a separate observation. [I] For an unassociated scan expect randomized, locally administered probe source addresses, consistent with the documented setting [V: NetworkManager.conf(5), wifi.scan-rand-mac-address]. Record comparisons only. |
| 5 | `wpa_cli -i wlp1s0 list_networks`, then `wpa_cli -i wlp1s0 get_network <id> bgscan` | `bgscan="simple:30:-65:300"` on a multi-AP ESS, or `bgscan="simple:30:-70:86400"` when only one BSSID is known [I: read from the live supplicant network block, not yet confirmed on this phone] |
| 6 | `iw dev wlp1s0 link`, then `iw dev wlp1s0 scan` and `iw dev wlp1s0 scan dump \| grep -c '^BSS'` | `link` shows connected; the scan succeeds while associated and lists BSSs, including other APs of the same SSID (unassociated scanning already proven [V: WIFI-BT-M5-PLAN §7.3 R4]) |
| 7 | Two APs, same SSID, different BSSIDs; phone on AP1 (`wpa_cli -i wlp1s0 status` shows `bssid=<AP1>`). Trigger by moving the phone, with `ping -i 0.2 <gateway>` running | Within ~2 s `wpa_cli -i wlp1s0 status` shows `bssid=<AP2>` and `iw dev wlp1s0 link` shows `Connected to <AP2>`; the ping loses at most ~5 consecutive packets (≈1 s handover gap). Stop: loss > 30 s or `CTRL-EVENT-DISCONNECTED` in the wpa_supplicant log → run the owner-gated rollback above and report |
| 8 | During AP loss, `journalctl -b -u wpa_supplicant -u NetworkManager` (look for beacon-loss or disconnect events); also `journalctl -k -b \| grep -i 'event roam\|beacon\|ignoring not implemented roam event reason'` | [I] On the daily kernel expect supplicant `CTRL-EVENT-BEACON-LOSS` / `CTRL-EVENT-DISCONNECTED` or corresponding NetworkManager disconnect logs. [V: daily kernel build config, coordinator 2026-12-20] `# CONFIG_ATH11K_DEBUG is not set`; `__ath11k_dbg` is an empty stub without that option (`K/drivers/net/wireless/ath/ath11k/debug.h:88-110`). Only on a kernel built with `CONFIG_ATH11K_DEBUG=y` and WMI debug enabled (mask includes 0x2), expect [I] `ath11k ... event roam vdev <id> reason 0x00000002 rssi <n>` on a firmware beacon-miss event [V: `wmi.c:7930-7932`, `wmi.h:5026-5034`]. During normal roaming, watch for the warning about unimplemented roam reasons (§2). |
| 9 | `iw reg get` | `country DK: DFS-ETSI` [V: WIFI-BT-M5-PLAN §7.3 R4] — unchanged |
| 10 | `journalctl -b \| grep -i 'wpa_supplicant.*\(neighbor\|RRM\|BSS-TM\)'` | By default (NM sets no ieee80211k/v flags, §3) expect no neighbor-report/RRM lines; if a profile later enables them, expect them during bgscan [I] |

Optional debug route for check 8, only on an already running kernel
built with `CONFIG_ATH11K_DEBUG=y`. [V: ath11k `core.c:22-25` and
`debug.h:15`] The runtime parameter has mode 0644 and WMI uses bit 0x2.
With owner go for the runtime write (root console):

```sh
mask=/sys/module/ath11k/parameters/debug_mask
old_mask=$(cat "$mask") &&
  test -n "$old_mask" &&
  printf '%s\n' "$((old_mask | 0x2))" > "$mask" &&
  cat "$mask"
```

Expect [I]: readback includes bit 0x2. Stop if the initial read fails,
the kernel lacks debug support, or the write/readback fails.
Rollback with owner go: `printf '%s\n' "$old_mask" > "$mask" && cat "$mask"`.
Expect [I]: original mask restored; stop and report if restoration fails.

## 8. Open questions

- [I] Whether the loaded linux-firmware `board-2.bin` advertises the roam
  WMI service bits (11d-for-host-scan 357, adaptive-11r 207, ...): not
  visible in source or debugfs, and the driver ignores them anyway (§2).
- [I] FT (802.11r) handover gap on this hardware: needs an FT-capable AP in
  the two-AP test (check 7).
- [I] Exact transient scan-MAC vs stable cloned-MAC behaviour on this NM
  version (check 4).
- [I] wpa_supplicant's compiled-in default for the `ieee80211k`/`v`/`r`
  network flags (doxygen page not readable this session, §3).
