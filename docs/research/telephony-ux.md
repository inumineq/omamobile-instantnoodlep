<!-- SPDX-License-Identifier: MIT -->
# instantnoodlep: telephony UX — what upstream omamobile already ships above ModemManager

**Issues:** #156 (what presents calls and SMS above ModemManager), #185 (MMS
feasibility and client plan). **Task:** swarm wave 0, V6.
**Date:** 2026-12-05. **Scope:** offline research only; no phone command was
run by this worker and nothing was installed.

**Sources.** `U` = github.com/derekross/omamobile at commit
`c6d21721179ec715f586e9ed1d966704ba8b7575` (branch `main`, committed
2026-12-05T05:14:21Z, fetched with `gh api`), written `U@c6d2172`. The three
apps' own sources are pinned by their PKGBUILDs to release tarballs:
`derekross/omatel` v0.2.4, `derekross/omaphone` v0.2.3, `derekross/omamessages`
v0.2.2 (sha256 in the `source=`/`sha256sums=` lines). Repo-local sources are
cited as `device/instantnoodlep/...` and `docs/research/...` at this branch's
HEAD. Claims are [V] (checked, source given) or [I] (inference, to check).

## 0. Executive summary

Upstream omamobile already ships the complete telephony UX layer above
ModemManager: a headless agent (`omatel-agent`) that owns calls and SMS over
the ModemManager D-Bus API and serves `org.omamobile.Phone1` /
`org.omamobile.Messages1`, two GTK apps (`omaphone`, `omamessages`) that talk
only to the agent, a shell plugin (`omamobile.call`) that draws the call card
over the lock screen, an emergency-call button on the lock screen (currently
opening a warning, not a dialpad), notification inline-reply, and a status
bar cellular panel. All of it works against **real ModemManager or**
upstream's own `omamobile-mmd` bridge — the agent speaks the stock MM 1.24 API
[V: U@c6d2172 packages/omatel/PKGBUILD:4-8; docs/TELEPHONY-APPS-PLAN.md:599
("Follows the modem through MM's API, through `omamobile-mmd` or the real
ModemManager"); docs/TELEPHONY-APPS-PLAN.md:602 crate table, `omatel-mm`
"zbus 5 proxies for MM 1.24"]. So #156's architecture question is answered
upstream; what remains for this port is packaging/adoption plus device work
(modem capabilities, UCM/audio, permissions), listed in §4. MMS is genuinely
missing upstream too: `omamessages` ships only "the schema and a disabled
attach button" for MMS [V: U@c6d2172 docs/TELEPHONY-APPS-PLAN.md §10.1b
Messages row], and the planned stack is `mmsd-tng` on top of ModemManager
[V: U@c6d2172 docs/TELEPHONY-APPS-PLAN.md:162-174 §1.7, phase T3]. What an
MMS client needs on this port is in §6. Recommendations in §7.

## 1. Component table (all paths in derekross/omamobile at c6d2172 unless noted)

