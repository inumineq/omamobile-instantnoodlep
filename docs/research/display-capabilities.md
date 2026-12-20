<!-- SPDX-License-Identifier: MIT -->
# Display capabilities on the instantnoodlep mainline panel path

Date: 2026-12-05. Ticket: [#175](https://github.com/inumineq/omamobile-instantnoodlep/issues/175).
Offline source reading only: no phone command was run for this note, and it
changes no kernel, package or config file.

Answers one question per capability: what the kernel path exposes, what the
pinned compositor (Hyprland 0.57.0) makes of it, and the phone command that
would settle it. Verdict words are the ticket's: **reachable now**, **needs
X**, **not reachable**. The phone checks are at the end, as commands with
expected output.

## Sources and pins

- `D/` — the display driver and board DTS as they exist on the daily branch:
  `~/src/l`, branch `instantnoodlep-k3-daily2-qce-gmu-typec` at `32be29867`,
  `drivers/gpu/drm/panel/panel-samsung-ams678uw01.c` (blob from `d670b84b6`)
  and `arch/arm64/boot/dts/qcom/sm8250-oneplus-instantnoodlep.dts`. The panel
  driver is **not** upstream; it is ours.
- `M/` — the upstream display code in the same tree, unmodified from
  v7.3.0-rc6 (`~/src/l`, branch `instantnoodlep-k3` at `89dc53bbc`).
- `W57/` — Hyprland 0.57.0 wiki,
  <https://wiki.hypr.land/0.57.0/configuring/core/monitors/> and
  <https://wiki.hypr.land/0.57.0/configuring/core/monitors/colors/>.
- `AQ/` — aquamarine (Hyprland's KMS backend), tag `v0.16.0` (the release
  the `aquamarine` package dependency of the pinned Hyprland 0.57.0 provides;
  `main` at `1bd2a60`, also `VERSION` 0.16.0, was fetched 2026-12-05 and the
  cited arms are identical in both): `src/backend/drm/Props.cpp`,
  `src/backend/drm/impl/Atomic.cpp`, `src/backend/drm/DRM.cpp` under
  <https://github.com/hyprwm/aquamarine>.

The panel path itself, so the verdicts have a shape to sit on: one 4-lane
DSI-0 link, command mode, DSC always on, 1440x3168@120 as the exposed mode
[V: `D/` board DTS:636-681; `D/` panel driver:436-450].

## Verdicts at a glance

| Capability | Kernel path | Hyprland 0.57 | Verdict |
| --- | --- | --- | --- |
| CTM (3x3 colour matrix) on DSI-1 | The CRTC carries a `CTM` property and the DSPP block implements it | Reads the CRTC `CTM` property and submits it | **reachable now** |
| Night light through CTM (hyprsunset) | Same as CTM: two DSPPs with DSC, and SM8250 has four | `hyprsunset` drives the compositor over `hyprland-ctm-control-v1` | **reachable now**, effect unproven on this panel |
| Gamma LUT | 1024-entry `GAMMA_LUT` per CRTC, programmed into DSPP GC | Submits the ramp only for a `wlr-gamma-control-unstable-v1` client or an ICC profile with a VCGT table; `hyprsunset gamma` scales the CTM instead and never touches the ramp | **reachable now** (kernel side; no in-tree client uses the ramp yet) |
| 10-bit framebuffers (`bitdepth = 10`) | Planes accept `XRGB2101010` | `bitdepth = 10` tries `XRGB2101010`, then `XBGR2101010`, for the swapchain | **reachable**; any picture difference vs 8-bit is unproven |
| 10-bit *output* to the panel | Not implemented: the driver programs the DSI format `RGB888` and no code programs 10 bpc on the interface | n/a | **needs** a panel/DSI change and a RAM boot to prove the controller version |
| HDR (PQ output, static metadata) | msm does not attach `HDR_OUTPUT_METADATA` or `Colorspace` on this path (C2 checks the live connector) | `cm = "hdr"` exists but is gated on wide-color + HDR capability, both unreadable without EDID | **not reachable** on this path |
| 60/120 Hz switching at runtime | One mode exposed at probe; the per-mode PPS, scaler and `0x60` refresh command are fixed at probe | Monitor rule can only pick a mode the connector offers | **needs** a panel driver change exposing both modes |
| VRR / adaptive sync | msm does not attach `VRR_ENABLED`/`vrr_capable` on this path (C2 checks the live connector) | `vrr` monitor field only works where the kernel offers it | **not reachable** |
| Always-on display / low-power DCS | No DRM or panel API, no DCS idle-mode use; DPMS off = DCS display-off + sleep-in | No AOD feature; DPMS off only | **not reachable** without new kernel work |

## 1. 10-bit and DSC

What the path actually does today:

- The panel driver hard-codes the DSI pixel format: `dsi->format =
  MIPI_DSI_FMT_RGB888` with four lanes [V: `D/` panel driver:421-426].
- DSC is unconditional ("This panel only supports DSC; unconditionally
  enable it") and its PPS `bits_per_component` comes from the selected mode
  table: the two 1440x3168 modes declare 10, the two 1080x2376 modes 8
  [V: `D/` panel driver:118-131, 436-450]. On the default mode (index 3,
  1440x3168@120) that is 10 bpc at 8 bpp, a 30-into-8 compression, i.e.
  3.75:1 [V: `D/` panel driver:30-32, 127-130].
- So "10-bit" exists only *inside* the compressed stream and inside the
  panel's own decoder; the DSI format the driver programs stays `RGB888`.
- Keep the layers separate. What the sources establish, layer by layer:
  the plane format list accepts 10-bit storage formats
  (`DRM_FORMAT_ARGB2101010`, `XRGB2101010`, also over UBWC) [V: `M/`
  dpu_hw_catalog.c:110-142; dpu_plane.c:56-70]; the DSC encoder's 10-bit
  **input** flag is set from the DSC `bits_per_component`, which is 10 on
  the default mode [V: `M/` dpu_hw_dsc.c:57,74
  `input_10_bits = dsc->bits_per_component == 10`]; the compressed stream
  carries 8 bpp [V: `D/` panel driver:127-130]; the interface format is
  chosen by `dpu_encoder_get_drm_fmt()`, which returns `DRM_FORMAT_RGB888`
  for every non-420 mode [V: `M/` dpu_encoder.c:230-246], and the interface
  programs its panel-format register from that format's bpc fields
  [V: `M/` dpu_hw_intf.c:230-241]. The 2101010 rows in the MSM format table
  are DX descriptors (`INTERLEAVED_RGBX_DX_FMT`) declaring `BPC8` [V: `M/`
  mdp_format.c:474-481] — they describe the fetch format, not a truncation
  point in the scanout path.
- What these sources do **not** establish is where precision is lost for a
  10-bit framebuffer upstream of DSC: neither the DX descriptors nor the DSC
  input flag says the pipeline truncates to 8 bpc before compression. The
  physical panel depth (and any FRC) is likewise unknown (see "What this
  note does not establish"). Only the end points are established: 10-bit
  storage formats accepted at the plane in, and the driver-programmed DSI
  format `RGB888`.

The panel driver *could* be switched to `MIPI_DSI_FMT_RGB101010`, and the DSI
host has a path for it, but it is gated on a controller version read at
runtime: `RGB101010` requires 6G v2.1.0 or later, and with DSC but without
widebus the driver warns that extra changes may be needed [V: `M/`
dsi_host.c:1733-1749], where widebus means DSC on 6G v2.5.0 or later
[V: `M/` dsi_host.c:811-818]. Which minor version the SM8250's DSI block
reports is not in the source, so it is [I] until a boot log or a RAM test
says so; check C5 at the end.

Verdicts. 10-bit *framebuffers*: **reachable now** — Hyprland's
`bitdepth = 10` is documented for 0.57.0 and tries the 10-bit formats
`DRM_FORMAT_XRGB2101010` then `DRM_FORMAT_XBGR2101010` before falling back to
8-bit [V: Hyprland 0.57.0 `src/output/Monitor.cpp:925-931`; `W57/` monitors,
`bitdepth` field]. Whether the picture then differs from `bitdepth = 8` is
unproven: where precision is lost upstream of DSC is not established
(above), so treat an indistinguishable picture as "unproven", not as
evidence of a truncation point. 10-bit *output*: **needs
a panel and DSI change**, plus a RAM boot to learn the controller version,
and even then the DPU interface format has to learn about 10 bpc, which
today it cannot [V: the citations above]. Practical consequence: setting
`bitdepth = 10` on this phone buys 10-bit compositing and dithering headroom
only, at some memory and bandwidth cost.

## 2. HDR

**Not reachable**, and it is the kernel that blocks it:

- msm's own code never attaches `HDR_OUTPUT_METADATA`, `hdr_output_metadata`,
  `Colorspace` or `COLOR_ENCODING`: a full-tree grep over
  `drivers/gpu/drm/msm/` returns nothing [V: grep, 2026-12-05]. But that
  grep alone cannot prove absence on the live connector: the DSI connector
  is created through the DRM bridge helper (`drm_bridge_connector_init`,
  `M/` dsi_manager.c:487; same shape for DP, `M/` dp_drm.c:367), and DRM
  core attaches some of these itself — e.g. `HDR_OUTPUT_METADATA` when
  `max_bpc > 8` (`M/` drm_connector.c:633-637), and `VRR_ENABLED` is created
  for every device (`M/` drm_mode_config.c:524-529). So the precise
  statement is: **msm does not attach HDR or VRR properties on this path**;
  what the DSI-1 connector actually carries is decided by C2.
- Hyprland does have `cm = "hdr"` (wide gamut plus PQ transfer function,
  experimental) and `render:cm_auto_hdr` [V: `W57/` colors page; `W57/`
  monitors `cm` field]. Support is auto-detected from the display unless
  forced: `supports_hdr` is `-1`/`0`/`1` with `0` = auto
  [V: `W57/` monitors fields]. A DSI panel has no EDID, so "auto" has
  nothing to read. Forcing needs **both** gates: Hyprland checks
  `supportsWideColor()` before `supportsHDR()` [V: Hyprland 0.57.0
  `src/output/Monitor.cpp:2307-2324`], and on an EDID-less connector auto
  wide-color is false, so `supports_hdr = 1` alone still fails the wide-color
  gate; `supports_wide_color = 1` must be set as well [V: Hyprland 0.57.0
  `src/config/shared/monitor/MonitorRule.hpp:58-59`].
- With both flags forced, the result is conditional and unverified: on this
  path it would be PQ-encoded output with no `HDR_OUTPUT_METADATA` attached
  and no HDR signalling from the panel, which does not qualify as HDR for
  anything that consumes the signal [I — what the panel does with such a
  signal is unknown; the driver-programmed DSI format is `RGB888` either
  way (§1)].

So the answer to "can the AMS678UW01 and the SM8250 DPU path do HDR" is: the
panel may be able to, the mainline path does not carry the information
needed to try. Closing this needs, in order: a `Colorspace`/
`HDR_OUTPUT_METADATA` property attached on this path (or a Hyprland-side shim
that does not need it), 10-bit output over the DSI path, and panel static
metadata. None of those exist on this path [V: above; C2 confirms on the
live connector]. Treat it as out of M3 scope.

## 3. Colour management: CTM and gamma LUT

This is the good news, and it contradicts the husky report in #175.

- Every DPU CRTC gets colour management when the catalog has DSPPs:
  `drm_crtc_enable_color_mgmt(crtc, 0, true, DPU_GAMMA_LUT_SIZE)`, that is
  no degamma, **CTM yes**, gamma LUT of 1024 entries [V: `M/`
  dpu_crtc.c:1915-1923, `dpu_hw_dspp.h:36-37`]. SM8250 has four DSPPs and
  four DSC blocks in its catalog [V: `M/` catalog/dpu_6_0_sm8250.h:184-201,
  257-268], so the "catalog has DSPPs" condition is met on this SoC.
- The CTM is programmed into the DSPP PCC block as a 3x3 S3.15 matrix with
  no offsets, and the gamma LUT into the GC block as 1024 packed 10-bit
  entries [V: `M/` dpu_crtc.c:795-847; dpu_hw_dspp.c:40-115;
  dpu_hw_catalog.c:421-426].
- A CTM or gamma LUT makes the CRTC reserve one DSPP per mixer
  [V: `M/` dpu_crtc.c:1406-1427]. This panel is DSC, and with DSC the
  encoder asks for two layer mixers, which means two DSPPs when a CTM or
  gamma LUT is set [V: `M/` dpu_encoder.c:677-693; dpu_crtc.c:1416-1427].
  SM8250 has four, so the request fits [V: `M/`
  catalog/dpu_6_0_sm8250.h:184-201].
- There is no DSI-versus-DP restriction here: the property is created per
  CRTC, and the DSPP sits before the interface, so DSI-1 gets the same
  treatment as DP.

Compositor side: aquamarine enumerates the CRTC properties `CTM`,
`GAMMA_LUT`, `GAMMA_LUT_SIZE`, `DEGAMMA_LUT` and `VRR_ENABLED`
[V: `AQ/` Props.cpp:48-55], submits the CTM blob when it changes
[V: `AQ/` Atomic.cpp, the `ctmBlob` arm; `AQ/` DRM.cpp:52-63
`shouldSubmitCTM()`]. The message "no ctm prop support" that #175 quotes from
husky is the compositor reporting that the property is missing — the same
failure reported for a virtio display, which has no DRM CTM at all
[V: <https://github.com/omacom/try-omarchy/pull/251>]. On msm the property
exists [V: above], so that message is not expected here.

Hyprland 0.57.0 has two independent paths to the KMS gamma LUT, neither of
them hyprsunset: a `wlr-gamma-control-unstable-v1` client's table is
submitted as the `GAMMA_LUT` blob [V: Hyprland 0.57.0
`protocols/wlr-gamma-control-unstable-v1.xml`;
`src/protocols/GammaControl.cpp:140-156` `applyToMonitor()` →
`setGammaLut()`], and an ICC profile carrying a VCGT table is resampled into
the same blob [V: Hyprland 0.57.0 `src/output/Monitor.cpp:2551-2572`
`updateVCGTRamps()`].

Verdict: **reachable now** for the CTM property and for the gamma LUT
property — both exist on every DPU CRTC here. The two mechanisms are
independent: hyprsunset's `gamma` scales the CTM and never submits a gamma
ramp (§4), while the `GAMMA_LUT` is only driven by a gamma-control client or
an ICC VCGT. What remains unproven is whether an effect is visible and sane
on this panel (C3 for the CTM, C4 for the LUT).

## 4. Night light via CTM on DSI-1

`hyprsunset` is a Hyprland-side daemon: it computes a colour temperature and
pushes it through the compositor's `hyprland-ctm-control-v1` protocol
[V: `W57/`-adjacent stable page
<https://wiki.hypr.land/hypr-ecosystem/user/hyprsunset/>, Configuration and
IPC sections]. Its `gamma` option is **not** a KMS gamma ramp: it multiplies
the temperature matrix by a diagonal `GAMMA` matrix and sends the result as
the CTM [V: hyprsunset v0.4.0 `src/Hyprsunset.cpp:107-108` —
`state.ctm.multiply({GAMMA,0,0, 0,GAMMA,0, 0,0,GAMMA})`; hyprsunset binds
only `hyprland-ctm-control-v1` and `wl_output`, no gamma-control protocol].
So `hyprctl hyprsunset gamma 50` dims by scaling the CTM — it never submits
a `GAMMA_LUT` blob, and C4 must not expect one from it. It does not touch
DRM itself, so everything hinges on the CTM property being present — which it
is (§3).

Verdict: **reachable now**; wiring is already available, nothing needs to be
built. The runtime check is `hyprctl hyprsunset temperature 3000` followed by
reading the CRTC's CTM blob back, then `hyprctl hyprsunset identity` to
restore the session (C3). Two caveats worth writing down:

- The PCC block is a matrix with no offsets and clamps to [0, 1]; that is
  exactly what a temperature matrix needs, and it is also why negative
  coefficient tricks (saturation hacks) are limited.
- On the husky failure quoted in #175 a reader could conclude "DSI-1 cannot
  do CTM". That conclusion is wrong for this driver: the property is per
  CRTC and unconditional on the connector type [V: §3 citations]. Do not
  re-open the topic on DSI grounds; if it fails on the phone, the failure is
  in the DSPP path or in the compositor's commit, not in "DSI".

## 5. Refresh-rate switching, and VRR

- The panel driver carries four timings but exposes exactly one of them:
  `.get_modes` calls `drm_connector_helper_get_modes_fixed()` with a single
  mode, chosen once at probe from the `mode` module parameter (default 3 =
  1440x3168@120) [V: `D/` panel driver:30-32, 318-325, 415]. Everything that
  would reconfigure per mode is also fixed at probe — slice size, DSC bits
  per component and per pixel, the PPS bytes themselves [V: `D/` panel
  driver:436-450] — and the init sequence in `on()`/`prepare()` sends more
  than the PPS: the per-mode scaler (DCS `0xba` ← `desc->scaler`), the
  per-mode refresh command (DCS `0x60` ← `desc->refresh`; 0x20 = 120 Hz,
  0x00 = 60 Hz) and both PPS payloads (the Samsung `0x9e` write and the
  packed `mipi_dsi_picture_parameter_set`) [V: `D/` panel driver:200-202,
  239, 266-289]. The PPS does not encode the display refresh rate — that is
  the separate `0x60` command.
- The kebab sibling in the community tree exposes both 60 and 120 Hz
  (`amb655x_get_modes` adds both fixed modes) and picks the `0x60` refresh
  value from the selected CRTC's mode (`drm_mode_vrefresh(crtc_state->mode)`)
  during its init [V: community kebab source `panel-samsung-amb655x.c`:
  `get_modes` at 301-308, `0x60` write at 168-176, mode query at 42-60]. That
  shows the shape on this panel generation; it does not establish seamless
  switching for *this* panel, whose `desc` is fixed once at probe.
- Hyprland can only select what the connector offers: `mode` takes a monitor
  mode string or `preferred`/`highres`/`highrr`/`maxwidth`
  [V: `W57/` monitors fields], and `hyprctl monitors all` lists the
  connector's `availableModes`.

Verdict: **needs a panel driver change** — expose the 60 Hz descriptor too,
and on a mode switch re-send everything the per-mode init sends: the `0x60`
refresh command, the `0xba` scaler and both PPS payloads, with the DSC state
kept per mode, plus the host/DSI and DPU configuration selected for the
modeset. Sending the PPS in `.enable()` alone would miss the panel's
per-mode refresh command and the host-side setup, so the panel would run the
new PPS at the old refresh. Then the existing Hyprland monitor rule can pick
between the modes. Proving it needs a RAM boot and a visual plus `hyprctl`
check (C6). Note that the 1080x2376 modes are panel-internal scaling, not
extra desktop sizes, so they are not the switch users want.

VRR: **not reachable** on this path. msm does not attach `VRR_ENABLED` (a
CRTC property DRM core creates for every device, `M/` drm_mode_config.c:524-529,
but which a driver must attach to the CRTC) or `vrr_capable` on the DSI path —
the DSI connector is built through `drm_bridge_connector_init`
[V: grep over `drivers/gpu/drm/msm/`, 2026-12-05; `M/` dsi_manager.c:487].
Aquamarine only drives adaptive sync through the `VRR_ENABLED` CRTC property
[V: `AQ/` Props.cpp:48-55; Atomic.cpp:287-288], so Hyprland's `vrr` monitor
field is inert on DSI-1 unless C2 shows the property on the live connector.
The upstream `monitor-rule-vrr.patch` mention in the M3 plan
[V: `device/instantnoodlep/DISPLAY-M3-PLAN.md:156`] is a userspace rule, not
a kernel capability.

## 6. Always-on display and low-power DCS

- There is no AOD interface in DRM or in the panel API: `struct
  drm_panel_funcs` has `prepare`, `enable`, `disable`, `unprepare`,
  `get_modes` and `get_timings`, and no low-power or idle entry
  [V: `M/` include/drm/drm_panel.h:73-140].
- Sibling AMOLED drivers in the same tree say the same thing in their own
  words: AOD and low-power modes are "not ported" [V: `M/`
  panel-boe-nt37290.c:19-20], "left out" [V: `M/`
  panel-samsung-s6e3fc3.c:8].
- Our panel driver only knows full power and full sleep: `display off` +
  `enter sleep mode` after a 10 ms delay in `ams678uw01_off()`, exit sleep
  mode then the full init sequence in `on()` [V: `D/` panel driver:252-263,
  179]. It never sends the DCS idle-mode commands (`0x39` enter / `0x38`
  exit) that exist in the MIPI DCS list [V: `M/`
  include/video/mipi_display.h:118-119], and it sends no partial-scan or
  dimming sequences.
- DPMS off therefore means: panel display off, sleep in, backlight off,
  screen black. That is a screensaver, not an AOD.

Verdict: **not reachable** without new kernel work, and that work is
panel-specific: a low-power scan sequence (which for this panel would have to
be read from the vendor DT or measured), the DCS idle-mode plumbing, and a
DRM-level way to ask for it (a connector property or a DPMS state). Nothing
in the tree is a starting point beyond the driver's own init sequence.
Hyprland offers only `dpms` — "disable the monitor the way a screensaver
does" [V: `W57/` monitors, Disabling a monitor warning] — so the userspace
half is also missing. Recommend closing AOD for this port until power is
solved elsewhere; a 1 Hz AOD frame is a nice-to-have that does not pay for a
new kernel subsystem.

## What this note does not establish

- [I] The SM8250 DSI controller's minor version. Everything about true
  10-bit output hangs on it, and only C5 settles it.
- [I] Where precision is lost for a 10-bit framebuffer between the plane
  and the DSC encoder. The configured formats (plane list, interface
  `RGB888`, DSI `RGB888`) do not establish a truncation point (§1), and the
  DSC input flag is set from the DSC bpc, not from the framebuffer format.
- [I] Whether the PCC matrix on this DSPP lands before or after the DSC
  encoder in the pixel pipeline; if it is after, a temperature matrix is
  applied to compressed data and would be wrong. The register programming
  says the DSPP is per-mixer and upstream before the interface, so it should
  be before compression, but this is worth one look at C3's picture.
- [I] The panel's real bit depth and whether it uses FRC. Hyprland's own
  warning about "8bit+FRC" monitors applies [V: `W57/` colors, 10 bit
  support] and the panel documentation we hold says nothing.
- Not investigated here: DisplayPort HDR on the docked path, and whether
  `cm = "dcip3"`/`"wide"` produces a measurable difference on this AMOLED
  panel (both are Hyprland-side, both readable with a photo comparison).

## Suggested follow-ups (not filed; for the coordinator)

1. A ticket for exposing 60 Hz + runtime switching in the panel driver
   (§5), with the kebab driver as the shape to copy.
2. A ticket for the C5 RAM test, since it is the only thing that closes the
   10-bit question and it costs one boot.
3. Close HDR and AOD for this port with this note as the reason, so the
   next "washed out" or "night light does nothing" report starts from CTM
   and the gamma LUT instead of from zero.

## Phone checks

All checks are read-only on the phone unless marked **owner-gated** or marked
as changing session state; every state-changing check ends with the command
that restores the previous state (colour temperature, gamma ramp, DPMS).
They assume the daily kernel is booted, Hyprland is running, and `modetest`
is available (`pacman -S libdrm`, package `libdrm`). `drm_info` is an
alternative to `modetest` for C2. Commands commented "on the phone" run in
the USB SSH shell on the phone, inside the Hyprland session; commands
commented "host" (`fastboot`, `ssh`) run on the host — `adb shell` from the
SSH shell would not work. Before the first `hyprctl` command from the SSH
shell, confirm it reaches the running instance and not a stale socket:
`hyprctl monitors -j | jq -r '.[].name'` must list `DSI-1`; if it errors, the
shell lacks the session environment. The SSH shell is root, so `$(id -u)`
would give `/run/user/0`; take the uid of the running Hyprland process
instead. Set it with separate export lines, in this order (each later line
reads the earlier variable, so a single combined export would expand it
before it is assigned):

```sh
export XDG_RUNTIME_DIR=/run/user/$(stat -c %u /proc/$(pgrep -x Hyprland | head -n1))
export HYPRLAND_INSTANCE_SIGNATURE=$(hyprctl instances -j | jq -r '.[-1].instance')
```

Then retry.

C1 — the connector and its single mode.

```sh
# on the phone, in the USB SSH shell:
modetest -M msm -c
cat /sys/class/drm/card0-DSI-1/modes
```

Expect: one connector named `DSI-1`, status `connected`, **one** mode,
`1440x3168` at `120.00` Hz; `/sys/.../modes` prints exactly one line,
`1440x3168`. Two or more modes means a driver changed under this note.

C2 — the colour-management properties the compositor looks for.

`modetest -p` lists CRTCs and planes, so the CRTC properties come from `-p`
and the connector properties from `-c` [V: libdrm `tests/modetest/modetest.c`
usage: `-c list connectors`, `-e list encoders`, `-p list CRTCs and planes
(pipes)`]. For blob properties modetest prints the blob's **hex contents**
after `value:`, not the blob id [V: modetest.c `dump_prop()` → `dump_blob()`].
Capture the complete sections into a file — a filtered pipe with a small
`-A` loses the object identifiers and can truncate long property sections —
and map the pipeline ids before reading anything: the connector line's
columns are `id, encoder, status, name, ...` and the encoder line's are
`id, crtc, type, ...` [V: modetest.c `dump_connectors`, `dump_encoders`], so
DSI-1's encoder is column 2 of its connector line and that encoder's CRTC is
column 2 of its encoder line. Match `VRR_ENABLED` in caps — a lowercase
`vrr` pattern misses it:

```sh
# on the phone, in the USB SSH shell:
modetest -M msm -c -e -p > /tmp/drm.txt    # complete Connectors/Encoders/CRTCs/Planes sections
ENC=$(awk -F'\t' '$4 ~ /^DSI-1/ {print $2; exit}' /tmp/drm.txt)                 # encoder driving DSI-1
CRTC=$(awk -F'\t' -v e="$ENC" '/^Encoders:/{s=1;next} /^[A-Z]/{s=0} s && $1==e {print $2; exit}' /tmp/drm.txt)
echo "DSI-1 -> encoder $ENC -> CRTC $CRTC"
# DSI-1's complete connector section (props and value lines included):
awk '/^[A-Z]/{if(p)exit} $4 ~ /^DSI-1/ {p=1} p && /^[0-9]+\t/ && $4 !~ /^DSI-1/ {exit} p {print}' /tmp/drm.txt
# the mapped CRTC's complete section:
awk -v c="$CRTC" 'BEGIN{FS="\t"} /^CRTCs:/{s=1;next} /^[A-Z]/{if(p)exit; s=0} s && !p && $1==c {p=1} p && /^[0-9]+\t[0-9]+\t\(/ && $1!=c {exit} p {print}' /tmp/drm.txt
```

Expect: in DSI-1's connector section, **no** `vrr_capable`,
`HDR_OUTPUT_METADATA` or `Colorspace` property; in the mapped CRTC's section,
`CTM`, `GAMMA_LUT` and `GAMMA_LUT_SIZE` (value `1024`), and **no**
`VRR_ENABLED`. `drm_info` prints the blob ids if the hex dump is hard to
read. This is the check that decides §2, §3 and §5: CTM/LUT present, HDR and
VRR absent on this path.

C3 — night light actually reaches the DSPP. This changes session state
(colour temperature); the `identity` command at the end restores it, and the
baseline is captured after `identity`, so the starting state is known.

```sh
# on the phone, in the USB SSH shell, inside the Hyprland session:
hyprctl monitors -j | jq -r '.[].name'         # must list DSI-1: hyprctl reaches the running instance
modetest -M msm -c -e -p > /tmp/ctm-pre.txt    # complete sections; map the pipeline as in C2
ENC=$(awk -F'\t' '$4 ~ /^DSI-1/ {print $2; exit}' /tmp/ctm-pre.txt)
CRTC=$(awk -F'\t' -v e="$ENC" '/^Encoders:/{s=1;next} /^[A-Z]/{s=0} s && $1==e {print $2; exit}' /tmp/ctm-pre.txt)
crtcsec() { awk -v c="$1" 'BEGIN{FS="\t"} /^CRTCs:/{s=1;next} /^[A-Z]/{if(p)exit; s=0} s && !p && $1==c {p=1} p && /^[0-9]+\t[0-9]+\t\(/ && $1!=c {exit} p {print}' "$2"; }
crtcsec "$CRTC" /tmp/ctm-pre.txt | grep -A8 "CTM:"    # note if value is 0: the CTM blob was initially unset
hyprctl hyprsunset identity                    # known identity starting state
modetest -M msm -c -e -p > /tmp/ctm-base.txt
crtcsec "$CRTC" /tmp/ctm-base.txt | grep -A8 "CTM:" > /tmp/base-ctm.txt   # baseline hex (identity matrix)
hyprctl hyprsunset temperature 3000
modetest -M msm -c -e -p > /tmp/ctm-warm.txt
crtcsec "$CRTC" /tmp/ctm-warm.txt | grep -A8 "CTM:" > /tmp/warm-ctm.txt
diff /tmp/base-ctm.txt /tmp/warm-ctm.txt      # the mapped CRTC's CTM hex differs (warm matrix)
grep -i "failed to commit ctm" "$XDG_RUNTIME_DIR"/hypr/*/hyprland.log | tail -5
cat /sys/kernel/debug/dri/0/state | grep -A1 "dspp="      # DSPP -> CRTC assignment (root)
hyprctl hyprsunset identity                               # restore
modetest -M msm -c -e -p > /tmp/ctm-restored.txt
crtcsec "$CRTC" /tmp/ctm-restored.txt | grep -A8 "CTM:" > /tmp/restored-ctm.txt
diff /tmp/base-ctm.txt /tmp/restored-ctm.txt   # no diff: CTM back to the identity baseline
```

Expect: while 3000 K is active, the mapped CRTC's CTM `value:` hex differs
from the baseline (a warm matrix); the log grep prints nothing — filter only
the failure, benign CTM messages are possible; the debugfs atomic state
shows the DSPPs assigned to the DSI-1 CRTC [V: `M/` drm_atomic.c:2124-2180,
2204-2216 prints private-object state; `M/` dpu_kms.c:388-400;
`M/` dpu_rm.c:1024-1027 prints the `dspp=` mapping]; the screen visibly
warms. Restoration criterion: the after-`identity` hex equals the baseline
hex — aquamarine serializes even an identity matrix into a real blob [V:
`AQ/` Atomic.cpp:529-549], so the value is **not** `0`, and an initially
unset CTM blob (value `0` in the pre-dump) becomes that identity blob at the
baseline rather than staying unset. A changed blob with an unchanged picture
means the PCC write is wrong, not the compositor.

C4 — the gamma LUT, via a gamma-control client (not hyprsunset). This
changes session state (the KMS gamma ramp); the client's exit restores it.

`hyprctl hyprsunset gamma 50` scales the CTM and never submits a `GAMMA_LUT`
blob (§4), so this check needs a `wlr-gamma-control-unstable-v1` client,
which Hyprland 0.57.0 implements [V: Hyprland 0.57.0
`protocols/wlr-gamma-control-unstable-v1.xml`;
`src/protocols/GammaControl.cpp:140-156` `applyToMonitor()` →
`setGammaLut()`]. `wlr-randr` is **not** such a client: its option table has
no gamma control [V: wlr-randr `main.c` usage string — help, dryrun, output,
on, off, mode/custom-mode, preferred, pos, transform, scale]. If no verified
gamma-control client is installed on the phone, this check stays deferred and
the LUT remains reachable but unexercised. The teardown is documented: when
the gamma-control object is destroyed (client exit), Hyprland 0.57.0 clears
the LUT — `~CGammaControl()` calls `setGammaLut({})` [V: Hyprland 0.57.0
`src/protocols/GammaControl.cpp`, `~CGammaControl()`], and aquamarine submits
blob id 0 for an empty LUT [V: `AQ/` Atomic.cpp:491-496,523-524].

```sh
# on the phone, in the USB SSH shell, inside the Hyprland session, with a
# verified wlr-gamma-control-unstable-v1 client installed (not wlr-randr):
# find the CRTC that drives DSI-1 first (map the pipeline as in C2), then
# diff only that CRTC's GAMMA_LUT property — a whole `modetest -p` dump
# changes on every repaint (the plane FB ids), so it must not be diffed:
modetest -M msm -c -e -p > /tmp/lut-before-full.txt   # complete sections, to map the pipeline
ENC=$(awk -F'\t' '$4 ~ /^DSI-1/ {print $2; exit}' /tmp/lut-before-full.txt)
CRTC=$(awk -F'\t' -v e="$ENC" '/^Encoders:/{s=1;next} /^[A-Z]/{s=0} s && $1==e {print $2; exit}' /tmp/lut-before-full.txt)
crtcsec() { awk -v c="$1" 'BEGIN{FS="\t"} /^CRTCs:/{s=1;next} /^[A-Z]/{if(p)exit; s=0} s && !p && $1==c {p=1} p && /^[0-9]+\t[0-9]+\t\(/ && $1!=c {exit} p {print}' "$2"; }
gammalut() { crtcsec "$CRTC" "$1" | awk '/GAMMA_LUT:/{p=1} p && /^[ \t]+[0-9]+\t/ && !/GAMMA_LUT:/{exit} p {print}'; }
gammalut /tmp/lut-before-full.txt > /tmp/lut-before.txt   # just the DSI-1 CRTC's GAMMA_LUT (an empty `value:` line if unset)
<gamma-control client> &                   # set a non-identity ramp on DSI-1
sleep 2
modetest -M msm -c -e -p > /tmp/lut-set-full.txt
gammalut /tmp/lut-set-full.txt > /tmp/lut-set.txt
diff /tmp/lut-before.txt /tmp/lut-set.txt  # only the GAMMA_LUT property: now a ramp blob
kill %1                                    # teardown: client exit destroys the gamma-control object
sleep 1
modetest -M msm -c -e -p > /tmp/lut-after-full.txt
gammalut /tmp/lut-after-full.txt > /tmp/lut-after.txt
diff /tmp/lut-before.txt /tmp/lut-after.txt   # no diff: GAMMA_LUT back to the before value
```

Expect: while the client holds a non-identity ramp, the DSI-1 CRTC's
`GAMMA_LUT` value is a non-zero blob whose hex dump (after `value:`) is a
ramp below identity; after the client exits, the value is back to the before
value — empty/blob 0 if it was unset, which clears the kernel state. Setting
an identity ramp instead is **not** evidence that the LUT was cleared: it
submits a real identity blob. A `GAMMA_LUT` blob appearing while only
`hyprsunset gamma` ran would contradict the CTM/LUT split in §4.

C5 — 10-bit: what the compositor does, and what the controller says.

```sh
# on the phone, in the USB SSH shell, inside the Hyprland session, with the
# monitor rule hl.monitor({ output = "DSI-1", bitdepth = 10 }) loaded:
hyprctl monitors all | grep -E "currentFormat|colorManagementPreset"
```

Expect: `currentFormat:` is `XRGB2101010` **or** `XBGR2101010` — Hyprland
tries both and `hyprctl` prints the bare fourcc [V: Hyprland 0.57.0
`src/ipc/s1/Commands.cpp:100-108` `formatToString()`; log lines use the
`DRM_FORMAT_`-prefixed name from `drmGetFormatName` instead, e.g. Hyprland
0.57.0 `src/helpers/Format.cpp:144-153`], with the same `1440x3168@120.00`
mode and no change in what the panel reports. Whether the picture is
indistinguishable from `bitdepth = 8` is not established a priori (§1) —
record what is seen; do not read a match as proof of a truncation point. If
the session comes up black or the format stays `XRGB8888`, the compositor
rejected the format — record which. Restore the session afterwards by
dropping the `bitdepth = 10` rule and running `hyprctl reload`.

**Owner-gated** (RAM boot only, no partition written): learn whether this DSI
controller accepts `RGB101010` at all. Change one line in the panel driver on
a scratch branch, `dsi->format = MIPI_DSI_FMT_RGB101010;`, build, then:

```sh
fastboot boot boot-rgb101010.img      # host, RAM only
# on the phone (USB SSH shell):
uname -r                              # must be the scratch build's version
ls -l /sys/bus/mipi-dsi/devices/*/driver   # bound driver: panel-samsung-ams678uw01
modetest -M msm -c | grep -E "DSI-1|connected"  # DSI-1 present and connected
hyprctl monitors all                  # display up on DSI-1?
dmesg | grep -iE "rgb101010|ams678uw01"   # gate messages
# host, stop and recovery (RAM boot wrote nothing; a reboot returns to the
# installed system). `fastboot reboot` and `adb` cannot reach a phone that
# is already running the RAM-booted Linux image — use the USB SSH link:
ssh root@172.16.42.1 'reboot -f'
# fallback if SSH is unreachable: forced restart, hold Power + Volume Up for
# 10-30 s (never hold Power alone)
```

An empty `rgb101010` grep proves nothing by itself: it also passes if the
image never booted or the driver never probed. The driver's "using mode ..."
log is emitted *before* `devm_mipi_dsi_attach()` [V: `D/` panel driver:416,
452], so it does not prove binding — check actual binding instead (the
mipi-dsi device's driver symlink above, and DSI-1 `connected`). Before
reading the gate result, confirm the booted image is the test build
(`uname -r` matches the scratch kernel), the panel driver is bound, and the
display is working (`hyprctl monitors` shows DSI-1). Only then: no
`RGB101010` error establishes the attach-gate result only — the version gate
in `M/` dsi_host.c:1733-1749 did not reject the format. `RGB101010 not
supported on this DSI controller` in dmesg means the gate rejected it, and
10-bit output is closed for this port. A warning containing `without
widebus` means the gate passed but DSC over 10 bpc needs the extra work the
comment describes. Whether the picture is then correct is a separate
runtime question.

C6 — refresh-rate switching, present and absent. The active mode and the
advertised modes are separate fields in the JSON output: `width`, `height`
and `refreshRate` carry the active mode, `availableModes` the advertised
ones [V: Hyprland 0.57.0 `src/ipc/s1/Commands.cpp` `getMonitorData()` — in the
text output the mode is the indented line *after* the `Monitor ... (ID ...):`
header, not the header line itself, `Commands.cpp:327`]. Select DSI-1 and
print both:

```sh
# on the phone, in the USB SSH shell:
hyprctl monitors all -j | jq '.[] | select(.name == "DSI-1") | {width, height, refreshRate, availableModes}'
```

Expect today: `width` 1440, `height` 3168, `refreshRate` 120 (the active
mode) and `availableModes: ["1440x3168@120.00Hz"]` only. Then, after a
panel driver change that exposes the 60 Hz descriptor (with the per-mode
`0x60`/PPS re-send from §5) and a reload with `mode = "1440x3168@60"`,
expect `availableModes` to list both modes and `refreshRate` to read 60.
Until then, asking for 60 Hz must leave the active mode at 120 Hz.

C7 — AOD, as a negative check. This changes session state (DPMS); the
`dpms on` pair at the end restores it. In Hyprland 0.57.0's Lua config,
`hyprctl dispatch` wraps its argument as a Lua expression
(`hl.dispatch(...)`), so the old `dispatch dpms off DSI-1` syntax is not
valid there; the DPMS dispatcher is `hl.dpms({ action = ..., monitor = ... })`
[V: Hyprland 0.57.0 `src/ipc/s1/Commands.cpp:1332-1346`;
`src/config/lua/bindings/LuaBindingsDispatchers.cpp:336-349`]. Because a
dropped session or SSH connection between `off` and `on` would leave the
panel dark, arm an automatic restore *before* blanking and keep an
independent recovery path ready: the owner can run the same `dpms on`
dispatch from a second shell (another SSH session or the console), and from
the host `ssh root@172.16.42.1 'reboot -f'` over the USB SSH link is the last
resort (`adb` cannot reach the RAM-booted image); if SSH is gone too, the
fallback is a forced restart — hold Power + Volume Up for 10-30 s, never
hold Power alone.

```sh
# on the phone, in the USB SSH shell:
cat /sys/class/drm/card0-DSI-1/dpms
cat > /tmp/dpms-restore.sh <<'EOF'
#!/bin/sh
hyprctl dispatch "hl.dpms({ action = 'on', monitor = 'DSI-1' })"
EOF
chmod +x /tmp/dpms-restore.sh
setsid nohup sh -c 'sleep 60; /tmp/dpms-restore.sh' >/dev/null 2>&1 &   # armed automatic restore
hyprctl dispatch "hl.dpms({ action = 'off', monitor = 'DSI-1' })"
cat /sys/class/drm/card0-DSI-1/dpms
hyprctl dispatch "hl.dpms({ action = 'on', monitor = 'DSI-1' })"   # restore
cat /sys/class/drm/card0-DSI-1/dpms
pkill -f dpms-restore.sh 2>/dev/null    # disarm the automatic restore
# host, over the USB SSH link (adb cannot reach the RAM-booted image):
ssh root@172.16.42.1 'dmesg | tail -20'
```

Expect: `On`, then `Off` with the panel fully dark (DCS display-off plus
sleep-in, §6), then `On` again after the restore command. A blackout here
is evidence of DPMS blanking on the current stack only — it cannot
establish anything about the panel's hardware AOD capabilities, so §6's
"not reachable" verdict rests on the source reading, not on this check.
