<!-- SPDX-License-Identifier: MIT -->
# Research: packaging the Nura userspace pieces for the Arch root filesystem

Task V8 (swarm wave 0, 2026-12-05). Audit section 10, "Overlap med vores eget
arbejde" → "Userspace på Arch". Offline research only: no phone, no builds,
nothing here is wired into an image. The draft PKGBUILDs live in
`packages/drafts/` and are pinned by URL and commit.

Evidence marks: **[V]** = checked against the cited source (file:line, API
call, command). **[I]** = inference still to verify on the device or in a
build.

## Source pins used throughout

- **NU** = `darknagel/oneplus-instantnoodlep-nura-unofficial` at commit
  `498f76983128d04bda7afde4b0954e427883ed0f` (2026-11-17), the HEAD of the
  read-only local clone `~/src/nura-ref/nura`. Raw files at
  `https://raw.githubusercontent.com/darknagel/oneplus-instantnoodlep-nura-unofficial/<NU>/<path>`
  were verified byte-identical to the local clone for the pinned files
  (sha256 compared, 2026-12-05) [V]. The clone has **no top-level LICENSE**
  [V: `git ls-files | grep -i licen` is empty]; licences below are per
  upstream project or per pmaports APKBUILD, and the loose Nura scripts
  carry no header at all (see per-row notes).