| Component | Upstream path | Version | What it does | How it talks to the modem |
| --- | --- | --- | --- | --- |
| `omatel-agent` | `packages/omatel/PKGBUILD:18-19` (source repo `derekross/omatel`, GPL-3.0-or-later + MIT) | 0.2.4-2 | Session-bus background service: rings for calls (feedbackd + sound theme), writes the call log, stores incoming SMS in SQLite, raises notifications (one per conversation, inline reply), serves `org.omamobile.Phone1` and `org.omamobile.Messages1`. User unit ships disabled; D-Bus activation starts it when an app opens. **Refuses emergency numbers** until the plan's §3.3 tests pass | MM 1.24 D-Bus API via the `omatel-mm` zbus crate — real ModemManager or `omamobile-mmd` [V: packages/omatel/README.md; docs/TELEPHONY-APPS-PLAN.md:599] |
| `omaphone` (Phone + Contacts) | `packages/omaphone/PKGBUILD:16-17` (repo `derekross/omaphone`) | 0.2.3-1 | GTK 4/libadwaita dialpad with T9 smart dial, call log, favorites, contacts (vCard folder), in-call screen, `tel:`/`callto:` handler | Through `omatel-agent` (`depends omatel-agent>=0.2.1`), not MM directly [V: PKGBUILD depends line] |
| `omamessages` | `packages/omamessages/PKGBUILD:16-17` (repo `derekross/omamessages`) | 0.2.2-1 | SMS conversations, search, drafts, delivery reports, blocking, `sms:`/`smsto:`/`mms:`/`mmsto:` handlers. MMS: schema + disabled attach button only [V: docs/TELEPHONY-APPS-PLAN.md:601] | Through `omatel-agent` [V: PKGBUILD] |
| Shell call card `omamobile.call` | `packages/omamobile-shell/plugins/omamobile.call/{manifest.json,Call.qml,CallCard.qml,CallModel.js,HeadsUp.qml,EmergencyInfo.qml}`; watcher `packages/omamobile-shell/bin/omamobile-call-watch`; lock rule `packages/omamobile-shell/hypr/phone.lua:174` | shell 0.2.169 at c6d2172; **already in our baseline 0.2.133** [V: tree at our pinned upstream `c462357` contains all 8 plugin files, both watchers and `hypr/phone.lua`] | Ringing call fills the screen **over the lock** (`above_lock = 2` layer rule): swipe up to answer, swipe down to decline, "Reply" sends a canned SMS. Heads-up card when unlocked. In-call controls (time, mute, speaker, end) fold to a strip over the lock. Watcher owns `org.omamobile.CallCard`, lights the screen on ring, holds a logind block-mode sleep inhibitor while a call rings/runs [V: bin/omamobile-call-watch:1-40 docstring; plugins/README.md §omamobile.call:1083-1095] | Reads the agent's `org.omamobile.Phone1` as JSON lines on stdout; QML actions go back over the same interface |
| Emergency-call button | `packages/omamobile-omarchy/patches/0014-lock-emergency-call-button-for-touch-devices.patch` + `plugins/omamobile.call/EmergencyInfo.qml:6-9,56,69` | in the Omarchy patch series | "Emergency call" button on the lock screen's keypad page opens `EmergencyInfo.qml`, which today shows only the warning "Emergency calls don't work yet" — never a dialpad, until §3.3's carrier test passes [V: EmergencyInfo.qml comment and text; docs/TELEPHONY-APPS-PLAN.md:373-376 §7.3] | Would place the call through MM `Voice.CreateCall`; today nothing reaches the modem (agent refuses emergency numbers) [V: packages/omatel/README.md "Emergency calls are not supported"] |
| Notifications with reply | Omarchy patch `packages/omamobile-omarchy/patches/0015-notifications-inline-reply.patch`; daemon is Quickshell's NotificationServer (`org.freedesktop.Notifications`) | — | Toast + shade with a reply field. Inline reply is implemented by **`omatel-agent`** (the `omatel-notify` crate sends the `inline-reply` action and handles the `NotificationReplied` signal in v0.2.4), not by `omamessages` — the older design text attributes it to `omamessages` [V: derekross/omatel v0.2.4 crates/omatel-notify/src/lib.rs:3-8,54 and apps/omatel-agent/src/sms.rs:174-177; design text: U@c6d2172 docs/TELEPHONY-APPS-PLAN.md:367 §7.2]. One notification per conversation, category `im.received`; lock screen shows "New message" only by default [V: §7.2; our docs/research/notifications-path-audit.md §5-6] | n/a (session bus) |
| Status bar / quick settings | `packages/omamobile-shell/plugins/omamobile.bar/CellularPanel.qml`, call chip; `bin/omamobile-cell-watch`, `bin/omamobile-call-watch --observe`; page `plugins/omamobile.mobilenetwork` | — | Signal bars, network type, "No SIM"/"SIM locked"/"Emergency calls only", call chip during a call, Mobile data tile, Mobile network page (carrier, APN, roaming, SIM PIN) | The QML stays D-Bus-free: the watcher helpers open MM and print JSON lines — `omamobile-cell-watch` and `omamobile-mobile-network` read `org.freedesktop.ModemManager1` on the **system bus** directly [V: U@c6d2172 bin/omamobile-cell-watch:4-8,99; bin/omamobile-mobile-network:155-159]; `omamobile-call-watch` reads the agent's `org.omamobile.Phone1` on the session bus [V: bin/omamobile-call-watch:37-38] [V: plugins/README.md:69,121-122,26] |
| Call audio routing | `packages/omamobile-audio/ucm2/Google/cheetah/VoiceCall.conf` (the "Voice Call" UCM verb, ranked below HiFi so never default), `ucm2/conf.d/aoc-snd-card/*`, `wireplumber/54-omamobile-no-voice-call-restore.conf`, `polkit/50-omamobile-earpiece.rules`, `systemd/omamobile-earpiece@.service`; routing client **callaudiod** (`optdepends` of `omatel-agent`: "call audio routing (speaker, mute), with call audio (T4)") | audio pkg 0.5.x at c6d2172 | See §3 | callaudiod switches the card to the "Voice Call" profile over the PulseAudio API; the agent exposes `Route`/`Muted`/`AudioRouting` to the shell card [V: packages/omatel/PKGBUILD:33; bin/omamobile-call-watch:14-19] |
| Modem API layer | our port (planned): **real ModemManager** on Arch Linux ARM — the preferred stack [V: GNSS-M5-PLAN.md:76-77]; the ALARM repo currently lists `modemmanager` 1.24.2-1 for aarch64 [V: device/instantnoodlep/gnss-userspace/README.md:55-57, archlinuxarm.org package page]. What our image actually stages, and with which build options (polkit mode, qcom-soc plugin), is [I] until MODEM-M5 gate B [V: MODEM-M5-DELTA.md:167,334]. Upstream's alternative: `packages/omamobile-mmd/` (bridge owning `org.freedesktop.ModemManager1`, `conflicts=(modemmanager)`, with `dbus/org.freedesktop.ModemManager1.conf` and `polkit/org.freedesktop.ModemManager1.policy` mirroring MM's polkit build: read open to all, methods polkit-checked, `Device.Control`/`Messaging`/`Voice` `allow_active=yes`) [V: U@c6d2172 dbus conf comment, polkit policy:28,37,46]. Upstream's real-MM device pattern: `device/dodge/modem/` (ModemManager drop-in, udev rules, NM cellular profile `omamobile-cellular.nmconnection`, EFS handling) | MM 1.24.2 / libqmi 1.38.0 (repo metadata [V: gnss-userspace/README.md:55-56]) | ModemManager owns the modem; the MM clients above are `omatel-agent` and the shell's watcher helpers — the GTK apps are not | QMI over QRTR on SDX55 via MHI [V: MODEM-M5-PLAN.md:69, table row "ModemManager + SIM"] |
| Architecture doc | `docs/TELEPHONY-APPS-PLAN.md` (720 lines: stack §1, call audio §2, emergency §3, shell §7, apps §9, phases §10) plus `device/tegu/TELEPHONY-PLAN.md`, `device/tegu/CALL-AUDIO-WINDOW.md`, `device/cheetah/MODEM-PLAN.md`, `device/cheetah/IMS-SHANNON.md` | — | The design reference for all of the above | — |

