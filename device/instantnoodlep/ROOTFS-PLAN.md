<!-- SPDX-License-Identifier: MIT -->
# ROOTFS-PLAN: a reproducible root filesystem for instantnoodlep

Plan, not code (AGENTS.md rule 6): the phone's root filesystem is today a
2026-11-16 image plus hand changes with no recipe in git, and rebuilding it
by hand costs 1-2 working days [V: audit 05, "Dom" 1-2 and "Hvis telefonen
blev slettet i morgen"]. This plan makes the rootfs a build output of this
repo plus a pinned upstream checkout, defines where every known hand change
lives instead, how the built image is tested offline, and a gated runbook
for comparing and later installing it on the phone.

- Date: 2026-12-05. Branch: `inumineq/sw-rootfs-plan`. Swarm package: rootfs
  plan (audit 05 A1/A2/A15 neighbours).
- Evidence marks: [V] = checked, with the source named; [I] = inference, with
  what would resolve it. Upstream citations are `derekross/omarchy-mobile` at
  `origin/main` = `4570f1cf` (clone `/home/inumineq/src/omarchy-mobile`,
  fetched 2026-12-05), written `U/…`. Audit citations are
  `/home/inumineq/claude/instantnoodlep/audit-2026-12-05/…`, written
  `audit 05`.
- Safety: nothing in this plan writes a partition by itself. Every flash or
  wipe step in §5 appears only in a gated block with exact command, Expect,
  Stop, Rollback and the owner's explicit go for that step (AGENTS.md
  rule 1). Never `super`, never any `_a` partition, never `vbmeta`
  [V: `device/instantnoodlep/device.conf` `UFS_RW="boot_b dtbo_b userdata"`;
  U/bin/omamobile:102-108,146-152 enforces the same shape].

## 1. What exists today

- [V] The phone runs Arch on `userdata` (ext4, grown to the partition by the
  initramfs), booted from `boot_b` (daily2 typec kernel, B5 success mark
  set) — state.md "The phone right now"; NOTES 2026-11-17 B2-B5.
- [V] The rootfs image is `omamobile-rootfs-instantnoodlep-2026.11.16` plus a
  personalized copy `~/android/build/m2/userdata.simg`; a second image was
  built 2026-11-17 from fork commit `c8d81668` but never flashed
  (audit 05 statusmatrix rows 1-2).
- [V] The build recipe for the 11-17 image is 4 unpushed local commits on
  `instantnoodlep-local`, with a personal e-mail in the author field, a
  gitignored key in `keys/instantnoodlep/`, and two private scripts
  (`firstboot-answers.sh`, `extract-firmware.sh` in
  `~/claude/instantnoodlep/`) — audit 05 rows 2-3 and "Blokeringer" 3.
- [V] The installed device package is 0.0.7 plus RTC files laid in by hand;
  `main` carries 0.0.10 — state.md; `packages/…/version`.
- [V] Upstream builds rootfs images with `tools/build-rootfs` in an ALARM
  container from `rootfs/packages.*` + the device descriptor's `PACKAGE` and
  `ROOTFS_PACKAGES`, and installs with `tools/install-phone`, which writes
  only slot-B boot images (checked against `UFS_RW`), `userdata` and
  `--set-active=b` — U/tools/build-rootfs header, U/tools/install-phone
  header, U/docs/RELEASES.md §6.

## 2. Every hand change known from repo notes, and where it lives instead

