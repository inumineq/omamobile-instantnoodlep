<!-- SPDX-License-Identifier: MIT -->
# instantnoodlep: SIM, eSIM and PIN-handling policy

**Issue:** #177 (V5, wayfinder:research, first wave 2026-12-05)
**Status:** Research note — offline only; every phone question is listed in §8
**Scope:** How ModemManager handles SIM PIN and PUK, why a PIN must never be
stored, how an unlock prompt reaches the user (polkit and the shell), retry
and PUK behaviour, and whether eSIM is feasible on the IN2023 with free
software. Builds on upstream omamobile's telephony pieces (omaphone,
omamessages, omatel-agent, omamobile-mmd) instead of proposing a parallel
design.

---

## 0. Executive summary

- The OnePlus 8 Pro (IN2023) has **no eSIM hardware**: public sources list
  dual nano-SIM and no eUICC, and eSIM vendors sell an add-on *card* to give
  the 8 Pro eSIM profiles, which only makes sense because the phone has none
  built in (§5). eSIM work on this handset is therefore infeasible; the
  profile path for *other* hardware (lpac over QMI/QRTR) is recorded so the
  answer does not have to be researched again.
- ModemManager 1.24 (the version in the Arch repos) handles the whole PIN
  lifecycle over D-Bus: `Sim.SendPin`, `Sim.SendPuk`, `Sim.EnablePin`,
  `Sim.ChangePin`, with the lock state and the **remaining retry counts** as
  read-only properties (`Modem.UnlockRequired`, `Modem.UnlockRetries`) (§2).
  MM itself has no place to store a PIN; the one storage trap in the stack is
  NetworkManager's `gsm.pin` connection property, which the policy forbids
  (§3).
- The unlock prompt belongs in a shell sheet that reads the retry count and
  calls `Sim.SendPin` as the logged-in user, under ModemManager's polkit
  action `org.freedesktop.ModemManager1.Device.Control` — the same design
  upstream omamobile has already committed to for its phones, and the same
  polkit action mapping its MM bridge ships (§4). The SIM PIN itself never
  goes through the polkit agent: polkit authorizes the call, the sheet
  collects the secret.
- The policy itself is §7, written so a future SIM/modem plan can adopt it
  verbatim; the phone checks that would settle the remaining [I] marks are
  §8.

---

## 1. Where this binds today

- The only PIN rule in the repo so far is MODEM-M5-PLAN R3: "Enter a SIM PIN
  only in a private owner-local command, never saved in captures"
  [V: device/instantnoodlep/MODEM-M5-PLAN.md:185]. This note is the policy
  that line points forward to.
- The first modem gate requires the owner to confirm "physical SIM absent
  and no eSIM/subscription activation" [V: device/instantnoodlep/MODEM-M5-DELTA.md:335
  (gate C)]; gate B audits the userspace packages offline
  [V: MODEM-M5-DELTA.md:334].
- Captures are private and identifiers never enter commits or files
  [V: AGENTS.md rules 4 and 4a]; the runbook redaction grep before pasting
  covers `iccid|imsi|msisdn` and more
  [V: docs/runbooks/STAGE-0-RUNBOOK.md:690-692].

## 2. How ModemManager handles SIM PIN and PUK

Sources here are the shipped files of Arch `modemmanager 1.24.2-2`
(x86_64 `extra`, read from the package itself on omabook, 2026-12-05); the
same interfaces are what upstream omamobile hand-matched for its bridge
[V: derekross/omamobile packages/omamobile-mmd/lib/mm_api.py:1-12].

### 2.1 The D-Bus surface

- `org.freedesktop.ModemManager1.Sim` offers exactly four members that
  accept a PIN: `SendPin(pin)`, `SendPuk(puk, pin)` (the second argument is
  the **new** PIN), `EnablePin(pin, enabled)`, and `ChangePin(old_pin,
  new_pin)` [V: modemmanager 1.24.2-2 package,
  /usr/share/dbus-1/interfaces/org.freedesktop.ModemManager1.Sim.xml:23-80].
  There is no member that stores a PIN for later use; every one of these
  takes the secret as a call argument and MM passes it to the modem
  [V: Sim.xml:23-80 — no other PIN-taking member exists in the file].