`omamobile-apps` depends on `omaphone` and `omamessages` since 0.2.1, so every
upstream image has them [V: U@c6d2172 packages/omaphone/README.md,
packages/omamessages/README.md, docs/TELEPHONY-APPS-PLAN.md status 2026-11-02].

## 2. How it talks to ModemManager (the part #156 asked for)

- The modem is exposed exactly as stock MM 1.24: `org.freedesktop.ModemManager1`
  on the system bus, one modem object, `Modem.Voice`/`Call` for calls,
  `Modem.Messaging`/`Sms` for SMS, `Bearer` for data [V: U@c6d2172
  docs/TELEPHONY-APPS-PLAN.md:102-124 §1.4 API table]. Our port plans the real
  daemon instead of `omamobile-mmd` [V: GNSS-M5-PLAN.md:76-77]; the ALARM repo
  lists `modemmanager` 1.24.2-1 for aarch64 [V: gnss-userspace/README.md:55-57],
  but the staged/installed package and its build options are [I] until gate B
  [V: MODEM-M5-DELTA.md:167,334].
- `omatel-agent` opens MM through zbus proxies for the MM 1.24 API in the
  `omatel-mm` crate [V: docs/TELEPHONY-APPS-PLAN.md:602], and the GTK apps never
  touch MM — they talk to the agent's session-bus names [V: :606 "One agent, not
  two app services"]. The shell is different: its watcher helpers
  `omamobile-cell-watch` and `omamobile-mobile-network` open MM's **system bus**
  directly and print JSON lines for the QML [V: U@c6d2172
  bin/omamobile-cell-watch:4-8,99; bin/omamobile-mobile-network:155-159], while
  `omamobile-call-watch` reads the agent's `org.omamobile.Phone1` on the session
  bus [V: bin/omamobile-call-watch:37-38]. Integration boundary: apps → agent
  (session bus); shell watchers → MM (system bus) or agent; QML → JSON lines.
