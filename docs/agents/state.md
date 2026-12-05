<!-- SPDX-License-Identifier: MIT -->
# State: where the port stands now

Last updated: 2026-12-02, claude on omabook: "The phone right now" rewritten for the daily2 typec kernel on `boot_b`; the rest of this page is from 2026-11-18 and partly stale.

The one page an agent reads first. Keep it short and current: it is
overwritten, not appended to. History goes to `device/instantnoodlep/NOTES.md`
(findings, newest first), decisions with their reasons to `.trail/learnings/`,
open questions and tickets to the wayfinder map issue
(`docs/agents/issue-tracker.md`). Who is working on what right now is in
`docs/agents/active/`, one file per worker. `scripts/trail-lite brief` prints all
of it from `origin/main` plus the pushed branches.

## Milestones

| Milestone | State |
| --- | --- |
| Stage 0 (stock facts, restore assets R1-R5) | Done [V: NOTES 2026-11-16] |
| M1a: RAM-only first light, K1/K2 | Done [V: NOTES 2026-11-16 evening] |
| M2 tethered (root on `userdata`) | Done, superseded by M1b [V: NOTES 2026-11-16 night] |
| M1b: K2 on slot B as the default boot, B5 success mark | Done [V: NOTES 2026-11-17 night, B4-B5] |
| K3 (panel, touch, keys, GPU) | Superseded on `boot_b` by daily K3; combo stays the rollback image [V: NOTES 2026-11-17 night] |
| Daily K3 (combo + Wi-Fi/BT + P1 gauge) | **On `boot_b`, B5 set**: boots from flash to Hyprland on the GPU, Wi-Fi connected, hci0 present [V: NOTES 2026-11-17 night] |
| Daily on `boot_b` since 2026-11-20 | [V] `7.3.0-rc6-instantnoodlep-k3-daily2-qce-gmu`, flashed by the coordinator after the owner's go, readback verified; image sha256 starts `c431ddb9`, rollback image `boot-daily2.img` (sha256 starts `40398c91`), modules pinned [V: coordinator's report 2026-11-20]. First suspend-to-idle passed on it (RTC and power key wake); the SoC's own low-power counters stay 0. Screen-off floor 222 mA against 296.5 mA on the previous daily [V: POWER-PROGRAM-PLAN §4] |
| Daily2 candidate | [V] Built on macbookpro with clang/LLD 23.1.6, fixed USB peripheral mode, haptics and manual-load charger, `image_size=0x1750000`. [I] RAM qualification pending. Build evidence and checklist in DAILY-K3-PLAN §8. |
| Slim K3 (daily minus foreign-SoC drivers, `-k3-slim-g78f38a2acc99`) | RAM boot passes on omabook clang 23.1.3: `image_size` 0x1720000 (ceiling `0x2b60000`), USB, `running`, panel, msm GL, Wi-Fi, hci0, gauge; modules on the rootfs. Base for new features; not flashed [V: 2026-11-18 RAM test]. the same tree built with MBP Docker clang 19 freezes on the splash (learning 2026-11-18); P2 froze because its `image_size` 0x2b70000 is over the ceiling |
| Slim-all Type-C recovery | [V: NOTES 2026-11-19] Fix1 shows DP and charges on the U3219Q, but no Logitech input or laptop gadget recovery by 60 s. [I] Independent static-UTMI fix2 is next under [TYPEC-DP-PLAN §7](../../device/instantnoodlep/TYPEC-DP-PLAN.md#7-dell-u3219q-hub-and-gadget-recovery). |
| Phone/desktop convergence | [V] Research and owner-attended gates are in [DUAL-USE-PLAN](../../device/instantnoodlep/DUAL-USE-PLAN.md). [I] Type-C-only baseline, Dell input and gadget recovery, and the session transition await phone qualification. |
| Neutral `dtbo_b` (DTBO-PLAN) | Parked: ABL rejected v1 (table) and v2 (raw FDT); stock dtbo back [V: DTBO-PLAN §6; learning `l-48e0c482`] |
| M3 display stack on the device (hardware GL) | Hardware GL works under combo K3 with the freedreno Mesa (rootfs, not upstream yet) [V: NOTES 2026-11-17 day; learning `l-405b6773`] |
| M5 (Wi-Fi/BT, modem, GNSS, audio, sensors, power, camera, misc) | All plans written; the five original M5 plans cross-reviewed [V: `device/instantnoodlep/*-M5-PLAN.md`, `GNSS-M5-PLAN.md`, `CAMERA-PLAN.md`, `MISC-HW-PLAN.md`, `M5-REVIEW.md`]. Audio phase 2: TFA987x codec driver series compile-checked offline (clang 23.1.3, checkpatch/dt_binding_check clean), patches in `device/instantnoodlep/patches/audio-tfa987x/`, plan §10; first sound still phone-gated (PR #82 §9) [V: AUDIO-M5-PLAN §10]. Audio phase 1: ADSP-only RAM candidate `k3-daily2-adsp` built on omaserver (release `7.3.0-rc6-instantnoodlep-k3-daily2-adsp`, kernel branch `instantnoodlep-k3-daily2-adsp` @ `625fc540c`, image_size 0x1750000, artifacts in `~/android/build/k3-daily2-adsp/`); phone gate §11.5 awaits the coordinator [V: AUDIO-M5-PLAN §11] |
| M5 Wi-Fi/BT | Daily on `boot_b`: Wi-Fi connects; BT works after `btmgmt public-addr` [V: NOTES 2026-11-17 night]. One persistent phone-local address helper and device package 0.0.4 are proposed in PR #92; phone qualification remains [I] in `DEVICE-PACKAGE-PLAN.md`. |
| M5 modem/GNSS | Kernel candidate rebuilt on slim K3 with omabook clang 23.1.3: branch `instantnoodlep-k3-slim-modem` @ `7dc2ea318807`, release `7.3.0-rc6-instantnoodlep-k3-slim-modem-g7dc2ea318807`, `image_size` 0x1750000 (ceiling 0x2b60000), dtbs_check clean, RAM image `~/android/build/k3-slim-modem-ram/boot-slim-modem.img` [V: MODEM-M5-DELTA §6.2]. No handset test; private EFS/DDR policy still blocks first boot (gates A-C). The earlier MBP clang 19 candidate (`e9ff58528f8b`) is superseded. |
| M5 power | Charger P2 (`slim-p2`, module loaded by hand) passed P2-5..P2-7 in RAM on 2026-11-18: charges from the laptop at SDP 500 mA, 15 min without a STOP, max 29.7 °C, unplug/replug correct. Not on `boot_b`; the daily K3 still does not charge [V: learning 2026-11-18 slim-all] |
| Power program | Targets and ranked plan in `device/instantnoodlep/POWER-PROGRAM-PLAN.md`. Built offline and reviewed, none run on the phone: K2 CPU DDR vote active-only (`instantnoodlep-k3-power-cpuicc`), K1 Type-C Rp input limit (`-chg1`), K3 charge limit and cable wake (`-chg2`), both with a load-time input ceiling. Tools: s2idle step, holder matrix, #867 baseline. First phone results are in plan §4: s2idle works, the PMIC reports the source's Rp. Next phone session: `docs/runbooks/POWER-SESSION-2026-11-20.md`. The charging sessions wait for an inline USB-C meter [V: plan §4; runbooks `S2IDLE-FIRST`, `HOLDER-MATRIX`, `POWER-BASELINE`, `CHARGER-RP`, `CHARGE-LIMIT-WAKE`, in PRs #142-#146] |
| M5 camera (M-CAM1 front IMX471) | `boot-slim-cam.img` hung before the root on 2026-11-18 (no journal, no USB); with the camera stack loaded the combined slim-all kernel died within a minute. Camera stays off; C2-C5 not reached [V: learning 2026-11-18 slim-all] |

## Combined slim-all candidate (2026-11-18, not flashed)

- [V] `instantnoodlep-k3-slim-all` @ `gc30e3f696707` (local `~/src/l-k3-slim-all`, omabook): slim-feat + p2 + typec + cam, plus fixes for typec (`op-sink-microwatt`, i2c15 on, xHCI), haptics on, camera off. RAM image `~/android/build/k3-slim-all-ram/v3/boot-slim-all.img`. Passes R checks, haptics buzz, typec T1/T2, DP picture on a USB-C monitor.
- [V] Blockers before `boot_b`: after DP alt mode the USB gadget dies until reboot (QMP combo PHY init timeout, `ep0out`), and USB2 behind a 4-lane DP monitor does not enumerate (keyboard/mouse). Learning 2026-11-18 slim-all.
| M5 power | P1 gauge works on a RAM boot; P2 charger image hangs early at boot (P2b in progress); no charging under any of our kernels [V: POWER-M5-PLAN §7.3-7.4]. New k3-daily2 evidence shows `sync_state()` pending on crypto and GMU; QCE diagnostic RAM candidate `7.3.0-rc6-instantnoodlep-k3-daily2-qce` built offline at `image_size=0x1750000` [V: `device/instantnoodlep/PM-PLAN.md` §4.4]. Screen-off idle audit and PM1 diagnostic candidate are prepared offline; `image_size=0x1780000` [V: `docs/research/idle-power-sm8250.md`]. GMU sync_state candidate `k3-daily2-qce-gmu` built on omaserver (kernel branch `instantnoodlep-k3-daily2-qce-gmu` @ `bd566b604`, patch in `device/instantnoodlep/patches/pm/`) [V: PM-PLAN §4.5]. |
| M5 camera (M-CAM1 front IMX471) | Kernel series rebuilt on slim K3 with omabook clang 23.1.3: branch `instantnoodlep-k3-slim-cam` @ `d53d0fd6baaa`, release `7.3.0-rc6-instantnoodlep-k3-slim-cam-gd53d0fd6baaa`, `image_size` 0x1720000 (ceiling 0x2b60000), dtbs_check clean, camera stack (CAMSS/camcc/CCI/imx471) as **modules** so a probe hang cannot block boot, one IMX471 on CCI1 master 1 to CSIPHY3 in the DTB, RAM image `~/android/build/k3-slim-cam-ram/boot-slim-cam.img` [V: CAMERA-PLAN §9.5]. No RAM boot or frame yet; coordinator gates C0-C5 pending. The earlier MBP clang 19 candidate (`g70d0761d1`, image_size 0x2cd0000, froze) is superseded. |
| M5 camera hang bisect | Three built-in probe candidates are staged on `instantnoodlep-k3-cam-bisect` at B1/B2/B3 commits; CAMCC, then CCI with the sensor client disabled, then full CAMSS+IMX471. Releases, image sizes, hashes and exact deltas are in `device/instantnoodlep/CAMERA-BISECT.md`; all fit the ABL ceiling [V]. The first failing rung is still [I], pending owner RAM boots. |

## The phone right now

- [V] `boot_b` holds the daily2 typec kernel `7.3.0-rc6-instantnoodlep-k3-daily2-qce-gmu-typec`:
  `~/android/build/k3-daily2-qce-gmu-typec/boot-daily2-qce-gmu-typec.img`
  (sha256 `ce752094…`), B5 set. USB-C works in both plug orientations, the
  gadget returns after suspend.
- [V] Rollback image: `~/android/build/k3-daily2-qce-gmu/boot-daily2-qce-gmu.img`
  (sha256 `c431ddb9…`, modules tarball in the same directory). After any
  flash of `boot_b`, rerun B5 (`tools/instantnoodlep-slot-b-mark`), or the
  bootloader falls back to slot A and the recovery language picker.
  The combo image (`k3-combo-ram/boot-r3-gpu.img`) is no longer the rollback.
- [V] `~/android/build/k3-req23/boot-typec-noclk.img` (`fa1a2d09…`) is the
  daily kernel, dtb and ramdisk with only `clk_ignore_unused` dropped from
  the cmdline; it booted fully in RAM on 2026-11-29 (USB, display, Wi-Fi,
  haptics) and ran 20 h stable. Dropping the flag from daily is a planned
  cmdline-only change (power program).
- [V] Fastboot boots freeze in the bootloader ("fastboot with glitch", no
  kernel text) when the cable is in during the reboot; the kernel never
  started, so those freezes say nothing about the image under test.
- [V] Device package on the phone: 0.0.7 plus the RTC offset helper and units
  from #151 installed by hand; `main` is at 0.0.10 (#153 Wi-Fi power save
  0.0.9, #151 RTC offset 0.0.10).
- [V] Stays off only with the USB cable out (`off-mode-charge:1`;
  learning `l-838f7998`). Forced restart is Power + Volume Up (logind ignores
  the power key); fastboot is Power + Volume Up + Volume Down.
- [V] Network: Wi-Fi under daily (NTP); USB SSH at `172.16.42.1`. UFW blocks
  SSH on `wlp1s0`.

## Running workers

See `docs/agents/active/`. Vibe workers on omabook: power P2b, kona, misc-hw, audio, sensors, repo review.

## Next

0. Feature kernels on slim K3 are built offline as 5 RAM candidates (P2 charger, misc, audio, sensors, kona; branches `instantnoodlep-k3-slim-p2`/`-feat` in inumineq/linux-omarchy-mobile, images in `~/android/build/k3-slim-p2-ram`/`k3-slim-feat-ram`, runbook `docs/runbooks/SLIM-FEAT-RUNBOOK.md`) [V: NOTES 2026-11-18 evening]. Next: coordinator runs Part R per candidate, then the PM1 idle comparison and camera B1-B3 RAM boot ladder. Daily K3 is on `boot_b`: implement the BT address unit (DAILY-K3-PLAN §5.3); fold further features into daily as they pass RAM tests.
1. Owner: upstream proposal for freedreno in the omamobile Mesa (PR of
   `inumineq/gpu-mesa-freedreno`; draft in `~/claude/instantnoodlep/`).
2. Power: battery gauge and charger (POWER-M5-PLAN), the daily-use blocker.
3. A kernel-side answer to the `qcom,kona` root rewrite that upstream can
   take (DTBO-PLAN §6).
5. Power P2b (charger as a module), then P3 Type-C.
6. Audio phase 1 candidate `k3-daily2-adsp` is built; coordinator runs the §11.5 RAM gate, kona upstream series (worker `kona`), UI issue drafts (worker on obsidian); modem/GNSS kernel side is built, gates A-C of MODEM-M5-DELTA §6 (stock wiring, packages, private-state policy) are the coordinator's.
7. Disk encryption + boot passphrase / lock-screen PIN (issue #70): plan and USB unlock path merged. The optional static fbdev/evdev passphrase prototype and QMP-driven virtio GPU/tablet test are under review on `inumineq/enc-touch-unlock`; the QEMU gate is open pending a host with QEMU, cryptsetup, and a suitable kernel. No phone work started.

## Offline UI proposals

- [V] Shell edge geometry and Wi-Fi BackLink patch proposals plus three unposted
  issue drafts are in `patches/` and `docs/upstream/`; host applicability/model
  checks passed (details: `docs/upstream/README.md`). [I] Phone verification
  remains pending under `device/instantnoodlep/SHELL-UX-PLAN.md`.
- [V] Device package 0.0.5 proposal adds per-user Foot, app scale exceptions,
  and Hyprland dialog rules to package 0.0.4's BT address helper, descriptor,
  names-only firmware map, uwsm GL selection, proposed shell edge geometry,
  USB0 policy and boot-service masks. The x86 check script is in
  `packages/omamobile-device-instantnoodlep/test/all`; [I] package install,
  udev match, geometry and vconsole behavior remain unverified on the phone.
  PR #92 supersedes #76 and #77; those PRs are closed. PR #79 remains open
  for the shell's phone verification.
- [V] Chromium and app profile implementation plus x86 self-checks are in PR #99. [I] OnePlus UA/scale, per-app exceptions, optional touch/scroll/pinch and Ozone choices await the morning phone survey in `MOBILE-UX-RESEARCH.md`; no phone testing was done.
- [V] Signed local pacman-repo tooling, an ALARM rebuild recipe for Mesa/shell/device packages, and x86 dummy-package signing tests are in PR #111. [I] Owner-key creation and phone repo switch/rollback are documented but not run; no phone or real key was used.
- [V] Unsigned morning package set built 2026-11-18 on macbookpro in the `k3arch` ALARM container (check() passed for each): `omamobile-device-instantnoodlep 0.0.6-1`, `omamobile-shell 0.2.133-1.2` (upstream `c462357` + patches 0001-0004), `omamobile-settings 0.1.3-1` (security patch, incl. two check() fixes found by the build); archives + `SHA256SUMS` in `~/android/build/arm-pkgs-20261118/` on omabook; owner-attended install runbook in `docs/runbooks/MORNING-PKG-RUNBOOK.md`; the localrepo manifest carries these versions. [V] Installed on the phone 2026-11-18. Shell 1.2 broke the launcher (patch 0004 used `anchors.*Margin` on windows); fixed in `0.2.133-1.3` with device `0.0.7-1` (calibrated edge values), both installed, home strip back. See SHELL-UX-PLAN "Launcher regression and fix".
- [V] Dock/desktop plan and Settings 0.1.4 Displays-page patch are proposed in `device/instantnoodlep/DOCK-DESKTOP-PLAN.md` and `patches/omamobile-settings/0002-settings-displays-page.patch`; the fake-monitor backend fixture passes. The full Settings package check could not build on obsidian because `qmake6` is unavailable. [I] Hotplug desktop transition, persistent monitor rule loading and dock USB input remain phone-gated; keyboard/mouse through the display hub depends on task B.