- The lock state and the retry budget are read-only modem properties:
  `Modem.UnlockRequired` (an `MMModemLock`: `sim-pin`, `sim-puk`, …) and
  `Modem.UnlockRetries`, a dictionary whose values give "the number of PIN
  tries remaining before the code becomes blocked (requiring a PUK) or
  permanently blocked", present "only for the codes for which the modem is
  able to report retry counts" [V: org.freedesktop.ModemManager1.Modem.xml:998-1018].
- A PIN-locked modem sits in state 2, `LOCKED`
  [V: MM's ModemManager-enums.h values as hand-matched in
  derekross/omamobile packages/omamobile-mmd/lib/mm_api.py:38].
- `mmcli` exposes all of it: `mmcli -i <n> --pin=PIN` sends the PIN;
  `--puk=PUK` "must be used WITH `--pin`" (which then carries the new PIN);
  `--enable-pin`/`--disable-pin` are used WITH `--pin`; `--change-pin=PIN`
  (new) is used WITH `--pin` (old) [V: mmcli(1) in the same package,
  SIM options and the `sudo mmcli -i 0 --pin=1234` example].

### 2.2 Retry and PUK behaviour

- The retry counters live on the SIM, not in MM: after a wrong PIN the card
  decrements its counter, and MM only reports what the modem reports
  [V: Modem.xml:1008-1018 — retries are "reported" by the modem; I for the
  SDX55 path specifically, see §8]. PIN and PUK counters are classically 3
  and 10 attempts, but that is carrier-card configuration, not something to
  rely on [I: typical values per ETSI TS 51.011/3GPP TS 31.102; the live
  number comes from `UnlockRetries` and is what the UI must show].
- When the PIN counter reaches zero the card demands the PUK: `UnlockRequired`
  becomes `sim-puk`, and the only unlock is `SendPuk(puk, new_pin)`, which
  also sets a new PIN [V: Sim.xml:35-42]. Wrong PUK entries count against a
  second counter; when it reaches zero the card is permanently blocked and
  only the carrier can replace it [I: standard SIM behaviour, same source
  class as above; on the phone this is visible as `UnlockRequired`
  `sim-puk` and shrinking `UnlockRetries`]. Upstream's owner already treats
  a wrong retry count ending in a PUK lock as the failure mode to design
  against [V: derekross/omamobile issue #51, D. Ross: "a wrong retry count
  could end in a PUK lock"].
- MM does not retry a PIN by itself: nothing in its shipped D-Bus surface
  stores one, so no daemon-side retry loop can exist [I — from the surface
  above; confirmed on the phone by observing one wrong PIN produce exactly
  one counter decrement].
- ModemManager does not keep a PIN across calls or boots; the only software
  in the stack that *can* persist one is NetworkManager, in the connection
  profile: `gsm.pin` — "If the SIM is locked with a PIN it must be unlocked
  before any other operations are requested. Specify the PIN here to allow
  operation of the device." [V: nm-settings-nmcli(5), NetworkManager
  1.58.1-3 on omabook]. Its `gsm.pin-flags` `0x2 (not-saved)` exists for
  secrets that "should be requested from the user each time" [V: same man
  page]. §3 forbids the stored variant outright.

## 3. Why a PIN must never be stored

