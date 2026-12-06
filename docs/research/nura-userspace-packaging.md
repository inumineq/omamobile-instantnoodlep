<!-- SPDX-License-Identifier: MIT -->
# Packaging Nura userspace for the Arch root filesystem

[V] Task V8 audits the components in §10, “Overlap med vores eget arbejde” →
“Userspace på Arch”. The checks below cover pinned sources, metadata and source preparation. No packages were built or installed.

## Source and verdict

[V] **NU** means
[darknagel/oneplus-instantnoodlep-nura-unofficial at 498f769](https://github.com/darknagel/oneplus-instantnoodlep-nura-unofficial/tree/498f76983128d04bda7afde4b0954e427883ed0f).
`git ls-tree` at that pin finds no repository-wide licence. Each retained
PKGBUILD records its full upstream commit, source URLs and SHA-256 values.
The dependency column lists the stack each draft targets or the dependencies a
held component would need if released.

| Piece | Verdict | Licence evidence | Source pin | Dependencies and gates |
| --- | --- | --- | --- | --- |
| HexagonRPC daemon and libssc | [V] Draft daemon with five source patches, a FastRPC udev rule and registry drop-ins. The [recipe](../../packages/drafts/hexagonrpcd/PKGBUILD) excludes the [SLPI guard and unit](../../packages/drafts/hexagonrpcd/HELD.md). | [V] GPL-3.0-or-later for daemon and rule (pinned `COPYING`, NU pmaports 0004), MIT device drop-ins (NU pmaports 0006). | [V] linux-msm/hexagonrpc `435ed1cd` (0.5.0), NU `hexagonrpc-patches/` and pmaports 0004/0006. | [V] Recipe uses json-c, Meson and Linux headers and ships a sysusers entry for `fastrpc`. The tmpfiles rule requires an owner-supplied registry at `/usr/share/qcom/sm8250/OnePlus/instantnoodlep/sensors/persist` (NU pmaports 0006). [I] Verify FastRPC, the Arch unit name and writable registry with owner-supplied SLPI/SDSP inputs. Reuse the Arch libssc package and handle the mount-matrix rule in the device package (NU pmaports 0006). |
| iio-sensor-proxy | [V] [Draft 3.9 rebuild](../../packages/drafts/iio-sensor-proxy/PKGBUILD) with SSC enabled and the claim/open fix. | [V] GPL-3.0-or-later (pinned `meson.build` and `COPYING`). | [V] hadess/iio-sensor-proxy `0085ddf8` plus NU `iio-sensor-proxy-patches/0001`. | [V] Recipe declares D-Bus, GLib, libgudev, libssc and systemd libraries. [I] Verify sensor claim and rotation. |
| libcamera | [V] [Draft 0.8.0](../../packages/drafts/libcamera/PKGBUILD) selects the simple pipeline and SoftISP IPA. It prepares with ten patches in numeric order, including 0012, which adds an optional AWB gain parameter independent of 0011. Patches 0008 and 0011 require quad-Bayer CFA support. The phase-detection series 0013–0016 is omitted because 0013 requires the grey-reference changes in 0011. Stock tuning (pmaports 0055) is excluded. | [V] LGPL-2.1-or-later AND BSD-2-Clause AND CC0-1.0 (pinned `COPYING.rst`, `src/ipa/{softisp,libipa}`, shader SPDX headers and installed `uncalibrated.yaml`). | [V] camera/libcamera `df8e348d` plus NU `libcamera-patches/` 0001–0007, 0009–0010 and 0012. | [V] Recipe declares libyaml, systemd libraries, OpenSSL and libglvnd. [I] Verify the staged install manifest and move ABI-dependent consumers such as PipeWire to the same camera stack before device testing. |
| 81voltd | [V] [Draft](../../packages/drafts/81voltd/PKGBUILD) with QRTR discovery and bearer retry changes. | [V] GPL-2.0-or-later (pinned `LICENSE` and source headers). | [V] modem/81voltd `7c0cd944` (1.2.0), three inner patches from NU pmaports 0069/0087/0089. | [V] Recipe declares libqmi, ModemManager, QRTR and qmi-utils. [I] Resolve Arch QRTR packaging and test carrier registration and IMS. |
| ModemManager and NetworkManager | [V] [Draft ModemManager](../../packages/drafts/modemmanager-sdx55/PKGBUILD) with six inner patches for SDX55 and the associated Nura fixes. The draft set carries no NetworkManager recipe. | [V] GPL-2.0-or-later AND LGPL-2.1-or-later (pinned `COPYING`, `COPYING.LIB` and source headers). | [V] ModemManager `7f0bf17a` plus inner patches from NU pmaports 0019/0086/0090. | [V] Recipe declares D-Bus, GLib, libmbim, libqmi, libgudev, Polkit, PPP and broadband provider data. [I] Verify Arch NetworkManager interoperability, QMAP and bearer ownership. |
| SDX55 modem helpers | [V] [Held](../../packages/drafts/sdx55-modem/HELD.md). This covers the private-state helpers and automatic hook as well as GNSS, SIM, modem-state and supporting configuration. | [V] Grant unestablished (NU `modem/`, no repository-wide licence). | [V] NU `modem/`. | [V] NU `modem/README.md` and `install.sh` describe Python, systemd, udev and QMI/QRTR integration. [I] Release conditions are in the hold note. |
| SDX55 call audio | [V] [Held](../../packages/drafts/sdx55-callaudio/HELD.md). | [V] Grant unestablished (NU `modem/sdx55-callaudio.py` and `modem/sdx55-callaudiod.py`). | [V] Both scripts at NU. | [V] The scripts use Python, ALSA and ModemManager/session D-Bus. [I] The Q6Voice/CS-Voice and UCM graph needs separate handset validation after the licence hold clears. |
| usb-signaller | [V] [Draft](../../packages/drafts/usb-signaller/PKGBUILD) preserves the controller-picked host role. | [V] GPL-3.0-or-later (pinned `Cargo.toml` and `LICENSE`). | [V] DylanVanAssche/usb-signaller `b37cdbdd` (0.4.3) plus NU `usb-signaller-patches/0001`. | [V] Recipe declares Cargo, Rust, D-Bus and udev. [I] Resolve offline Cargo dependencies and select a single USB-role writer. |
| QSEE supplicant | [V] [Draft](../../packages/drafts/qsee-supplicant/PKGBUILD) with GPFS and RPMB listener patches. | [V] BSD-2-Clause AND BSD-3-Clause-Clear (pinned `LICENSE`, `LICENSES/` and Debian copyright manifest). | [V] wrobelda/qsee-supplicant `36e06680` plus two inner patches from NU pmaports 0092. | [V] Recipe declares Linux headers and Make. [I] Verify the kernel QSEECOM ABI and review RPMB policy before using the listener. |
| Goodix libfprint driver | [V] [Held](../../packages/drafts/libfprint-goodixoplus/HELD.md) pending implementation provenance. | [V] LGPL-2.1-or-later notices in the pinned fork and Nura code. [I] The driver authors need to establish implementation provenance. | [V] wrobelda/libfprint `430e24e5` and NU pmaports 0093. | [V] NU `fingerprint/image/README.md` identifies fprintd, QSEE, RPMB and the Goodix TA. [I] Verify compatible dependencies and PAM only after provenance clearance. |
| Alpine system integration | [I] Keep the port's pacman and boot-slot workflow. | [V] NU pmaports 0006 records MIT for the Alpine device recipe. | [V] NU `updates/postmarketos` integration described in §10. | [V] §10 lists pmbootstrap, apk, APKBUILD splits, fixed UID and first boot as Nura-specific. |

## Excluded inputs

- [V] NU pmaports 0055 identifies stock OnePlus camera tuning as the source
  of its tables. §10 also identifies stock sensor-register data in kernel
  patches 0011 and 0042–0044. Neither is in the draft source arrays.
- [V] NU `fingerprint/tools/optest.c` describes reverse-engineered request
  layouts. The tools and the held Goodix driver are absent from draft inputs.
- [V] `MODEM-M5-DELTA.md` and the hold note cover EFS/NV/DDR, dumps and
  persistence. The draft set has no modem private-state handlers.
- [V] `AGENTS.md` rule 8 requires the owner's own factory image for vendor
  firmware. The source lists carry no proprietary firmware or calibration.

## Verification

- [V] `packages/drafts/check-drafts <cache>` ran
  `makepkg --printsrcinfo` and `SRCDEST=<cache> makepkg -o -A -d` on all
  seven recipes. The checker verified 26 cached patch files. Makepkg
  validated the pinned archives and applied the retained series. Libcamera
  0002 applied with fuzz. usb-signaller prepares without Cargo downloads.
- [V] The previous direct patch replay missed a failed libcamera 0013
  hunk and bypassed makepkg's source-directory setup. Round 2 reproduced
  both errors with the pinned sources. The current patch set excludes
  0013–0016 and resolves source paths inside the recipe functions.
- [V] `scripts/trail-lite lint` passes. `command -v namcap` finds no
  executable on the validation host.
- [I] Compilation, package contents, installation and runtime behavior
  remain unverified.