- Permissions: the `omamobile-mmd` bridge's policy mirrors MM's
  `-Dpolkit=permissive` build defaults — read open to all, method calls
  polkit-checked, `Device.Control`/`Messaging`/`Voice` `allow_active=yes`
  [V: U@c6d2172 packages/omamobile-mmd/polkit policy:19,28,37,46 — the same
  action IDs real MM checks]. That is what the **bridge** ships; it does not
  establish what the ALARM aarch64 `modemmanager` package ships. Which D-Bus
  policy, polkit actions and `allow_active` values our staged MM build has is
  [I] until gate B [V: MODEM-M5-DELTA.md:167,334]. Likewise [I] verify on the
  phone that the active session user may call `Voice.CreateCall` and
  `Messaging.Create` without a prompt (`busctl`/`mmcli` as the user at gate
  R3/R7).
- Ringing/vibration: feedbackd + `sound-theme-freedesktop` (sound
  `phone-incoming-call`) plus the device package's udev rule for the vibration
  motor [V: U@c6d2172 packages/omatel/PKGBUILD:24-29]. From 0.2.2 the agent
  leaves ringing calls to the shell card while `org.omamobile.CallCard` is
  owned; from 0.2.3 DND silences all but starred contacts [V: PKGBUILD comment;
  bin/omamobile-call-watch docstring].

## 3. How call audio is routed upstream (facts, and what they mean for us)

- On the Pixel reference devices the voice path **never passes through the
  application processor**: the AoC (audio codec) and the modem exchange voice
  frames directly; the host only sets AoC mixers and starts two "hostless"
  PCMs [V: U@c6d2172 docs/TELEPHONY-APPS-PLAN.md:194-209 §2.1].
- UCM2 gets a **"Voice Call" verb ranked below HiFi** so it is never the
  default; its devices (Earpiece, later Speaker/Headset/Mic) only set mixers
  and exec a protection-service request — the verb names no voice PCM, because
  the call audio does not flow through PipeWire [V:
  ucm2/Google/cheetah/VoiceCall.conf header; §2.3]. A WirePlumber rule
  (54-...) never restores a stored "Voice Call" profile at startup
  [V: wireplumber/54-omamobile-no-voice-call-restore.conf].
- The routing client is **callaudiod**, which switches the card profile over
  the PulseAudio API; `omatel-agent` lists it as optdepend [V: packages/omatel/
  PKGBUILD optdepends; §2.3]. The agent's `Route` property (earpiece/speaker)
  is what the shell card's speaker toggle sets [V: bin/omamobile-call-watch:18-19].
- **For instantnoodlep there is no AoC**; the port plan assumes voice reaches
  the AP over the **ADSP voice path** (QRTR service routing + the AUDIO-M5
  ADSP/remoteproc/PDM stack, UCM routes, PipeWire) — an unverified port
  requirement [I-M5-9: MODEM-M5-PLAN.md:99,125,204], so the port must provide
  its own UCM2 profile and routes for the WCD938x + TFA987x card, a "Voice
  Call" verb, the no-restore WirePlumber rule,
  and callaudiod (or a small same-surface service) as the routing client.
  `AUDIO-M5-PLAN.md` already plans shipping `ucm2/OnePlus/instantnoodlep*.conf`
  in the device package over alsa-ucm-conf [V: AUDIO-M5-PLAN.md:174-175, O6];
  earpiece DAI naming is open [I-A9: AUDIO-M5-PLAN.md:277]. Call audio stays
  gated behind MODEM-M5 R7 [V: MODEM-M5-PLAN.md:99,189].

## 4. What this port must provide (checklist)