The SIM PIN's job is to keep the *card* unusable in another device — it is
the one secret in the stack that the SIM keeps for itself. Storing it on
the phone moves it from a tamper-resistant card to plaintext disk, where
the disk-encryption story, backups and captures all have to be trusted with
it, and an automated sender with a stored but *stale* PIN can burn the
retry counter and PUK-lock the card unattended [I — risk argument from
§2.2's counter semantics; the PUK-lock failure mode is upstream's stated
concern, #51 above].

Concretely, on this repo the no-storage rule has three teeth:

1. **No `gsm.pin` in any NetworkManager profile** (system or user), for the
   same reason [V: the property stores the PIN, §2.2]. If a connection
   profile ever needs to wait for the SIM, it waits for the sheet.
2. **Nothing PIN-like in logs, captures or the repo**: the runbook redaction
   grep runs before anything is pasted [V: STAGE-0-RUNBOOK.md:690-692], and
   no runbook or plan may carry a literal PIN or PUK. Upstream's practice is
   the same: the SIM's PIN and PUK are "write[n] down, off the repository"
   [V: derekross/omamobile device/cheetah/MODEM-CLIENT.md, §1.4]. R3's
   "private owner-local command" stays the pattern for any manual unlock
   [V: MODEM-M5-PLAN.md:185].
3. **Secrets in commands are read, not typed into files**: interactive
   prompts (e.g. `read -s`) in runbook blocks, so the value never exists in
   shell history or a capture [I — convention; matches R3's intent].

## 4. How the prompt reaches the user: polkit and the shell

### 4.1 What upstream already does

Upstream omamobile's phones do not run ModemManager at all — their
`omamobile-mmd` bridge *serves* ModemManager's D-Bus API from their own
modem daemon — but the PIN design transfers, because they committed to the
same API and the same authorization model:

- Their bridge maps `SendPin`, `SendPuk`, `EnablePin`, `ChangePin` to
  ModemManager's polkit action `org.freedesktop.ModemManager1.Device.Control`,
  exactly as MM's own handlers do
  [V: derekross/omamobile packages/omamobile-mmd/lib/mm_api.py:93-109,
  against data/org.freedesktop.ModemManager1.policy.in.in per its header].
- The plan's SIM-PIN item: "If the SIM asks for a PIN, the shell shows an
  unlock sheet (`Sim.SendPin`)" [V: derekross/omamobile
  docs/TELEPHONY-APPS-PLAN.md:391]. Until their T8 ships it, the rule is
  that "the SIM's PIN lock must stay off" [V: same line].
- Their retry discipline: the SIM status they surface includes PIN and PUK
  retries, and their modem daemon "refuses [the last try] without
  `last_try`" [V: derekross/omamobile device/raven/MODEM-PLAN.md:545-567];
  the shell status area shows "SIM locked" [V: TELEPHONY-APPS-PLAN.md:8].
- The apps themselves (omaphone, omamessages) hold no PIN code; they talk to
  the MM 1.24 API through the shared `omatel-mm` crate (zbus proxies), and
  omatel-agent is the calls/SMS service behind them, not a secret holder
  [V: derekross/omamobile packages/omatel/README.md:1-16; omatel
  crates/omatel-mm in github.com/derekross/omatel; no PIN code found in
  omaphone/omamessages source trees, `gh api` tree listings 2026-12-05].
  The PIN sheet is shell-side, not app-side, upstream [V: TELEPHONY-APPS-PLAN.md:391].

### 4.2 The path on this phone

- **Authorization.** A `SendPin`/`SendPuk` call from the logged-in user is
  checked by polkit against `org.freedesktop.ModemManager1.Device.Control`.
  Arch's `modemmanager` builds that action permissive for local sessions:
  `<allow_active>yes</allow_active>` [V: modemmanager 1.24.2-2 package,
  /usr/share/polkit-1/actions/org.freedesktop.ModemManager1.policy:73-82;
  the D-Bus policy lets any user place the call and leaves the check to
  polkit, /usr/share/dbus-1/system.d/org.freedesktop.ModemManager1.conf:168-176].
  So on the standard package an active session gets **no polkit password
  prompt for SIM unlock** — the sheet's own PIN entry is the authentication.
  We adopt that default rather than tightening it, because the SIM PIN
  already is the secret; a polkit prompt would ask for the *account*
  password, a different secret, and push the flow into a second dialog.
- **The prompt surface.** Omarchy ships its own polkit authentication agent
  as a Quickshell plugin (`Quickshell.Services.Polkit`,
  /usr/share/omarchy/shell/plugins/polkit/PolkitAgent.qml) [V: omabook,
  omarchy 4.6.0-1; no hyprpolkitagent installed], and omamobile patches it
  so the on-screen keyboard stays usable above the prompt
  [V: derekross/omamobile packages/omamobile-omarchy/patches/0010 header].
  For SIM unlock, though, the polkit agent only appears if an action needs
  one; the sheet itself belongs to the shell, upstream-style: read
  `UnlockRequired`/`UnlockRetries` (open to every reader, no polkit), show
  the remaining count, collect the PIN, call `Sim.SendPin`. The PIN is a
  D-Bus method argument in memory, not a password typed into the polkit
  dialog [V: surface in §2; I that our shell gets a sheet with these
  properties — it does not exist yet, see §8].
- **Session state.** The PIN sheet must work from the lock screen when the
  session is otherwise locked, or the phone is a brick until an unlock —
  upstream's call card already draws over the lock via Hyprland
  `above_lock` [V: TELEPHONY-APPS-PLAN.md:8]. Lock-over-SIM-unlock on
  *this* shell is [I] until the sheet exists; §8.

### 4.3 When there is no sheet yet

Until a sheet ships, the R3 rule stands: PIN lock off (upstream's
interim rule too [V: TELEPHONY-APPS-PLAN.md:391; #51]), and any manual
unlock is a private owner-local `mmcli -i <n> --pin` with the retry count
read first (`mmcli -m any`) [V: MODEM-M5-PLAN.md:185; mmcli(1), §2.1].

## 5. eSIM feasibility on the IN2023

### 5.1 Hardware: there is no eUICC

- The OnePlus 8 Pro has **no eSIM**: public spec listings give dual nano-SIM
  (T-Mobile units single nano-SIM) and no eSIM anywhere for the 8/8 Pro/8T
  generation [V: esimcompatibilitychecker.com, "OnePlus 15, 13, 12 eSIM:
  every flagship" listing, web search 2026-12-05; Wikipedia's OnePlus 8
  article covers the 8 Pro's SIM variants and never mentions eSIM,
  fetched 2026-12-05].
- Independent confirmation by product shape: eSIM.me sells the 8 Pro an
  add-on *card* — "Equip your OnePlus 8 Pro smartphone with the eSIM.me
  Card" — a physical eUICC for the SIM slot, a product that would not exist
  if the phone had a built-in eSIM [V: esim.me/esim-for-OnePlus-8-Pro,
  fetched 2026-12-05].
- The IN2023 is the EU 8 Pro variant of this same hardware
  [V: README.md:22; docs/research/firmware-extraction.md:2-4].

So eSIM is **infeasible on this handset in hardware**: there is no eUICC
for an LPA to talk to, regardless of software. The residual check is a
one-line read on the phone: ModemManager's `Sim.Eid` should come back empty
and `SimType` "physical" (§8).

### 5.2 Software, recorded so it is not researched twice

- ModemManager 1.24 knows eSIMs read-only: `Sim.Eid`, `Sim.SimType`
  ("whether the current primary SIM is a ESIM or a physical SIM"),
  `Sim.EsimStatus`, `Sim.Removability` (all since 1.20), but it has **no
  profile-management members** — download, enable, disable or delete are not
  in the API [V: Sim.xml:133-238; method list Sim.xml:23-80 and 133+ — no
  such methods]. MM is not an LPA.
- The free-software LPA is `lpac` (SGP.22 2.2.2, AGPL-3.0-only): it has a
  native APDU backend for Qualcomm modems, QMI over QRTR included
  (`LPAC_WITH_DRIVER_APDU_QMI_QRTR`, libqmi + libqrtr-glib, slot selection
  via UIM GetSlotStatus/SwitchSlot and APDU over the UIM logical channel)
  [V: github.com/estkme-group/lpac driver/apdu/qmi_helpers.c:1-40 and
  driver/apdu/qmi.c:66-105; docs/backends/qmi.md]. This is the path a
  QMI/QRTR device like the SDX55 *would* use — proven software, no
  proprietary LPA needed [I that the SDX55 firmware accepts these UIM
  operations over QRTR; untested on this phone, and moot without an eUICC].
- Upstream omamobile reached the same conclusion from the other direction:
  eSIM means "an LPA plus a path to the eUICC. That's a separate project"
  [V: derekross/omamobile issue #51, D. Ross]; their eSIM-capable Pixels
  run the eSIM through the *vendor* modem stack, with the profile enabled
  in Android beforehand, not through a Linux LPA [V: derekross/omamobile
  device/raven/MODEM-PLAN.md:3-8,569-573].
- An eSIM.me-type card in the SIM slot (physical eUICC for a phone without
  eSIM hardware) would still need APDU access to the active slot and rides
  a proprietary cloud; ruled out for this port — the nano-SIM tray is the
  supported path [I — lpac's QMI backend could in principle address any
  card in the slot; not planned].

## 6. Package availability (with versions)

Read on omabook (x86_64, Omarchy, `pacman -Si` / AUR RPC, 2026-12-05):

| Package | Version | Repo | Note |
| --- | --- | --- | --- |
| modemmanager | 1.24.2-2 | extra | depends on libqmi, libqrtr-glib, polkit [V: pacman -Si] |
| libqmi | 1.38.0-2 | extra | links libqrtr-glib (QMI over QRTR support) [V: pacman -Si] |
| libqrtr-glib | 1.4.0-2 | extra | QRTR client library [V: pacman -Si] |
| qrtr (qrtr-ns) | 1.2-1 | AUR | the userspace QRTR nameserver [V: aur.archlinux.org RPC v5] |
| lpac | 2.3.0-1 | AUR | LPA, AGPL-3.0-only; PC/SC build [V: aur.archlinux.org RPC v5]; archlinuxcn also carries it [V: lpac docs/LINUX-DIST.md] |

The phone is aarch64: the same audit has to be run against Arch Linux ARM
in the MODEM-M5-DELTA gate B container before anything is staged; ALARM
version numbers are [I] here (archlinuxarm.org package pages are not
scrape-friendly; gate B already owns this check
[V: MODEM-M5-DELTA.md:334]).

## 7. Policy

Adopt verbatim into the SIM/modem plan when one is written:

1. **Physical nano-SIM only.** The IN2023 has no eUICC; no eSIM, LPA or
   subscription-activation work happens on this handset. Gate C's "no
   eSIM/subscription activation" clause is satisfied by hardware, and stays
   in the gate as a cheap invariant check.
2. **PINs and PUKs are never stored** — not in a NetworkManager profile
   (`gsm.pin` is forbidden), not in a file, not in a capture, not in the
   repo. Unlock is interactive every time. The owner keeps the PIN and PUK
   on paper, off the repo.
3. **The SIM's PIN lock stays off for bring-up.** The first SIM-enabled
   session uses a card whose PIN lock was disabled in another phone
   (upstream's rule too). A PIN-enabled card only goes in after the unlock
   sheet (rule 4) has shipped.
4. **Unlock goes through ModemManager.** The shell reads
   `Modem.UnlockRequired` and `Modem.UnlockRetries`, shows an unlock sheet
   with the remaining retry count, and calls `Sim.SendPin` as the
   logged-in user, under polkit `org.freedesktop.ModemManager1.Device.Control`
   with Arch's shipped `allow_active=yes` default. The PIN is never routed
   through the polkit agent's own password dialog; the sheet collects it
   and it exists only as a D-Bus call argument.
5. **One attempt per user action; the count is shown before every
   attempt.** Nothing retries a PIN unattended. When the reported count is
   down to the last try, the sheet says so and requires explicit
   confirmation before sending (upstream's `last_try` discipline).
6. **PUK is a separate, owner-held flow.** On `UnlockRequired = sim-puk` the
   sheet switches to PUK mode: PUK plus a new PIN entered twice, one
   attempt per action, no automation. A permanently blocked card is a
   carrier replacement, not a recovery task.
7. **`EnablePin` and `ChangePin` follow the same rules** (same sheet, same
   authorization, never stored): enabling the PIN lock and changing the PIN
   are deliberate user actions with the retry count visible.
8. **Manual fallback stays R3-shaped.** Until the sheet exists, any unlock
   is a private owner-local command with a `read -s`-style prompt, the
   retry count read first, and the redaction grep before anything is
   pasted.
9. **The eSIM stack is recorded, not built.** lpac-over-QMI/QRTR is the
   free-software profile path for QRTR devices with an eUICC; on this port
   it is reference material only (§5.2).

## 8. Open phone checks

All offline above; these settle the [I] marks on the device, in gate order:

1. Gate B (offline, ALARM container): `pacman -Si modemmanager libqmi
   libqrtr-glib` aarch64 versions and build options, per MODEM-M5-DELTA §6.
2. First MM discovery gate (H): with a PIN-disabled SIM, confirm
   `Modem.UnlockRequired` = none and `UnlockRetries` is populated (or not)
   on the SDX55 QMI path — this tells us whether the sheet's count display
   will have data on this modem.
3. SIM-unlock gate (after the sheet or with the R3 manual flow): one
   deliberate wrong PIN, then re-read `UnlockRetries`; verify the counter
   decrements and no MM-side retry occurs, and record the D-Bus error MM
   returns (for the sheet's error copy).
4. Read `Sim.Eid` and `Sim.SimType` once: expect empty EID and "physical"
   — the hardware-settling check for §5.1.
5. When a sheet is built: PIN entry with the on-screen keyboard over the
   lock, and the `sim-puk` display path (can be exercised with a test
   card without risking the owner's line).

---

*Offline note. Nothing here authorizes a command on the phone; device steps
belong to the gated runbooks in `device/instantnoodlep/`.*
