<!-- SPDX-License-Identifier: MIT -->
# instantnoodlep: SIM, eSIM and PIN-handling policy

**Issue:** #177 (V5, wayfinder:research, first wave 2026-12-05)
**Status:** Research note — offline only; verification steps are listed in §8
**Scope:** How ModemManager handles SIM PIN and PUK, why a PIN must never be
stored, how an unlock prompt reaches the user (polkit and the shell), retry
and PUK behaviour, and whether eSIM is feasible on the IN2023 with free
software. Builds on upstream omamobile's telephony pieces (omaphone,
omamessages, omatel-agent, omamobile-mmd) instead of proposing a parallel
design.

---

## 0. Executive summary

- The OnePlus 8 Pro (IN2023) most likely has **no built-in eSIM hardware**,
  but that stays [I] until a variant-specific source or an all-slot check
  settles it: OnePlus's own 8 Pro spec page lists "Dual nano-SIM slot" and
  no eSIM anywhere on the page, and eSIM vendors sell the 8 Pro an add-on
  *card* — a product that only makes sense for a phone with none built in
  (§5.1). The port's policy is physical nano-SIM only either way (§7 rule
  1), and the profile path for *other* hardware (lpac over QMI/QRTR) is
  recorded so the answer does not have to be researched again.
- ModemManager 1.24 (the version in the Arch repos) handles the whole PIN
  lifecycle over D-Bus: `Sim.SendPin`, `Sim.SendPuk`, `Sim.EnablePin`,
  `Sim.ChangePin`, with the lock state and the **remaining retry counts** as
  read-only properties (`Modem.UnlockRequired`, `Modem.UnlockRetries`) (§2).
  MM itself has no place to store a PIN; the one place a PIN can be stored
  in the stack is NetworkManager's `gsm.pin` connection property, which the
  policy forbids (§3). NM can also *send* a PIN it obtains from its secret
  agent during activation of a GSM connection — with nothing stored — so the
  policy keeps unlock exclusive to the sheet or its temporary replacement
  under D3 (§2.2, §7 rule 5).