- Upstream component pins (tag → commit resolved via the project API on
  2026-12-05) [V]:
  - `linux-msm/hexagonrpc` tag v0.5.0 = `435ed1cd68e20f8a9fe4871233ed1f8ce7ccf9e8`
  - `hadess/iio-sensor-proxy` (gitlab.freedesktop.org) tag 3.9 = `0085ddf8ecb173a1c5fcf2344aa40e561125354f`
  - `camera/libcamera` (gitlab.freedesktop.org) tag v0.8.0 = `df8e348d64b4932a0676256ed24f0da3ee9438bc`
  - `gitlab.nura.eco/modem/81voltd` tag v1.2.0 = `7c0cd9442d71b55260c9917c89ebc4bd20e283a8`
  - `mobile-broadband/ModemManager` (gitlab.freedesktop.org) = `7f0bf17ab518cd78925cf7e53cc0d5c42f88b41a` (commit, as pinned by Nura's pmaports 0019)
  - `codeberg.org/DylanVanAssche/usb-signaller` tag v0.4.3 = `b37cdbdde50df02d7b551e9caba4ff15b12bad1d`
  - `wrobelda/qsee-supplicant` = `36e06680cf7f690fccbdcd07abc2a64c4bb061d8` (as pinned by Nura's pmaports 0092)
  - `wrobelda/libfprint` (goodix-qsee branch head used by pmaports 0093) = `430e24e538ba137b6edcfe2e1b3b8cc29c66fa6a`
  - `codeberg.org/DylanVanAssche/libssc` main = `61d3f4676e2bc88f2b1465bba8c411abd96d6764`
- Arch repo state checked 2026-12-05 via archlinux.org search API [V]:
  `libssc 0.4.4`, `iio-sensor-proxy 3.9`, `libcamera 0.7.2`,
  `modemmanager 1.24.2`, `libqmi 1.38.0`, `fprintd 1.94.5`, `libfprint` are
  in extra; `hexagonrpcd`, `81voltd`, `qsee-supplicant`, `usb-signaller`,
  `qrtr` are **not** in the official repos.

## Verdict table (one row per piece)

| Piece (Nura location) | Verdict for the Arch rootfs | Licence | Source pin | Depends on | Stays out |
| --- | --- | --- | --- | --- | --- |
| hexagonrpcd + libssc, sensors (`hexagonrpc-patches/`, pmaports 0004/0006) | **Package** `hexagonrpcd` (patched); **reuse Arch `libssc 0.4.4`**, no source patch needed — only a udev mount-matrix rule, which belongs in our device package | hexagonrpc GPL-3.0-or-later [V pmaports 0004 APKBUILD + upstream COPYING]; libssc GPL-3.0-or-later [V Alpine package] | hexagonrpc `435ed1cd…` (v0.5.0) + 5 patches at NU `498f769…`; libssc: Arch extra (fallback upstream `61d3f467…`) | build: meson, json-c, linux-headers; run: fastrpc kernel driver, udev, writable `/var/lib/hexagonrpcd` persist dir; `slpi-guard` unit | stock SLPI/SDSP firmware, libs, sensor config, proximity calibration — owner's own partitions at first boot, never in git |
| iio-sensor-proxy patch (`iio-sensor-proxy-patches/`, pmaports 0035) | **Package** as a patched rebuild of the same 3.9 Arch ships, built with `-Dssc-support=enabled`; conflicts/provides `iio-sensor-proxy` | GPL-2.0-or-later [V pmaports 0035 APKBUILD] | iio-sensor-proxy `0085ddf8…` (tag 3.9) + 1 patch at NU `498f769…` | dbus, udev, glib2, libgudev, polkit, **libssc** (Arch extra), meson | nothing device-specific; the accelerometer mount matrix goes into the device package's udev rules |
| libcamera patches (`libcamera-patches/` 0001–0016, pmaports 0008–0093) | **Packageable, with an ABI caveat**: Nura pins 0.8.0, Arch extra ships 0.7.2 — the whole camera stack (libcamera, PipeWire, IPA modules) must move together [audit §10 row 3]. [V] patch test 2026-12-05: 14 of the 16 clone patches apply to pristine v0.8.0 with `patch -p1` in filename order; 0008 and 0011 reject because they expect `quadBayer_` from the pmaports-only "Add quad-Bayer CFA layout support" patch (sha512 `47277fed…`, listed in Nura's pmaports 0008 source), which is not in v0.8.0 and not a file in the clone — that prerequisite must be sourced before landing | LGPL-2.1-or-later [V pmaports 0034 APKBUILD; libcamera files are LGPL] | libcamera `df8e348d…` (v0.8.0) + 16 patches at NU `498f769…` | meson, glib2, libyaml, udev, gstreamer/gst-plugins-base (gstreamer plugin), pipewire (libcamera:pipewire), py3 bindings | **pmaports 0055 tuning/statistics patch and all stock tuning tables (CCM/LSC from `com.qti.tuned.*.bin`) stay out** — provenance unresolved [V §10 licens-afsnit]; kernel sensor-register data in 0011/0042–0044 likewise |
| Modem helper scripts (`modem/`: `sdx55-gnss.py`, `sdx55-sim.py`, `modemstate.py`, `rfsd.py`, `efssave.py`, udev rules, modprobe + ModemManager drop-ins, `install.sh`) | **Partially packageable**: the portable runtime (Python stdlib + QRTR socket + udev + systemd + MM drop-in) goes into a `sdx55-modem` package; **the firmware/EFS import in `install.sh` stays out** — it `dd`s modem firmware, EFS, NV backup and DDR training data from the phone's own partitions | scripts carry **no licence header** [V: heads of all `modem/*` files] — clarification required before landing; do not assume a licence | each script/config at NU `498f769…` (raw URL per file) | python3, udev, systemd, ModemManager, kernel QRTR/MHI (kernel side, other wave) | `install.sh`'s partition reads (`modem_$SLOT`, `mdm1m9kefs1/2`, `mdm1oemnvbktmp`, `mdmddr`): private modem state + vendor firmware, owner-local step only, never in a package or image; EFS data handled by `rfsd`/`efssave` stays on the device |
| 81voltd + ModemManager/NM (`pmaports-patches/` 0019, 0041, 0069, 0086, 0087, 0089, 0090) | **Package** `81voltd` plus a patched `modemmanager-sdx55` (provides/conflicts `modemmanager`); NetworkManager itself stays Arch's | 81voltd GPL-2.0-or-later [V pmaports 0069]; ModemManager GPL-2.0-or-later AND LGPL-2.1-or-later [V pmaports 0019] | 81voltd `7c0cd944…` (v1.2.0) + inner patches from pmaports 0069/0087/0089 at NU `498f769…`; ModemManager `7f0bf17a…` + inner patches 0001–0006 from pmaports 0019/0041/0086/0090 at NU `498f769…` | 81voltd: libqmi (extra), qrtr (**not in Arch repos** [V] — needs an AUR-style draft or vendored `qrtr`), qmi-utils, modemmanager; MM: dbus, glib2, libmbim, libqmi, libgudev, polkit, ppp, mobile-broadband-provider-info | private EFS/NV/DDR and RAM dumps (kernel 0028–0030 territory) — the loader's policy of refusing them stands [V §10 overlap table, MODEM-M5-DELTA] |
| Call-audio routing (`modem/sdx55-callaudio.py`, `sdx55-callaudiod.py`) | **Packageable**, bound to the kernel Q6Voice/CS-Voice graph (kernel patches 0117–0137, not this wave); test the shell separately from Plasma per audit | **no licence header** [V] — clarify before landing | both scripts at NU `498f769…` | python3, alsa-lib, alsa-utils (`amixer`), ModemManager (`mmcli`), python-gobject (callaudiod D-Bus stand-in), session D-Bus | UCM mixer names are kernel-graph-bound; no echo cancellation exists upstream either [V modem/README.md] |
| usb-signaller (`usb-signaller-patches/`, pmaports 0080) | **Conditional**: the patch is portable Rust, but only lands if this rootfs runs usb-signaller as its single USB-role daemon — never two writers of the USB role [audit §10 row 7] | GPL-3.0-or-later [V pmaports 0080] | usb-signaller `b37cdbdd…` (v0.4.3) + 1 patch at NU `498f769…` | cargo, udev, dbus | nothing binary; integration decision (our own configfs gadget scripts vs usb-signaller) is open [I] |
| Fingerprint support (`fingerprint/`, pmaports 0092/0093) | **Package** `qsee-supplicant` (with RPMB/GPFS patches) and `libfprint-goodixoplus` (wrobelda fork + goodixoplus driver), on top of Arch `fprintd 1.94.5`; gated on the kernel QSEECOM/Goodix driver (0174–0222, other wave) and an RPMB security review | qsee-supplicant BSD-2-Clause AND BSD-3-Clause-Clear [V pmaports 0092]; libfprint fork LGPL-2.1-or-later [V pmaports 0093] | qsee-supplicant `36e06680…` + inner patches from pmaports 0092 at NU `498f769…`; libfprint `430e24e5…` + inner patch from pmaports 0093 at NU `498f769…`; driver sources also standalone at `fingerprint/libfprint-goodixoplus/` NU `498f769…` | qsee-supplicant: linux-headers (build), kernel QSEECOM driver (run); libfprint: glib2, gobject-introspection, libgudev, libgusb, pixman, openssl, meson; fprintd from extra | **everything in `fingerprint/tools/` stays out** (reverse-engineered request layout, Frida hooks) [V: `tools/optest.c` states the layout was reverse-engineered from Goodix userspace]; the Goodix TA `gfp9608.mbn` stays out of git/images — owner's own OTA/factory image at install time, hash-pinned [V fingerprint/image/README.md]; RPMB access needs its own review |
| System integration (`pmbootstrap`, `apk`, APKBUILD splits, UID 10000, firstboot) | **Not portable, do not package** — pacman, our `boot_b` packages and the ABL runbook cover the same functions [V §10 row 8] | n/a (MIT device package in pmaports) | n/a | n/a | all of it |

## Draft PKGBUILDs

`packages/drafts/` holds one draft per packageable piece, each with sources
pinned by URL and commit and real sha256 sums (computed 2026-12-05 from the
pinned URLs; Nura-side files verified against the local clone):

| Draft | Covers row |
| --- | --- |
| `packages/drafts/hexagonrpcd/PKGBUILD` | hexagonrpcd + slpi-guard + fastrpc udev rule |
| `packages/drafts/iio-sensor-proxy/PKGBUILD` | iio-sensor-proxy with ssc support |
| `packages/drafts/libcamera/PKGBUILD` | libcamera 0.8.0 + 16 patches, tuning excluded |
| `packages/drafts/81voltd/PKGBUILD` | VoLTE daemon + QRTR/retry patches |
| `packages/drafts/modemmanager-sdx55/PKGBUILD` | patched ModemManager for SDX55/QMAP/IMS |
| `packages/drafts/sdx55-modem/PKGBUILD` | modem helper scripts, udev rules, units (no firmware import) |
| `packages/drafts/sdx55-callaudio/PKGBUILD` | call-audio routing |
| `packages/drafts/usb-signaller/PKGBUILD` | patched usb-signaller |
| `packages/drafts/qsee-supplicant/PKGBUILD` | fingerprint QSEECOM supplicant + RPMB |
| `packages/drafts/libfprint-goodixoplus/PKGBUILD` | libfprint fork with the goodixoplus driver |

Nothing under `packages/drafts/` is referenced by
`tools/omamobile-localrepo-packages.tsv` or any image build; landing a draft
means moving it out of `drafts/`, adapting paths to Arch conventions and
adding it to the package list in a separate change.

## What must stay out (provenance limits, audit §10)

1. **Stock camera tuning tables** — pmaports 0055 (CCM/LSC matrices from
   `com.qti.tuned.*.bin`) and the sensor-register data in kernel patches
   0011/0042–0044. [V: §10 "Licens og ophav"; patch 0055 header names the
   stock tuning bins as source.]
2. **Reverse-engineered fingerprint tooling** — all of `fingerprint/tools/`
   (optest.c request layout reverse-engineered from Goodix userspace, Frida
   hooks, RPMB debug tools). The LGPL libfprint driver itself is a separate
   question and is not proven to contain decompiled code either way [V §10].
3. **Private modem state** — EFS/NV/DDR blobs, devcoredump EFS syncs, RAM
   dumps. Our loader explicitly refuses them [V §10 overlap table]; the
   `dd` steps in `modem/install.sh` stay an owner-local, on-device step.
4. **Vendor firmware** — SLPI/SDSP firmware+libs, sensor config from
   `vendor/odm`, proximity calibration, modem firmware, the Goodix TA. None
   in git or shared images; owner's own factory image/partitions at install
   time only [V AGENTS.md rule 8; §10; Nura's own `dsp-firmware.sh` and
   `oneplus-ota-fetch` fetch them from the phone's partitions or the
   hash-checked official OTA].

## Open questions before any draft lands

- Licence of the loose Nura scripts (`modem/*`, `sensors/*`): no header, no
  repo-level LICENSE [V]. Get the author's statement or reimplement; until
  then the drafts pin the files but the note records the gap.
- Version/ABI coupling: libcamera 0.8.0 vs Arch 0.7.2, ModemManager
  1.25.95-git vs Arch 1.24.2 — decide whether the image moves the whole
  stack or patches Arch's versions instead [I].
- `qrtr` userspace is not in Arch's repos [V] — needs its own draft (it is
  small, from kernel.org / msm.git) before 81voltd can run.
- usb-signaller vs our own configfs gadget scripts: pick one writer of the
  USB role [I].
- Fingerprint: RPMB listener (qsee-supplicant 0x2000) and the QSEE/TA chain
  need the security review already tracked for the kernel side [V §10
  fingerprint row].

## Verification done for this note (2026-12-05, offline)

- All upstream pins resolved tag→commit via the project APIs and the pinned
  archives downloaded and hashed; Nura-side raw files at NU `498f769…`
  verified byte-identical to the local clone (sha256) [V].
- `bash -n` passes on all ten draft PKGBUILDs [V].
- Real `patch -Np1` application tests against the pinned upstream tarballs
  (not dry-run) [V]:
  - hexagonrpc v0.5.0: all 5 Nura hexagonrpc patches apply in order.
  - iio-sensor-proxy 3.9: the claim/open patch applies.
  - usb-signaller v0.4.3: the host-role patch applies.
  - 81voltd v1.2.0: all 3 inner patches (extracted from Nura's pmaports
    0069/0087/0089 by the drafts' `extract_inner`) apply.
  - ModemManager `7f0bf17a…`: all 6 inner patches (pmaports 0019/0086/0090)
    apply.
  - qsee-supplicant `36e06680…`: both inner patches (pmaports 0092) apply.
  - libfprint `430e24e5…`: the goodixoplus inner patch (pmaports 0093) applies.
  - libcamera v0.8.0: 14/16 clone patches apply in filename order; 0008/0011
    need the quad-Bayer prerequisite (see table).
- `namcap` is not installed on this host, so no namcap output exists yet;
  run it where available before landing any draft.
- `scripts/trail-lite lint` passes, also with the new files as arguments
  (no private-data pattern matches).