1. **Modem API**: real ModemManager with QMI-over-QRTR on the SDX55 (planned
   stack [V: GNSS-M5-PLAN.md:76-77]; the ALARM repo lists `modemmanager` 1.24.2-1
   for aarch64 [V: gnss-userspace/README.md:55-57]; the staged/installed build
   is [I] until gate B [V: MODEM-M5-DELTA.md:167,334]); udev rules scoped to the actual
   PCI ancestry and a MM drop-in conf, following the `device/dodge/modem/`
   pattern (`78-omamobile-mm-fake-net.rules`, `ModemManager-omamobile.conf`)
   [V: U@c6d2172 device/dodge/modem/README.md; MODEM-M5-DELTA.md udev row];
   QRTR/RFS services before MM; modem capabilities needed: `Modem.Voice`
   (QMI voice), WMS for SMS, a data bearer on `mhi_hwip0`, IMS for VoLTE —
   noting MM 1.24.2's D-Bus exposes no IMS property, so VoLTE evidence must
   come from the modem side, not `Modem.Voice` (§5) [V: MODEM-M5-PLAN.md table
   rows "SMS/data", "Calls and audio routing"; ModemManager 1.24.2
   introspection].
2. **Permissions**: whatever D-Bus/polkit policy the staged MM package ships
   (unknown until gate B, §2 above); confirm active-session `allow_active` for
   voice/messaging.
3. **Packages**: `omatel-agent`, `omaphone`, `omamessages` built for aarch64
   from the pinned upstream PKGBUILDs (cargo offline build; record author,
   source URL, tag and licence per AGENTS.md rule 6 — the PKGBUILD headers
   carry them) [V: U@c6d2172 packages/omatel|omaphone|omamessages PKGBUILDs].
   Confirm the image's package list includes them (upstream gets them via
   `omamobile-apps`; whether our rootfs does is [I] — check `pacman -Q` at the
   next phone session).
4. **Shell**: our pinned shell 0.2.133 already ships `omamobile.call`,
   `omamobile-call-watch`, `omamobile-cell-watch` and the `above_lock` rules in
   `hypr/phone.lua` [V: tree at `c462357`]; make sure the plugin is linked and
   enabled (upstream `omamobile-setup-user.service`, shell 0.2.15+) [V:
   docs/TELEPHONY-APPS-PLAN.md §10.1b "0.2.15 on the phone"]. Verify our
   Omarchy build carries `0014-lock-emergency-call-button-for-touch-devices.patch`
   (lock emergency button) and `0015-notifications-inline-reply.patch`
   (inline reply) [V: U@c6d2172 patches dir listing]; the phone's installed
   shell package carries 0015/0017/0019/0020 [V:
   docs/research/notifications-path-audit.md §0,§5], 0014 is [I].
5. **Notifications**: Quickshell NotificationServer + patch 0015 — already
   audited, consume `docs/research/notifications-path-audit.md` instead of
   re-surveying [V: #156 scope note].
6. **Ring/vibrate**: `feedbackd`, `sound-theme-freedesktop`, device-package
   udev rule for the haptics-as-vibrator [V: packages/omatel/PKGBUILD depends].
7. **Audio**: `ucm2/OnePlus/instantnoodlep*` UCM2 profile + "Voice Call" verb,
   WirePlumber no-voice-call-restore rule, `callaudiod` (in Arch extra for
   x86_64 [V: archlinux.org/packages/extra/x86_64/callaudiod/]; whether ALARM's
   aarch64 repos carry it is [I] — check the ALARM package search at gate B)
   — under AUDIO-M5-PLAN O6 and the R7 gate.
8. **Storage**: SQLite DBs under `~/.local/share/omatel/`, settings in
   `~/.config/omatel/settings.toml` [V: docs/TELEPHONY-APPS-PLAN.md:607].

## 5. What is known to be missing upstream

- **MMS**: `omamessages` ships only the schema and a disabled attach button
  [V: §10.1b Messages row]; `mmsd-tng` is the plan (phase T3) but is **not
  installed by default** [V: §1.7 table, §10 T3 row; packages/omamobile-mmd/
  PKGBUILD comment "mmsd-tng" as a client to prove, not a dependency].
- **Emergency calling**: not supported; the agent refuses emergency numbers
  and never reaches the modem, and the lock-screen button opens the warning
  until the §3.3 carrier test passes [V: packages/omatel/README.md;
  EmergencyInfo.qml; docs/TELEPHONY-APPS-PLAN.md:232-268 §3]. The bridge
  exports `Sim.EmergencyNumbers` (112, 911, SIM/network lists) [V: §1.4 Sim
  row]; real MM exposes the same property.
- **VoLTE**: works where the network and modem allow it — proven upstream on
  cheetah with a Verizon-network SIM (VoLTE calls both ways, SMS over IMS,
  2026-11-03) [V: U@c6d2172 docs/DEVICES.md matrix, docs/ROADMAP.md Calls row];
  raven's network refuses the IMS bearer, so no VoLTE there [V: device/raven/
  MODEM-PLAN.md "no VoLTE"]. **ModemManager 1.24.2 cannot show IMS registration
  over D-Bus**: the `Modem.Voice` interface exposes only the `Calls` and
  `EmergencyOnly` properties, and no interface in MM 1.24.2's introspection
  mentions IMS at all [V: ModemManager 1.24.2
  introspection/org.freedesktop.ModemManager1.Modem.Voice.xml:202,214; no "IMS"
  in introspection/all.xml]. So a later R7 tester cannot use `Modem.Voice` alone
  to prove VoLTE or distinguish CS fallback: R7's "record IMS or fallback status"
  [V: MODEM-M5-PLAN.md:189] needs separate modem-side evidence outside MM's
  D-Bus (e.g. `qmicli` QMI NAS/IMS queries against the modem). On this port
  VoLTE is [I-M5-9: MODEM-M5-PLAN.md:204] — carrier- and modem-dependent,
  untested.