Destination classes: **package file** (in `packages/omamobile-device-instantnoodlep`,
installed inside the image by `build-rootfs` [V: U/RELEASES.md §6 "device
packages are installed, not only cached"]), **package dependency**
(`ROOTFS_PACKAGES` in the descriptor, pulled from the repos at build),
**upstream feature** (already in upstream's rootfs path), or **dropped**.

| # | Hand change on the phone today | Source | Lives instead |
| --- | --- | --- | --- |
| 1 | Root SSH authorized keys baked into the 11-16 `userdata.simg` copy | [V] NOTES 2026-11-16 night (M2 T3) | upstream feature: `omamobile-firstboot` `SSH_KEY` from `/etc/omamobile/firstboot.conf`, filled into the image placeholder at install [V: U/RELEASES.md §6.1; note: the key is deliberately not in the placeholder] + provision script (audit 05 A2) |
| 2 | usb0 networkd/NM files from package 0.0.2 baked into the image | [V] NOTES 2026-11-16 night (M2 T3) | package file: `20-usb-gadget.network` is in 0.0.10's `install` [V: `packages/omamobile-device-instantnoodlep/install:17`]; NM policy restoration is planned in row 16 [I] |
| 3 | `systemd-firstboot` masked from the debug shell on first boot | [V] NOTES 2026-11-17 B3 | package file: `/dev/null` mask in `install` [V]; upstream images mask it too [V: U/RELEASES.md §6 first-boot row] |
| 4 | Local build key `pacman-key --add` + `--lsign-key` on the phone | [V] NOTES 2026-11-17 night, earlier | upstream feature: `--local` images trust `keys/<codename>/public.asc` [V: U/tools/build-rootfs:119-120]; longer term the signed `[omamobile-local]` repo [V: LOCAL-REPO-PLAN §2-4] |
| 5 | Clock set over SSH (`date -u -s @…`) because the RTC boots at 1970 | [V] NOTES 2026-11-17 night, earlier | package file: `omamobile-rtc-offset` + five units in 0.0.10 [V: `install`]; NTP once Wi-Fi is up |
| 6 | `firstboot.conf` written over SSH by a laptop script; the script (`firstboot-answers.sh`) is private, not in git | [V] NOTES 2026-11-17 B4; audit 05 row 3 | planned repo tool `tools/instantnoodlep-firstboot` [I: audit 05 A3; implementation pending] + upstream feature: in-image 4096-byte placeholder filled by `rootfs/placeholders fill` before flash [V: U/RELEASES.md §6.1] |
| 7 | Kernel modules unpacked by hand into `/usr/lib/modules/<release>` (K2, K3 sets) | [V] NOTES 2026-11-17 early morning / midday | upstream feature: `KERNEL_OUT/modules-<release>.tar.zst` baked into the image [V: U/tools/build-rootfs:149-152]; on-phone refresh `bin/omamobile modules-push` [V: U/bin/omamobile usage] |
| 8 | `qcom/sm8250/OnePlus/instantnoodlep/a650_zap.mbn` from the owner's OTA placed on the rootfs by hand | [V] NOTES 2026-11-17 early morning | provision step, never in git or the image: `firmware.map` + extractor from the owner's own OTA (audit 05 A3/A10) [V: AGENTS.md rule 8; `device/instantnoodlep/firmware.map` header "Names only"] |
| 9 | `linux-firmware-qcom` installed by hand; rootfs only carried `linux-firmware-other` | [V] NOTES 2026-11-17 early morning; audit 05 "Firmware på telefonen" | package dependency: `ROOTFS_PACKAGES` — the fork descriptor had `"linux-firmware-qcom linux-firmware-atheros"`, the repo's has only `"vulkan-freedreno"` [V: audit 05 row 2; `device.conf`] — restore in §3 step 0 |
| 10 | Mesa freedreno/Turnip `1:26.2.4-1.5` via `pacman -U` (rollback copies kept), uwsm env.d switch added by hand, `LIBGL_ALWAYS_SOFTWARE=1` commented out in the user's `env-hyprland` | [V] NOTES 2026-11-17 day | package dependency `ROOTFS_PACKAGES="vulkan-freedreno"` [V: `device.conf`] once upstream PR #500/#1140 land [V: audit 05 row 11]; until then `--import` of the local Mesa archives [V: LOCAL-REPO-PLAN §3]; the uwsm switch is already a package file [V: `install` `uwsm/env.d/90-…`] |
| 11 | Device package 0.0.3→0.0.7, shell `0.2.133-1.3`, settings `0.1.3-1` installed as loose unsigned archives with `pacman -U` | [V] NOTES 2026-11-17 night, earlier; state.md; MORNING-PKG-RUNBOOK | upstream feature: package installed inside the image at build [V: U/RELEASES.md §6 decision 6]; interim: signed `[omamobile-local]` repo via `tools/omamobile-localrepo` [V: LOCAL-REPO-PLAN §2-4; `tests/localrepo.sh`] |
| 12 | RTC offset helper and units from #151 laid in by hand on top of 0.0.7 | [V] state.md "The phone right now" | package file: 0.0.10 owns `omamobile-rtc-offset` + units [V: `install`] |
| 13 | Wi-Fi power save change (0.0.9, #153; 212 → 130 mA measured) | [V] state.md; audit 05 row 5 | package file: `NetworkManager/zz-omamobile-instantnoodlep-wifi-powersave.conf` [V: `install`] |
| 14 | UFW blocks SSH on `wlp1s0` (phone-side firewall state) | [V] state.md | upstream feature: firstboot sets ufw SSH on `usb0` [V: U/RELEASES.md §6 first-boot row] |
| 15 | BT public address set with `btmgmt public-addr` by hand | [V] state.md M5 Wi-Fi/BT; NOTES 2026-11-17 night | package file: `udev/80-omamobile-bt-public-addr.rules` + `omamobile-bt-public-addr@.service` + helper [V: `install`] |
| 16 | Fork 0.0.3's `10-omamobile-storage.rules`, `10-omamobile-watchdog.conf` and NM `usb0` conf; [I] pacman deleted them at the 0.0.3→0.0.6 upgrade | [V] audit 05 row 6 (files exist in fork `c8d81668`; absent from `install` on `main`) | package file again (audit 05 A5): restore the NM `usb0` policy [I: pending package change; only NM Wi-Fi powersave is installed today, `packages/omamobile-device-instantnoodlep/install:16-17`]; upstream requires the storage rule in Arch [V: U/CONTRIBUTING.md:90]; the watchdog drop-in is covered by `systemd.watchdog_sec=20` on the cmdline [V: `device.conf` `VENDOR_CMDLINE`] |
| 17 | `systemd-vconsole-setup.service` masked (hung two boots 2026-11-18) | [V] NOTES 2026-11-18 | package file: mask in `install` [V] |
| 18 | Per-user profiles (Chromium mobile profile, Foot, app scaling) from 0.0.6/0.0.7 | [V] audit 05 row "Brugerprofiler" | package files: `chromium/`, `scaling/`, mobile-profile service [V: `install`] |

Dropped, deliberately:

- [V] The personal e-mail in the author field of the 4 unpushed fork commits
  (audit 05 row 2) — dropped; AGENTS.md rule 4a. Rebuilding happens on a
  fresh branch with the noreply identity.
- [V] Baking package files into the image by hand (rows 2-3) — superseded by
  the package owning them and `build-rootfs` installing the package
  [V: U/RELEASES.md §6].
- [I] The fork's split `ROOTFS_PACKAGES` vs the repo's — one descriptor value
  in the overlaid `device/instantnoodlep/device.conf` (§3 step 0); the fork
  branch itself is not reused.

## 3. Build recipe: upstream's rootfs path + this repo

Run on a laptop (omabook) with Docker + qemu-user. [I] Network access
is required for the initial clone and any uncached build inputs;
no phone is touched [V: U/tools/build-packages header "without a phone"].

Pins:

- [V] Upstream clone at `c4623572be1c141d602cf99a83ae0bf9e3eea09c` — our
  recorded pin (LOCAL-REPO-PLAN §3, DEVICE-PACKAGE-PLAN). Upstream
  `origin/main` was recorded as `4570f1cf` [V: audit 05,
  `gh api compare`]; repinning is a separate decision (audit 05 spørgsmål 4),
  this plan pins, it does not chase.
- [V] This repo at the branch being built (`inumineq/sw-rootfs-plan` now).
- [V] Kernel: our fork's pinned daily commit, built with clang/LLD 23.1.3
  locked (AUDIT.md "Tværgående fund"); release string e.g.
  `7.3.0-rc6-instantnoodlep-k3-daily2-qce-gmu-typec` [V: state.md].
- [V] ALARM container pinned by digest, as in LOCAL-REPO-PLAN §3
  (`alarm-aarch64:20260805-42a4eeaa`) [V: MORNING-PKG-RUNBOOK artefacts];
  upstream pins its build container by digest too [V: U/RELEASES.md §9].

Steps:

```sh
B=$HOME/orca/build-out/rootfs          # private build root, outside git
U=$B/upstream
R=/absolute/path/to/this/repo/checkout  # replace with the actual absolute path
git clone https://github.com/derekross/omarchy-mobile.git "$U"
git -C "$U" checkout c4623572be1c141d602cf99a83ae0bf9e3eea09c
# Overlay our device tree and package (the only two paths that may differ):
cp -a "$R/device/instantnoodlep"            "$U/device/instantnoodlep"
cp -a "$R/packages/omamobile-device-instantnoodlep" "$U/packages/"
git -C "$U" status --porcelain             # Expect: only those two paths
cd "$U"

# 0. Descriptor fixes first (edit $U/device/instantnoodlep/device.conf, and
#    keep the repo copy identical — tests/instantnoodlep-device-conf checks):
#    ROOTFS_PACKAGES="vulkan-freedreno linux-firmware-qcom linux-firmware-atheros"
#    [V: fork c8d81668 had the two linux-firmware names, audit 05 row 2]
#    No BOOT_METHOD key: upstream then falls back to android-v4 (Pixel)
#    [V: audit 05 row 13; U/bin/omamobile:116] — fine for building; the
#    install path stays manual (§5), not upstream install-phone, until a
#    Qualcomm-appropriate key exists [I].

tools/local-key-init instantnoodlep        # keys/instantnoodlep/, gitignored, private
tools/fetch-published out/instantnoodlep/published
    # signed upstream set, every package verified against the signed index
    # [V: U/tools/fetch-published header]
tools/build-packages --local instantnoodlep \
    --import out/instantnoodlep/published \
    packages/omamobile-device-instantnoodlep
    # -> out/instantnoodlep/repo/aarch64; upstream packages keep their
    # signatures, ours carry the local key [V: U/tools/build-packages --local]
    # Mesa/Hyprland/libcamera build only when named [V: U/tools/build-packages SLOW];
    # until upstream #500/#1140 land, --import the local 1:26.2.4-1.5 Mesa
    # archives built per LOCAL-REPO-PLAN §3 [V: audit 05 row 11]

# Kernel modules: build our kernel fork at the pinned commit (offline recipe,
# commit e395489) so KERNEL_OUT has include/config/kernel.release and
# modules-<release>.tar.zst [V: U/tools/build-rootfs:149-152 requires both;
# the equivalent of U/bin/omamobile modules]
KERNEL_OUT=$B/kernel-out
DEVICE=instantnoodlep KERNEL_OUT=$KERNEL_OUT tools/build-rootfs \
    --local instantnoodlep --channel local \
    --allow-missing "linux-omamobile"
    # -> out/instantnoodlep/omamobile-rootfs-instantnoodlep-<ver>-aarch64.img.zst
    #    + .sha256 + .MANIFEST [V: U/tools/build-rootfs header]
    # --local defaults DEVICE to the name and refuses a mismatch
    # [V: U/tools/build-rootfs:111-118]; --channel local is the --local default
    # [V: :111], the image's [omamobile] then points at its own repo copy
    # [V: U/build-rootfs header]; the phone switches channels later with
    # omamobile-update [V: U/build-rootfs --channel docs]
    # --allow-missing linux-omamobile: our kernel is not upstream's
    # linux-omamobile, the modules come from KERNEL_OUT's tarball instead
    # [V: U/build-rootfs header]
```

What the image contains and does not: pacstrap of `rootfs/packages.base`
(Arch base, sshd, NetworkManager, ufw, SDDM, Omarchy), Omarchy's own list
minus `rootfs/packages.omarchy-skip`, `rootfs/packages.omamobile`, the device
package and `ROOTFS_PACKAGES`, the `[omamobile]` repo copy, the kernel
modules, firstboot placeholders; no user, no SSH/host keys, no pacman
keyring, `/etc/machine-id` contains `uninitialized`, no
`/var/lib/dbus/machine-id` or `/var/lib/systemd/random-seed`, label
`omamobile-root` [V: U/tools/build-rootfs header; U/RELEASES.md §6;
U/rootfs/build-inside:230-234 at c4623572]. Firmware is **not** in the image:
it is extracted from the owner's own OTA at provision time per `firmware.map` (audit 05
A3/A10), and `linux-firmware-*` comes in as a package dependency [V: row 8-9
above; AGENTS.md rule 8].

Acceptance for the first build (audit 05 A1): `zstd -t` + `sha256sum -c` pass,
and the package list in the new `MANIFEST` diffed against the 2026-11-17
`out/instantnoodlep/…MANIFEST` on omabook is explained line by line [V: that
MANIFEST exists, audit 05 row 2].

## 4. Testing the built image offline

Host: omabook (x86_64 [I: `uname -m` not re-run here]); aarch64 binaries run
under `qemu-aarch64-static` via binfmt [I: binfmt registration is a host
setup step].

1. **Archive checks** [V commands]: `zstd -t` the image, `sha256sum -c` the
   `.sha256` from its containing directory (see I1), confirm the `.MANIFEST` names device `instantnoodlep` and the
   kernel release [V: U/RELEASES.md §6: per-device image, MANIFEST names the
   device and the installer refuses a mismatch].
2. **Unpack**: `zstd -dc …img.zst > …img`; `blkid` Expect `TYPE="ext4"`
   `LABEL="omamobile-root"` [V: U/tools/build-rootfs header]; mount loop
   read-only at `$ROOT`, or `debugfs -R "rdump / $ROOT"` if loop mounting is
   unavailable [I: debugfs path per U/build-rootfs's own use of debugfs].
   Set `TMPDIR` outside `$ROOT` — the drift tool refuses otherwise
   [V: `tools/instantnoodlep-drift` `--root` checks].
3. **chroot checks** (under qemu-user): `pacman -Q` count and names match the
   MANIFEST [I: exact equality check to write]; `pacman -Q
   omamobile-device-instantnoodlep` = the built version [V expected];
   `pacman -Qkk omamobile-device-instantnoodlep` reports no missing/changed
   payload [I: first run decides]; Expect `/etc/machine-id` contains
   `uninitialized`, no `/var/lib/dbus/machine-id` or
   `/var/lib/systemd/random-seed`, no `/root/.ssh`, root locked, and
   placeholders present as 4096-byte blocks [V: U/rootfs/build-inside:229-234
   at c4623572; U/tests/rootfs-smoke:189 at c4623572; U/RELEASES.md §6.1].
4. **Repo tests on the host**: `packages/omamobile-device-instantnoodlep/test/all`
   (needs `shellcheck`, present on omabook [V: `which shellcheck` here];
   it stops where shellcheck is missing [V: audit 05 row 5]),
   `tests/instantnoodlep-device-conf`, `tests/instantnoodlep-drift`,
   `tests/localrepo.sh`, and upstream's `tests/all` + `tests/rootfs-smoke`
   in `$U` [V: U/RELEASES.md §9 lint row].
5. **Drift against the image** — the tool's offline mode
   [V: `tools/instantnoodlep-drift` usage/`--root` path]:

   ```sh
   tools/instantnoodlep-drift --ref <build-ref> \
     --private-report <gitignored path, e.g. under captures/> --root "$ROOT"
   ```

   Expect [I: verify on the first build]: exit 1, with only
   `DRIFT unowned generated …` lines for generated paths such as CA/locale/depmod
   output [V: `tools/instantnoodlep-drift` `generated_paths`], plus
   informational enabled-link lines. The public output drops
   the internal `Q` tag, and any `DRIFT ` line sets exit 1; `No drift`
   appears only at exit 0 [V: `tools/instantnoodlep-drift:416-423,568-581`].
   If there are no generated-path lines, exit 0 with `No drift` also passes.
   Stop on any other `DRIFT ` line or any exit status other than 0 or 1.
   Expect no `Home inventory` line on the fresh image [I: no user in the
   image; V: `tools/instantnoodlep-drift:421-423` emits the line only for a
   nonzero count].
   An unstamped install reports `Installed package commit unavailable`;
   a `DRIFT package-commit` line requires a readable regular stamp file
   and a mismatch when the baseline has no stamp [V: drift tool:101,299-306;
   `packages/omamobile-device-instantnoodlep/install` has no commit stamp].
   Against the phone today the same tool over `--ssh root@172.16.42.1` shows the real drift:
   package-version 0.0.7 vs `main`'s 0.0.10, hand-placed files as
   `unowned`/`local-change` [V: state.md for the versions; I: exact rows
   until the T1 census, audit 05 T1].
6. **Boot test**: `systemd-nspawn -D "$ROOT" --boot` under qemu-user, Expect
   `multi-user.target` reached (audit 05 A15) [I: not yet run on this
   image]. A full-system QEMU boot with our SM8250 kernel on the `virt`
   machine is not expected to get far (no SM8250 drivers in `virt`'s DT)
   [I] — do not claim it; the phone or nspawn is the boot evidence.

## 5. Gated phone runbook: compare, then install

Roles per AGENTS.md rule 1: the agent runs read-only steps; every write step
below has its own **OWNER GO**; screen steps are the owner's. This runbook
covers only `userdata` (slot B and `boot_b` already run our kernel
[V: state.md `current-slot: b`]). A from-stock install is a different,
already-gated path: STAGE-0-RUNBOOK + BRINGUP-M1b-PLAN B0-B5 [V: both
exist in `docs/runbooks/` and `device/instantnoodlep/`]; do not improvise it
here.

### G0. Preconditions (all must be true before any go)

- [I] T2 backup must exist before any go: tar of the phone's `/etc`,
  `/home`, Wi-Fi profiles and BT state over USB SSH to omabook, with sha256
  and a test extraction. No backup was recorded at the audit date
  [V: audit 05 T2 and "Blokeringer" 1].
- [V] Restore assets R1-R5 (full OTA + MSM package) are on the laptop
  [V: state.md milestone Stage 0; `docs/runbooks/RESTORE-ASSETS.md`].
- [V] The rollback `boot_b` image is identified
  [V: state.md: `~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img`].
- [I] The built image must pass §4; record its `.sha256` and MANIFEST
  before the first go.

### C1. Compare, read-only (agent; phone on, USB cable)

```sh
tools/instantnoodlep-drift --ref origin/main \
  --private-report captures/2026-12-XX/compare.private --ssh root@172.16.42.1
```

- Expect: a report listing today's drift (package-version 0.0.7 vs 0.0.10,
  hand files as `unowned`/`local-change`/`missing`) [V: tool exit 1 on
  `DRIFT ` lines; state.md for the versions; I: exact rows until run].
  The private report path must be gitignored inside a worktree
  [V: drift tool's check-ignore rule]; `captures/` is [V: AGENTS.md rule 4].
- Stop: none (reads only). Rollback: none needed.
- Then diff that against the offline report from §4.5 (`--ref <build-ref>
  --root $ROOT`): every row must be either fixed by the new image or listed
  as a known hand change from §2. [I] until both reports exist.

### I1. Install the built rootfs (one fastboot session; OWNER GO per write)

Laptop first (no phone write). The `.sha256` beside the archive covers the
`.img.zst`, not the decompressed image [V: §3 build output `.img.zst` +
`.sha256` + `.MANIFEST`, U/tools/build-rootfs header], and the placeholder
fill below modifies the image — so verify the `.zst` first, decompress,
fill, convert to sparse format, then record and verify a new sha256 of
the final flash artifact:

The following proposed commands [I] run from `$U` in the same shell as
§3, with `$R` set to the absolute path of this repository. Replace `<ver>`
with the built version. Upstream records a bare basename in the checksum
file [V: U/tools/build-rootfs:191 at c4623572]. Stop on any command failure;
execute the blocks in order and review each check before continuing.

```sh
mkdir -p "$R/captures"
CAPTURE=$(mktemp -d "$R/captures/rootfs-install.XXXXXXXX")
# 1. Verify the .zst against its own .sha256 BEFORE decompressing
(cd out/instantnoodlep && sha256sum -c omamobile-rootfs-instantnoodlep-<ver>-aarch64.img.zst.sha256)
zstd -dc out/instantnoodlep/omamobile-rootfs-instantnoodlep-<ver>-aarch64.img.zst \
  > "$CAPTURE/rootfs.img"
# 2. Fill the firstboot placeholder from the planned tools/instantnoodlep-firstboot output
#    (password only as sha512-crypt hash; no secret in any image) — U/RELEASES.md
#    §6.1 `rootfs/placeholders fill` [V]. This changes the image, so the .zst's
#    .sha256 no longer applies to "$CAPTURE/rootfs.img".
```

[V: `tools/instantnoodlep-firstboot` is absent in this checkout.] Stop here
until that tool and the fill procedure are available and the populated
placeholder has been verified offline [I]. After filling, convert to Android
sparse format using `img2simg` (required on the laptop for this runbook),
following upstream's optional conversion [V: U/tools/install-phone:1205-1208 at
c4623572]. Hash the actual sparse file to be flashed.

```sh
img2simg "$CAPTURE/rootfs.img" "$CAPTURE/rootfs.simg"
# 3. Record a NEW sha256 of the final filled image — private capture,
#    gitignored, never in git [V: .gitignore `captures/`; AGENTS.md rule 4]:
sha256sum "$CAPTURE/rootfs.simg" > "$CAPTURE/rootfs-filled.sha256"
sha256sum -c "$CAPTURE/rootfs-filled.sha256"
# Remove the temporary raw image only after successful conversion and hash check.
rm -f -- "$CAPTURE/rootfs.img"
```

Fastboot session (same shell, read-only before the go). Capture both streams
[V: STAGE-0-RUNBOOK B2; scripts/stage0-collect.sh:49]. Compare slot and
partition keys only, using sorted snapshots [I: proposed comparison]; full
captures stay private. Each snapshot must contain current-slot, both slots'
successful, unbootable and retry-count keys, and partition-size and
partition-type lines. The proposed helper [I] checks these keys in each
sorted snapshot. Stop on missing keys or a failed command.

```sh
check_snapshot() {
  local snapshot=$1 key
  for key in current-slot slot-successful:a slot-successful:b \
    slot-unbootable:a slot-unbootable:b slot-retry-count:a slot-retry-count:b; do
    grep -qE "(^|[[:space:]])${key}:[[:space:]]*[^[:space:]]" "$snapshot" || return 1
  done
  grep -qE '(^|[[:space:]])partition-size:[^:[:space:]]+:[[:space:]]*[^[:space:]]' "$snapshot" || return 1
  grep -qE '(^|[[:space:]])partition-type:[^:[:space:]]+:[[:space:]]*[^[:space:]]' "$snapshot" || return 1
}

fastboot devices
fastboot getvar current-slot              # Expect: b
fastboot getvar slot-successful:b         # Expect: yes (B5 set)
fastboot getvar all > "$CAPTURE/getvar-all.before" 2>&1
grep -E 'slot-|current-slot|has-slot|partition-' "$CAPTURE/getvar-all.before" \
  | LC_ALL=C sort > "$CAPTURE/slot-partition.before"
check_snapshot "$CAPTURE/slot-partition.before"
sha256sum -c "$CAPTURE/rootfs-filled.sha256"
```

**OWNER GO 1** only after the before snapshot and checksum pass:

```sh
fastboot flash userdata "$CAPTURE/rootfs.simg"    # ERASES userdata
```

Read back before rebooting:

```sh
fastboot getvar all > "$CAPTURE/getvar-all.after" 2>&1
grep -E 'slot-|current-slot|has-slot|partition-' "$CAPTURE/getvar-all.after" \
  | LC_ALL=C sort > "$CAPTURE/slot-partition.after"
check_snapshot "$CAPTURE/slot-partition.after"
diff "$CAPTURE/slot-partition.before" "$CAPTURE/slot-partition.after"
```

- Expect: `flash` OKAY (ABL writes userdata in a background thread; the next
  command waits for it [V: NOTES 2026-11-16 M2 T3, Q/FastbootCmds
  SparseImgFlashThread]); the filtered before/after `diff` is empty [I: verify
  slot and partition stability in the read-back]. Only then `fastboot reboot`.
- Stop: any FAILED; any `sha256sum -c` mismatch; incomplete snapshot; any line
  in the filtered before/after `diff` — do not reboot, owner decides.
- Rollback: **OWNER GO 2** for
  `fastboot flash userdata ~/android/build/m2/userdata.simg`, then repeat the
  snapshot comparison and reboot only on success. [I] This 2026-11-16 image
  would lose later state; verify G0's backup and plan its restoration before
  the first wipe. Never let the phone boot slot A to recover: one stock boot
  reformats an ext4 `userdata` to f2fs [V: NOTES 2026-11-16 night, M2 T4].

### I2. First boot (agent reads; owner at the screen if anything asks)

- Expect: initramfs grows the labelled root to the whole partition
  [V: U/RELEASES.md §6 grow_root, label check], no `systemd-firstboot`
  questions (masked in the image and by the package [V: U/RELEASES.md §6;
  `install`]), sshd on usb0 `172.16.42.1` [V: state.md network row].
- Stop: boot stops in recovery/debug shell, or `systemctl is-system-running`
  is not `running`/`degraded` over SSH — diagnose from the debug shell
  (`systemctl --failed`, `journalctl -b`) [V: BRINGUP-M1b-PLAN B3 pattern];
  do not flash anything as a "fix".

### I3. Provision the new root (agent over SSH; OWNER GO per transaction)

- Firmware from the owner's own OTA per `firmware.map` via the repo
  extractor (audit 05 A3/A10) — pushed to `/usr/lib/firmware`, never into
  git [V: AGENTS.md rule 8]; `linux-firmware-qcom`/`-atheros` are already in
  the image via `ROOTFS_PACKAGES` [V: §3 step 0].
- If any package still needs the local repo: key + `[omamobile-local]`
  section per LOCAL-REPO-PLAN §4 steps 2-4, each transaction after an
  OWNER GO [V].
- User, hostname, timezone, Wi-Fi, ufw-on-usb0: via the filled
  `firstboot.conf`/`omamobile-firstboot` [V: U/RELEASES.md §6] or the repo
  provision script (audit 05 A2) once it exists [I: A2 not landed yet].

### I4. Verify after install (agent, read-only)

```sh
tools/instantnoodlep-drift --ref <build-ref> \
  --private-report captures/2026-12-XX/after.private --ssh root@172.16.42.1
pacman -Q | wc -l        # compare with the image MANIFEST
```

- Expect [I: first run]: exit 1, with only `DRIFT unowned generated …`
  lines, plus informational enabled-link and home-inventory lines. Exit 0
  with `No drift` also passes if there are no generated-path lines. An
  unstamped install reports `Installed package commit unavailable`
  [V: §4.5]. `pacman -Q` matches the MANIFEST [I: first run]. Record the
  run in NOTES.md.
- Stop/Rollback: any other `DRIFT ` line or exit status other than 0 or 1
  stops acceptance. Diagnose the reported discrepancy before continuing.
  For a changed or missing package-owned path, reinstall that package from
  the in-image repo (`pacman -S <name>`, OWNER GO) or roll back the whole
  root with I1's rollback.

### I5. Only if `boot_b` itself changes (separate gate — not part of this install)

Two steps, each with its own **OWNER GO** for that step only.

**I5a. Flash the new `boot_b`.** [I] Before the gate, record the absolute
path of the actual boot image packed from the §3 kernel build, its full
64-character SHA256 recorded when that image was built, and the complete
kernel release. The artifact directory and kernel release are separate
names [V: state.md "The phone right now":
`~/android/build/k3-daily2-qce-gmu-typec/boot-daily2-qce-gmu-typec.img`,
release `7.3.0-rc6-instantnoodlep-k3-daily2-qce-gmu-typec`]. Replace all
three quoted values below with the actual values before executing. Stop
if the build-time image hash or exact path is unavailable. Agent, reads
only, before the go:

```sh
BOOT_IMAGE='/absolute/path/to/actual/boot-image.img'
BOOT_SHA256='<full build-time SHA256 of that boot image>'
BOOT_RELEASE='<complete kernel release from the build>'
printf '%s  %s\n' "$BOOT_SHA256" "$BOOT_IMAGE" | sha256sum -c -
# Stop on any mismatch or failed check.
fastboot getvar current-slot        # Expect: b
fastboot getvar slot-successful:b   # Expect: yes (B5 set)
fastboot getvar slot-unbootable:b   # Expect: no
fastboot getvar slot-retry-count:b   # recorded
fastboot getvar slot-successful:a    # recorded
fastboot getvar slot-unbootable:a    # recorded
fastboot getvar slot-retry-count:a   # recorded
```

**OWNER GO for I5a only:**
`fastboot flash boot_b "$BOOT_IMAGE"`

Agent, reads only, after:

```sh
fastboot getvar current-slot        # Expect: b
fastboot getvar slot-successful:b   # Expect: no — the flash clears the B5 mark
fastboot getvar slot-unbootable:b   # Expect: no
fastboot getvar slot-retry-count:b   # Expect: 7
fastboot getvar slot-successful:a    # Expect: unchanged
fastboot getvar slot-unbootable:a    # Expect: unchanged
fastboot getvar slot-retry-count:a   # Expect: unchanged
```

- Expect: `Sending 'boot_b'` … `OKAY`, `Writing 'boot_b'` … `OKAY`
  [V: DAILY-K3-RUNBOOK F2] plus the getvars above — a `boot_b` flash
  clears `slot-successful:b` and resets the retry count to 7
  [V: NOTES 2026-11-17 B2; BRINGUP-M1b-PLAN §2; DAILY-K3-RUNBOOK Part F].
- Stop: any `FAILED`; any getvar differing from its expected value; any
  slot-A value changed — do not reboot, owner decides.
- Rollback: **OWNER GO** (same kind of write, so its own go): verify the
  rollback image's full build-time sha256 (the prefix recorded in state.md
  is `c431ddb9…`; obtain the full digest before the gate), then
  `fastboot flash boot_b ~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img`
  [V: state.md "The phone right now"; G0 above], then the same getvars again,
  then the boot check below with the rollback kernel release, then I5b.

Before I5b, boot Arch once [V: DAILY-K3-RUNBOOK F4; B5 step 1 reads from
Arch]. Only after all post-flash checks pass:

```sh
fastboot reboot
ssh root@172.16.42.1 'uname -r; systemctl is-system-running'
```

- Expect [I]: SSH within 2 minutes, `uname -r` equals `$BOOT_RELEASE`
  (or the recorded rollback release), and system state `running`.
- Stop: no SSH within 2 minutes, wrong release or failed system state.
  Return to fastboot via the debug shell or owner's button route and use
  I5a's owner-gated rollback [V: DAILY-K3-RUNBOOK F4]. The first boot leaves
  6 retries [V: F4]; limit attempts to two and keep the retry count above 0.

**I5b. Rerun the B5 success mark.** Separate following step, **OWNER GO for
I5b only**: exactly BRINGUP-M1b-PLAN §7 B5 steps 1-3 with
`tools/instantnoodlep-slot-b-mark` [V: its header — builds the four GPT
sectors, never touches the phone], into a fresh
`~/android/build/b5-<date>-rootfs/` built from fresh reads of `sde` LBA 0-7
and 655352-655359 (never reuse an older B5 set [V: DAILY-K3-RUNBOOK
Part F]).

- Expect: the tool changes exactly LBAs 1, 3, 655356, 655359 (bit 54 of
  entry 34) and refuses anything else; each read-back sha256 equals the
  manifest; after the reboot `slot-successful:b: yes`, `slot-unbootable:b:
  no`, `current-slot: b`, slot A unchanged
  [V: BRINGUP-M1b-PLAN §7 B5; `tools/instantnoodlep-slot-b-mark` header].
- Stop: the tool refuses, or any read-back mismatch — then the B5 rollback:
  after a separate **OWNER GO**, write the four `orig/` sectors back the
  same way and read them back before
  any reboot [V: BRINGUP-M1b-PLAN §7 B5].
- Rollback: the B5 rollback above, or I5a's rollback image reflashed
  (owner go) followed by I5b again. Never let the retry count reach 0: at 0
  ABL falls back to slot A, and one stock boot reformats an ext4 `userdata`
  to f2fs [V: DAILY-K3-RUNBOOK Part F; NOTES 2026-11-16 night, M2 T4].

Never flash `dtbo_b`: stock `dtbo_b` stays (byte-identical to the OTA
[V: NOTES 2026-11-17 night, later still]; the neutral dtbo was rejected by
ABL twice [V: NOTES 2026-11-17 day; DTBO-PLAN §6]). Never `--set-active`
here — slot B is already active [V: state.md].

## 6. Open [I]s and what resolves each

| [I] | Resolved by |
| --- | --- |
| Exact drift rows on the phone today (which §2 rows are really present, whether the three 0.0.3 security files are gone) | T1 census with `tools/instantnoodlep-drift --ssh` (audit 05 T1) |
| Unavailable installed package commit on unstamped builds | audit 05 A4 item 5: `install` stamps the commit file; verify that the stamp matches the build ref |
| nspawn/qemu-user boot of the built image reaching `multi-user.target` | §4.6 run (audit 05 A15) |
| Package-list diff vs the 2026-11-17 MANIFEST explained line by line | first §3 build, acceptance in §3 |
| `firmware.map`'s `image:` prefix becoming upstream's `source-in-vendor\|destination` format | audit 05 A10 extractor change in a fork of `U/tools/extract-vendor-firmware` |
| Upstream install-phone as the installer (instead of the manual §5 gates) | a descriptor key that fits a Qualcomm ABL (`BOOT_METHOD` falls back to android-v4 today [V: audit 05 row 13; U/bin/omamobile:116]); until then §5 stays manual |
| Whether the phone should follow upstream's `stable` channel instead of the pinned 11-16 base | owner decision, audit 05 spørgsmål 4 |