- The unlock prompt belongs in a shell sheet that reads the retry count and
  calls `Sim.SendPin` as the logged-in user, under ModemManager's polkit
  action `org.freedesktop.ModemManager1.Device.Control` — the same API
  surface upstream omamobile's MM bridge maps (§4). Whether that action also
  puts an *interactive polkit prompt* (issue #177's scope line) in front of
  the call, or stays at Arch's permissive `allow_active=yes` default, is a
  scope decision for the owner (*Decisions for the owner*, D1); the sheet is
  the same under either. The SIM PIN itself never goes through the polkit
  agent: polkit authorizes the call, the sheet collects the secret.
- The policy itself is §7, written so a future SIM/modem plan can adopt it
  verbatim; the choices the note leaves to the owner are under *Decisions
  for the owner*, and the phone checks that would settle the remaining [I]
  marks are §8.

---

## 1. Where this binds today

- MODEM-M5-PLAN R3 currently calls for a full modem read and private PIN
  entry [V: device/instantnoodlep/MODEM-M5-PLAN.md:185]. Neither is permitted
  for the checks in §8. R3 needs a separate revision before it can be used
  for this SIM work.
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
- `mmcli` exposes all of it: `--pin` sends the PIN;
  `--puk=PUK` "must be used WITH `--pin`" (which then carries the new PIN);
  `--enable-pin`/`--disable-pin` are used WITH `--pin`; `--change-pin=PIN`
  (new) is used WITH `--pin` (old) [V: mmcli(1) in the same package,
  SIM options].

### 2.2 Retry and PUK behaviour

- The retry counters live on the SIM, not in MM: after a wrong PIN the card
  decrements its counter, and MM only reports what the modem reports
  [V: Modem.xml:1008-1018 — retries are "reported" by the modem; I for the
  SDX55 path specifically, see §8]. ETSI TS 102 221 fixes the initial
  counts: a correct PIN resets the attempts "to its initial value 3", the
  PIN blocks after "the third consecutive false PIN presentation", and the
  UNBLOCK PIN blocks after the tenth consecutive false presentation
  [V: ETSI TS 102 221 v13.0.0, §11.1.9 (VERIFY PIN) and §11.1.13 (UNBLOCK
  PIN); etsi.org PDF fetched 2026-12-05]. The live count still governs: what
  the UI must show is `UnlockRetries`. The spec defaults do not substitute
  for a live reading or a verified maximum for the card (§7 rule 6).
- When the PIN counter reaches zero the card demands the PUK: `UnlockRequired`
  becomes `sim-puk`, and the only unlock is `SendPuk(puk, new_pin)`, which
  also sets a new PIN [V: Sim.xml:35-42]. Wrong PUK entries count against a
  second counter, and the UNBLOCK PIN blocks after the tenth consecutive
  false presentation; a blocked UNBLOCK PIN leaves the card unusable and
  only the carrier can replace it [V: ETSI TS 102 221 v13.0.0, §11.1.13;
  on the phone this is visible as `UnlockRequired` `sim-puk` and shrinking
  `UnlockRetries`]. Upstream's owner already treats
  a wrong retry count ending in a PUK lock as the failure mode to design
  against [V: derekross/omamobile issue #51, D. Ross: "a wrong retry count
  could end in a PUK lock"].
- Whether MM retries a rejected PIN internally remains [I]. The mock in
  §8 checks the caller's behaviour only.
- But the `Sim` interface alone does not own every unlock attempt, so "no
  PIN is stored" does not mean "the sheet owns the SIM". Two other paths
  can send a PIN: `Modem.Simple.Connect` takes a `pin` property, and its
  documentation says a PIN-locked modem "may" be unlocked by that call
  [V: Simple.xml:41-56]; and NetworkManager's broadband modem, on
  activating a GSM connection over a SIM-PIN-locked modem, sends the
  profile's `gsm.pin` if there is one, and otherwise asks its secret agent
  for a PIN and sends that [V: NetworkManager 1.58.1,
  src/core/devices/wwan/nm-modem-broadband.c, `CONNECT_STEP_UNLOCK`]. A
  daemon-side attempt therefore needs no stored PIN at all. Making the
  sheet the only unlock path is a policy obligation, not a property of the
  stack: §7 rule 5.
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
2. **Keep PINs, PUKs, IMSIs, ICCIDs and IMEIs out of diagnostic output,
   logs, captures and the repo.** No runbook or plan may carry a literal
   PIN or PUK. Disable command, D-Bus and modem tracing for these checks.
   The runbook redaction grep is **not** a PIN
   safety net: it matches identifier labels (`iccid|imsi|msisdn`, serials,
   MACs), not secret values, so a PIN that reaches pasted output passes it
   unnoticed [V: STAGE-0-RUNBOOK.md:690-692 — every pattern in the
   expression is an identifier label or MAC]. Upstream's practice is the
   same: the SIM's PIN and PUK are "write[n] down, off the repository"
   [V: derekross/omamobile device/cheetah/MODEM-CLIENT.md, §1.4].
3. **The PIN never appears in process arguments.** `read -s` keeps a secret
   out of shell history and files, but expanding it into a command's option
   puts it in the process's argv, where other processes and any session
   trace or capture can read it [V: argv is exposed via ps(1) and
   /proc/<pid>/cmdline]. So a `read -s` prompt alone is not enough: any
   procedure this note recommends must hand the secret to its consumer by
   a channel other than argv. mmcli's SIM options accept the PIN only as a
   command-line argument [V: mmcli(1), §2.1], which is why §4.3 defers
   manual unlock instead of recommending one.

## 4. How the prompt reaches the user: polkit and the shell

### 4.1 What upstream already does

On devices that use `omamobile-mmd`, the bridge serves ModemManager's D-Bus
API from the device's modem daemon [V: upstream
`packages/omamobile-mmd/lib/mm_api.py:1-12`]. Upstream also has a real
ModemManager configuration [V: [Dodge modem README, lines 28–30](https://github.com/derekross/omamobile/blob/db15061356c18bee72b0b7eb46be94a660c6263c/device/dodge/modem/README.md#L28-L30)].

- Their bridge maps `SendPin`, `SendPuk`, `EnablePin`, `ChangePin` to
  ModemManager's polkit action `org.freedesktop.ModemManager1.Device.Control`,
  exactly as MM's own handlers do
  [V: derekross/omamobile packages/omamobile-mmd/lib/mm_api.py:93-109,
  against data/org.freedesktop.ModemManager1.policy.in.in per its header].
- Raven shipped the shell SIM PIN sheet and reports both SIM stacks in
  use [V: [Raven modem plan, lines 598–605](https://github.com/derekross/omamobile/blob/db15061356c18bee72b0b7eb46be94a660c6263c/device/raven/MODEM-PLAN.md#L598-L605)].
  The shipped sheet is a reuse candidate [I]. Its integration with real
  ModemManager on instantnoodlep remains unverified [I].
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
  So on the stock package an active session gets **no polkit password
  prompt for SIM unlock** — the sheet's own PIN entry would be the only
  authentication. Issue #177's scope line, though, asks for the unlock
  "behind an interactive polkit prompt", which the stock policy does not
  provide. Keeping the stock default or shipping a tightened polkit rule
  that makes the call prompt is a scope decision for the owner (D1); this
  note does not make it. Under either option the flow is the same: the PIN
  is a D-Bus method argument in memory, not a password typed into a polkit
  dialog.
- **The prompt surface.** Omarchy ships its own polkit authentication agent
  as a Quickshell plugin (`Quickshell.Services.Polkit`,
  /usr/share/omarchy/shell/plugins/polkit/PolkitAgent.qml) [V: omabook,
  omarchy 4.6.0-1; no hyprpolkitagent installed], and omamobile patches it
  so the on-screen keyboard stays usable above the prompt
  [V: derekross/omamobile packages/omamobile-omarchy/patches/0010 header].
  For SIM unlock, though, the polkit agent only appears if an action needs
  one; the sheet itself belongs to the shell, upstream-style: read
  `UnlockRequired`/`UnlockRetries` (open to every reader, no polkit), show
  the remaining count and apply rule 6 before collecting or sending a PIN.
  The PIN stays in memory as a D-Bus method argument
  [V: surface in §2; I that our shell gets a sheet with these
  properties — it does not exist yet, see §8].
- **Session state.** The PIN sheet must work from the lock screen when the
  session is otherwise locked, or the phone is a brick until an unlock —
  upstream's call card already draws over the lock via Hyprland
  `above_lock` [V: TELEPHONY-APPS-PLAN.md:8]. Lock-over-SIM-unlock on
  *this* shell is [I] until the sheet exists; §8.

### 4.3 When there is no sheet yet

Until a sheet or the D3 helper ships, bring-up uses a PIN-disabled SIM
(upstream's interim rule [V: TELEPHONY-APPS-PLAN.md:391; #51]).
There is **no compliant
manual fallback yet**: mmcli accepts the PIN only as a command-line option
[V: mmcli(1), §2.1], so any manual `mmcli --pin` exposes the secret in argv
(§3.3), and no procedure in this repo avoids that. Manual unlock is
therefore deferred until the sheet exists — or until an argv-safe helper
(a small tool calling `Sim.SendPin` with the secret only as a D-Bus
argument) is built; whether to build that helper early is the owner's call
(D3). Until then a PIN-enabled card does not go in the phone (§7 rule 3).

## 5. eSIM feasibility on the IN2023

### 5.1 Hardware: no built-in eUICC — an [I], with named ways to settle it

- OnePlus's own spec page for the 8 Pro lists "Dual nano-SIM slot" as the
  SIM capability and never mentions eSIM anywhere on the page
  [V: oneplus.com/uk/8-pro/specs, fetched 2026-12-05 — zero eSIM matches
  in the page source]. Third-party listings agree: dual nano-SIM (T-Mobile
  units single nano-SIM), no eSIM anywhere for the 8/8 Pro/8T generation
  [V: esimcompatibilitychecker.com, "OnePlus 15, 13, 12 eSIM: every
  flagship" listing, web search 2026-12-05; Wikipedia's OnePlus 8 article
  covers the 8 Pro's SIM variants and never mentions eSIM, fetched
  2026-12-05].
- Supporting inference from product shape: eSIM.me sells the 8 Pro an
  add-on *card* — "Equip your OnePlus 8 Pro smartphone with the eSIM.me
  Card" — a physical eUICC for the SIM slot, a product that would not
  exist if the phone had a built-in eSIM [V: esim.me/esim-for-OnePlus-8-Pro,
  fetched 2026-12-05; the inference from the product's existence is I].
- The IN2023 is the EU 8 Pro variant of this same hardware
  [V: README.md:22; docs/research/firmware-extraction.md:2-4].

So: **the absence of a built-in eUICC is an inference, [I] — strongly
supported, not checked.** None of the sources above is IN2023-specific
hardware documentation, and no one has run any check on this phone. Two
things would settle it: a variant-specific source (OnePlus's own IN2023
documentation), or an all-slot check on the device that enumerates every
slot and eUICC the modem exposes. The scope of §8 is the active `Sim` only.
A single `Sim.Eid` read does not settle it: `Eid` and `SimType`
describe the **current primary SIM** [V: Sim.xml — `SimType` is "whether
the current primary SIM is a ESIM or a physical SIM"], and on a
dual-capable device the active physical SIM reports an empty Eid whenever
the eUICC is not the slot MM exposes [I].

Independent of that question, this port's rule is a policy choice, not a
hardware claim: **physical nano-SIM only** (§7 rule 1). No eSIM, LPA or
subscription-activation work happens on this handset in this port under
either reading of the hardware; the software path below is recorded so it
is not researched twice.

### 5.2 Software, recorded so it is not researched twice

- ModemManager 1.24 knows eSIMs read-only: `Sim.Eid`, `Sim.SimType`
  ("whether the current primary SIM is a ESIM or a physical SIM"),
  `Sim.EsimStatus`, `Sim.Removability` (all since 1.20), but it has **no
  profile-management members** — download, enable, disable or delete are not
  in the API [V: Sim.xml:133-238; method list Sim.xml:23-80 and 133+ — no
  such methods]. MM is not an LPA.
- The free-software LPA is `lpac` (SGP.22 2.2.2). The app is AGPL-3.0-only,
  the QMI backend is MIT and the eUICC library has an LGPL-2.1-only option
  [V: github.com/estkme-group/lpac REUSE.toml and driver/apdu/qmi.c header].
  It has a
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
| lpac | 2.3.0-1 | AUR | LPA, PC/SC build [V: aur.archlinux.org RPC v5]; archlinuxcn also carries it [V: lpac docs/LINUX-DIST.md]. Component licences in §5.2. |

The phone is aarch64: the same audit has to be run against Arch Linux ARM
in the MODEM-M5-DELTA gate B container before anything is staged; ALARM
version numbers are [I] here (archlinuxarm.org package pages are not
scrape-friendly; gate B already owns this check
[V: MODEM-M5-DELTA.md:334]).

## 7. Policy

Adopt verbatim into the SIM/modem plan when one is written. Where a rule
references D1-D3 it holds under any of the options in *Decisions for the
owner* below:

1. **Physical nano-SIM only.** The built-in-eUICC absence is [I] with named
   settling checks (§5.1); under either outcome, no eSIM, LPA or
   subscription-activation work happens on this handset in this port.
   Gate C's "no eSIM/subscription activation" clause stays in the gate as a
   cheap invariant check.
2. **PINs and PUKs are never stored** — not in a NetworkManager profile
   (`gsm.pin` is forbidden), not in a file, not in a capture, not in the
   repo, and not in process arguments (§3.3). Unlock is interactive every
   time. The owner keeps the PIN and PUK on paper, off the repo.
3. **The SIM's PIN lock stays off for bring-up.** The first SIM-enabled
   session uses a card with PIN lock already disabled. A PIN-enabled card
   only goes in after the unlock
   sheet (rule 4) has shipped — or after an argv-safe helper exists (D3,
   the sole authorized exception in rule 5) — because no compliant manual
   unlock exists before that (rule 9).
4. **Unlock goes through ModemManager.** The shell reads
   `Modem.UnlockRequired` and `Modem.UnlockRetries`, shows an unlock sheet
   with the remaining retry count, and calls `Sim.SendPin` as the
   logged-in user, under polkit `org.freedesktop.ModemManager1.Device.Control`.
   Whether that action prompts interactively (issue #177's scope line) or
   stays at Arch's shipped `allow_active=yes` default is the owner's scope
   decision (D1); the sheet is identical under either. The PIN is never
   routed through the polkit agent's own password dialog; the sheet
   collects it and it exists only as a D-Bus call argument.
5. **The sheet is the only unlock path.** No NetworkManager GSM connection
   is activated while `Modem.UnlockRequired` is not `none` — NM asks its
   secret agent for a PIN and sends it even with nothing stored in the
   profile [V: nm-modem-broadband.c, `CONNECT_STEP_UNLOCK`, §2.2] — and
   nothing in this stack calls `Modem.Simple.Connect` with a `pin` property
   [V: Simple.xml:41-56]. No component but the sheet calls `SendPin` or
   `SendPuk` — the single explicit exception being the argv-safe helper if
   the owner commissions it under D3 before the sheet ships: that helper is
   then the sole authorized caller of `SendPin` in the sheet's place until
   the sheet exists (`SendPuk` stays sheet-only, rule 7), and it is bound
   by the same polkit action (rule 4) and preflight (rule 6).
6. **Require a full retry budget and a code the owner knows is correct
   for that SIM.** First read and show the remaining count for the
   required code from `UnlockRetries`. Stop before collecting or sending
   a code if the count is absent, unreadable or differs from the verified
   maximum for that card and code. Stop if the maximum itself is unknown.
   MM may omit counts [V: Modem.xml:1008-1018]. Confirm that the owner
   knows the current code for this SIM, then recheck the same SIM, lock
   state and full retry count immediately before any submission. Stop if
   anything changed or the code is uncertain. Allow one submission per
   user action and stop on rejection or ambiguous results. No retries,
   guessed codes or override for a reduced count.
7. **PUK is a separate, owner-held flow.** On `UnlockRequired = sim-puk` the
   sheet switches to PUK mode: PUK plus a new PIN entered twice, one
   attempt per action, no automation, and the same full-budget and
   known-code checks on the PUK (rule 6). PUK testing is synthetic only
   (§8). A permanently blocked card is a carrier replacement,
   not a recovery task.
8. **`EnablePin` and `ChangePin` follow the same rules** (same sheet, same
   authorization, no storage, and the full-budget and known-current-PIN
   checks in rule 6): enabling
   the PIN lock and changing the PIN are deliberate user actions with the
   retry count visible.
9. **Manual fallback: deferred, not defined.** No argv-safe manual unlock
   exists in the shipped tooling — mmcli accepts the PIN only as a
   command-line argument [V: mmcli(1), §2.1] — so this policy recommends
   no manual unlock procedure, and the PIN lock stays off (rule 3) until
   the sheet or an owner-commissioned argv-safe helper (D3) exists. If the
   owner commissions that helper, it takes the sheet's place as the sole
   authorized caller of `SendPin` (rule 5's exception) and is bound by the
   sheet's retry checks (rule 6).
10. **The eSIM stack is recorded, not built.** lpac-over-QMI/QRTR is the
    free-software profile path for QRTR devices with an eUICC; on this
    port it is reference material only (§5.2).

## Decisions for the owner

Choices this note deliberately does not make; the policy above is written
to hold under any of the options.

**D1 — polkit: interactive prompt or stock authorization.** Issue #177's
scope asks for unlocking "behind an interactive polkit prompt"; Arch's
shipped `modemmanager` policy authorizes `Device.Control` with
`allow_active=yes`, so an active session sends a PIN with no polkit dialog
(§4.2). Options:

- *Keep the stock permissive default.* One dialog (the sheet's PIN entry),
  no extra packaging. Cost: issue #177's prompt line is not met as
  written, and any process in an active session can attempt a PIN — the
  PIN itself is the only gate.
- *Tighten the action* (ship a polkit rule so `Device.Control` requires
  the account password for our user). A dedicated SIM action would require
  ModemManager to call that action.
  Meets #177. Cost: a second secret and dialog before PIN entry, a polkit
  rule to package and maintain, and the lock-screen-capable polkit agent
  must be verified for this flow (§8 item 3).

Everything else in this note holds under either option: same action, same
sheet, the PIN never in the polkit dialog.

**D2 — card for the SIM-present checks (§8 item 2).** The owner selects
the card and authorizes the separate read-only session. Gate C's first
discovery test remains SIM-free. Rejection, retry decrement and PUK
display are tested with a mock backend.

**D3 — interim unlock before the sheet ships.** No compliant manual
fallback exists today (rule 9). If a PIN-enabled card must go in before
the sheet, the options are: keep the PIN lock off until the sheet (no
work — the default this note assumes), or commission an argv-safe unlock
helper first (a small tool calling `Sim.SendPin` with the secret only as
a D-Bus argument; cost: new code, review and packaging). If commissioned,
the helper is the sole `SendPin` caller until the sheet ships (rule 5).
It must apply rule 6 in full. Rule 7 reserves `SendPuk` for the sheet.

## 8. Verification still open

1. **Offline package audit.** Gate B checks the ALARM aarch64 versions
   and build options for ModemManager, libqmi and libqrtr-glib
   [V: MODEM-M5-DELTA §6]. Record only package metadata.
2. **Live observations with owner approval (D2).** Gate C requires a
   SIM-free first discovery test and gate H stops on registration
   [V: MODEM-M5-DELTA §6, gates C and H]. The SIM-present session needs
   its own gate. Keep unlock submissions and GSM activation disabled
   throughout. Use an already PIN-disabled card for bring-up. If checking
   reporting in the locked state later, use a card already in
   `sim-pin` state after the rule 3 prerequisites are met. An observation
   with `UnlockRequired = none` cannot establish locked-state reporting.

   Begin each live check by reading the `sim-pin` entry in
   `Modem.UnlockRetries`. Stop if it is absent, unreadable or differs from
   the verified maximum for that card, or if the maximum is unknown.
   Then read `Modem.UnlockRequired` and, for the exposed-slot type check,
   `Sim.SimType` and `Sim.Eid`. Stop on an unexpected lock state. An
   empty EID and a physical SIM describe the exposed slot only (§5.1).

   Approve a redacted reader before running this check. Use individual
   D-Bus property reads on the selected modem/SIM. Allow only the four
   properties named above. Emit only the selected retry count, recognised
   lock and type labels, and EID presence as a boolean computed in memory.
   On failure emit only a fixed stop reason, never raw replies or errors.
   Do not use R3's `mmcli -m any`, which prints the equipment identifier
   [V: ModemManager 1.24.2, cli/mmcli-modem.c:371]. Also prohibit R3's
   private PIN command, full modem or SIM dumps, `GetAll`, unfiltered
   output, and command, D-Bus or modem traces. If the reader cannot
   enforce this output boundary, stop before running the check.
3. **Offline sheet/helper checks against a mock backend.** Isolate the
   mock from the real system bus and modem. With a synthetic full counter,
   have the mock reject one submission, decrement its own counter and
   return a synthetic error. Verify one call, the updated count and
   refusal to send again. Exercise missing and reduced counts, an unknown
   maximum and an unconfirmed code, all with zero submissions. Use a
   synthetic `sim-puk` state for the PUK display and use the mock for
   lock-screen keyboard entry with synthetic input. Record only outcomes,
   without input values or method arguments. Real ModemManager retry
   behaviour and lock-screen authorization remain [I].

---

*Offline note. Nothing here authorizes a command on the phone; device steps
belong to the gated runbooks in `device/instantnoodlep/`.*