- **Dual SIM**: upstream *does* have dual-SIM work and testing — raven
  (Exynos gs101, SIT stack) ran both SIMs (tray + eSIM) registered at once,
  with the shell's SIMs page picking the data/calls/texts SIM, done 2026-10-20
  [V: U@c6d2172 device/raven/MODEM-PLAN.md:17-19,39-42,57 row 2,600-602]; the
  `omamobile-mmd` bridge also exports `SimSlots`/`PrimarySimSlot` and
  `SetPrimarySimSlot` [V: U@c6d2172 packages/omamobile-mmd/lib/mm_api.py:101,150,154].
  That is the Raven/SIT configuration, not this port's: instantnoodlep is
  assumed single-SIM [I], and dual-SIM behavior of the SDX55/IN2023 over real
  MM is untested — not a blocker unless the owner wants dual SIM.
- **Call audio beyond the earpiece**: speakerphone and Bluetooth HFP are open
  upstream (T4) [V: docs/ROADMAP.md Calls row "speakerphone and Bluetooth call
  audio are open"]. RCS is a non-goal [V: §4; §10.1a Q11 at :564].

## 6. What an MMS client needs on this port (#185)

ModemManager has **no MMS interface**; MMS rides on SMS + a data bearer
[V: U@c6d2172 docs/TELEPHONY-APPS-PLAN.md §1.3, §1.7]. Concretely:

1. **WAP push as binary SMS**: the MMS notification is an SMS with `Data` set
   and `Text` empty — "mmsd-tng's rule (plugins/modemmanager.c)" [V:
   packages/omamobile-mmd/test/test_bridge.py comment]. With real MM 1.24.2
   this is the `Sms.Data` property over QMI WMS; whether our SDX55/ALARM build
   delivers it is [I] — verify at the R4 SMS gate
   [V: MODEM-M5-PLAN.md:186 R4].
2. **A connected data bearer with the APN that carries MMS**: the kernel maps
   MHI `IP_HW0` to netdev `mhi_hwip0` [V: MODEM-M5-PLAN.md "Data channel" row,
   `mhi_net.c:389-393`], but that same plan leaves the Arch ModemManager
   backend and network configuration for this image [I] [V: MODEM-M5-PLAN.md
   "SMS/data" row], so this port's usable bearer is [I] until the R5 data gate
   [V: MODEM-M5-PLAN.md:186]. Bring it up with a NetworkManager `gsm` profile
   (the `device/dodge/modem/omamobile-cellular.nmconnection` pattern
   [V: U@c6d2172]) or `Modem.Simple.Connect`. mmsd-tng supports **no separate
   MMS bearer**: its `MMS_APN` must match the connected bearer's APN [V: §1.7
   "An APN that carries MMS"].
3. **MMSC lookup**: `CarrierMMSC`, `CarrierMMSProxy` (or `http://mms.invalid`)
   from `mobile-broadband-provider-info` [V: §1.7]. Whether our device
   package keeps it available is not established: no package depends on it
   and the MODEM-M5-DELTA.md package row is itself an inference [I]. mmsd-tng binds its HTTP
   socket to the bearer's interface (`SO_BINDTODEVICE`) and resolves DNS
   through it [V: mmsd-tng `3411171` src/service.c:3720-3732, pinned at
   U@c6d2172 docs/TELEPHONY-APPS-PLAN.md:42; §1.7 makes a suitable connected
   bearer the prerequisite]. Whether MMS actually works with Wi-Fi up on this
   port is [I] — verify at R5 and with the round-trip in item 6.
4. **IPv6 on the bearer if the carrier is IPv6-only** for MMS [V: §1.7; our
   reference path is IPv4-only [I: MODEM-M5-DELTA data row]].
5. **The MMS stack**: `mmsd-tng` (GPL-2.0), which serves `org.ofono.mms` on
   the session bus; clients are Chatty today and `omamessages` once its
   attach button is enabled upstream [V: §1.7 storage row; §10.1b].
   Packaging: mmsd-tng is available from the AUR as `mmsd-tng-git`
   (`arch=('x86_64' 'armv7h' 'aarch64')`, provides `mmsd-tng`) [V:
   aur.archlinux.org PKGBUILD for mmsd-tng-git], so an aarch64 build is
   possible; whether any ALARM aarch64 repository carries a prebuilt mmsd-tng
   is [I] — check the ALARM package search at gate B, otherwise this port
   needs its own PKGBUILD like the omatel packages.
6. **Test criterion (future, owner-gated)**: one MMS round-trip to an
   owner-approved recipient, only after the R5 data gate passes, written as an
   owner-gated step with Expect/Stop/Rollback per AGENTS.md rule 1; no phone
   numbers or SIM identifiers in any file (rule 4) [V: #185 scope].

## 7. What remains of #156 and #185 — recommendations

- **#156 — narrow to a named remainder** (do not close yet, do not keep as-is):
  the architecture is solved upstream (§1 table). The remainder for this
  port is exactly §4: package `omatel-agent`/`omaphone`/`omamessages` into the
  local repo and the image, confirm `omamobile.call` + Omarchy patches
  0014/0015 are active on our shell build, confirm polkit allows voice/SMS for
  the active session, and extend MODEM-M5 **R7** to exercise the shell: an
  incoming call wakes the screen and shows the card over the lock
  (answer/decline/reply-by-SMS via swipe), in-call mute/speaker/end over the
  lock through the agent's `Route`/`Muted`, the status-bar call chip, the
  missed-call notification with Call back/Message, and an SMS notification
  answered by inline reply [V: R7 today at MODEM-M5-PLAN.md:189; components at
  §1]. The issue's "upstream issue drafts in `docs/upstream/`" deliverable is
  outside this task's file set — flag to the coordinator.
- **#185 — keep, narrowed to the §6 remainder**: the ModemManager MMS gap is
  confirmed (§6.1-5); what this port adds is device work — bearer/APN via an NM
  `gsm` profile (R5), `Sms.Data` verification at R4, an mmsd-tng aarch64
  PKGBUILD, MMSC fields from `mobile-broadband-provider-info`, and the
  owner-gated MMS round-trip test after R5. The Messages MMS attach button is
  upstream work, not ours [V: §10.1b].

## 8. Evidence boundary

All upstream facts above were read with `gh api`/`gh search code` against
derekross/omamobile at `c6d21721179ec715f586e9ed1d966704ba8b7575` and the app
release tarballs pinned in the PKGBUILDs; packaging facts from
archlinux.org and aur.archlinux.org package pages. No phone command was run;
nothing here authorises one. The modem has never been started on
instantnoodlep (MM is initially stopped at MODEM-M5 gate C [V:
MODEM-M5-DELTA.md:335]), so nothing in this note describes telephony working
on the phone — every on-device statement is a gated future step (R3-R7).
No serials, IMEI/IMSI values, MAC addresses,
e-mail addresses or phone numbers appear in this note (AGENTS.md rules 4/4a);
carrier names and APNs are deliberately kept out, as upstream does [V:
docs/TELEPHONY-APPS-PLAN.md §7.6 "Never the IMSI... or an APN"].
