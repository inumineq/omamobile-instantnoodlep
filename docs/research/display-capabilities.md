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
- `AQ/` — aquamarine (Hyprland's KMS backend), `main` branch files fetched
  2026-12-05: `src/backend/drm/Props.cpp`, `src/backend/drm/Atomic.cpp`,
  `src/backend/drm/DRM.cpp` under <https://github.com/hyprwm/aquamarine>.

The panel path itself, so the verdicts have a shape to sit on: one 4-lane
DSI-0 link, command mode, DSC always on, 1440x3168@120 as the exposed mode
[V: `D/` board DTS:636-681; `D/` panel driver:436-450].

## Verdicts at a glance

| Capability | Kernel path | Hyprland 0.57 | Verdict |
| --- | --- | --- | --- |
| CTM (3x3 colour matrix) on DSI-1 | The CRTC carries a `CTM` property and the DSPP block implements it | Reads the CRTC `CTM` property and submits it | **reachable now** |
| Night light through CTM (hyprsunset) | Same as CTM: two DSPPs with DSC, and SM8250 has four | `hyprsunset` drives the compositor over `hyprland-ctm-control-v1` | **reachable now**, effect unproven on this panel |
| Gamma LUT | 1024-entry `GAMMA_LUT` per CRTC, programmed into DSPP GC | Uses the ramp for hyprsunset's gamma filter and icc/LUT work | **reachable now** |
| 10-bit framebuffers (`bitdepth = 10`) | Planes accept `XRGB2101010` | `bitdepth = 10` picks a 10-bit swapchain format | **reachable**, no visible gain: the DSI output stays 8 bpc |
| 10-bit *output* to the panel | Not implemented: DSI link is `RGB888` and no code programs 10 bpc on the interface | n/a | **needs** a panel/DSI change and a RAM boot to prove the controller version |
| HDR (PQ output, static metadata) | No `HDR_OUTPUT_METADATA` and no `Colorspace` property anywhere in msm | `cm = "hdr"` exists but is gated on output capability | **not reachable** on this path |
| 60/120 Hz switching at runtime | One mode exposed at probe; the DSC PPS differs per mode | Monitor rule can only pick a mode the connector offers | **needs** a panel driver change exposing both modes |
| VRR / adaptive sync | msm creates no `VRR_ENABLED`/`vrr_capable` property | `vrr` monitor field only works where the kernel offers it | **not reachable** |
| Always-on display / low-power DCS | No DRM or panel API, no DCS idle-mode use; DPMS off = DCS display-off + sleep-in | No AOD feature; DPMS off only | **not reachable** without new kernel work |

## 1. 10-bit and DSC

What the path actually does today:

- The panel driver hard-codes the DSI pixel format: `dsi->format =
  MIPI_DSI_FMT_RGB888` with four lanes [V: `D/` panel driver:421-426]. Every
  pixel that reaches the panel crosses the link as 8 bits per component.
- DSC is unconditional ("This panel only supports DSC; unconditionally
  enable it") and its PPS `bits_per_component` comes from the selected mode
  table: the two 1440x3168 modes declare 10, the two 1080x2376 modes 8
  [V: `D/` panel driver:118-131, 436-450]. On the default mode (index 3,
  1440x3168@120) that is 10 bpc at 8 bpp, a 30-into-8 compression, i.e.
  3.75:1 [V: `D/` panel driver:30-32, 127-130].
- So "10-bit" exists only *inside* the compressed stream and inside the
  panel's own decoder. The source pixels are 8 bpc.
- The DPU side cannot raise that either. 10-bit storage formats are accepted
  (`DRM_FORMAT_ARGB2101010`, `XRGB2101010` in the plane format list, also
  over UBWC) [V: `M/` dpu_hw_catalog.c:110-142; dpu_plane.c:56-70], but every
  format row in the MSM format table declares its components as `BPC8`,
  including `XRGB2101010` [V: `M/` mdp_format.c:474-481], and the interface
  programs its panel-format register from exactly those fields
  [V: `M/` dpu_hw_intf.c:230-241].
- The interface format is chosen by `dpu_encoder_get_drm_fmt()`, which
  returns `DRM_FORMAT_RGB888` for every non-420 mode [V: `M/`
  dpu_encoder.c:230-246]. Nothing in the tree can ask for 10 bpc there.

The panel driver *could* be switched to `MIPI_DSI_FMT_RGB101010`, and the DSI
host has a path for it, but it is gated on a controller version read at
runtime: `RGB101010` requires 6G v2.1.0 or later, and with DSC but without
widebus the driver warns that extra changes may be needed [V: `M/`
dsi_host.c:1733-1749], where widebus means DSC on 6G v2.5.0 or later
[V: `M/` dsi_host.c:811-818]. Which minor version the SM8250's DSI block
reports is not in the source, so it is [I] until a boot log or a RAM test
says so; check C5 at the end.

Verdicts. 10-bit *framebuffers*: **reachable now** — Hyprland's
`bitdepth = 10` is documented for 0.57.0 and asks for exactly that
[V: `W57/` monitors, `bitdepth` field]. 10-bit *output*: **needs a panel and
DSI change**, plus a RAM boot to learn the controller version, and even then
the DPU interface format has to learn about 10 bpc, which today it cannot
[V: the citations above]. Practical consequence: setting `bitdepth = 10` on
this phone buys 10-bit compositing and dithering headroom only, at some
memory and bandwidth cost; it does not make banding go away, because the
DSI link truncates.

## 2. HDR

**Not reachable**, and it is the kernel that blocks it:

- Searching msm for `HDR_OUTPUT_METADATA`, `hdr_output_metadata`,
  `Colorspace` and `COLOR_ENCODING` returns nothing, so neither the HDR
  metadata blob nor a colourspace selector is ever attached to any msm
  connector, DSI or DP [V: full-tree grep over `drivers/gpu/drm/msm/`,
  2026-12-05; the creators and property names exist in DRM core only, e.g.
  `include/drm/drm_connector.h:2677`].
- Hyprland does have `cm = "hdr"` (wide gamut plus PQ transfer function,
  experimental) and `render:cm_auto_hdr` [V: `W57/` colors page; `W57/`
  monitors `cm` field]. Support is auto-detected from the display unless
  forced: `supports_hdr` is `-1`/`0`/`1` with `0` = auto
  [V: `W57/` monitors fields]. A DSI panel has no EDID, so "auto" has
  nothing to read: [I] Hyprland will treat DSI-1 as SDR unless
  `supports_hdr = 1` is set by hand.
- Forcing it would only produce PQ-encoded 8-bit output with no metadata and
  no HDR signalling, on a panel that never told the kernel it was HDR
  capable. That does not qualify as HDR for anything that consumes the
  signal, and would look wrong.

So the answer to "can the AMS678UW01 and the SM8250 DPU path do HDR" is: the
panel may be able to, the mainline path does not carry the information
needed to try. Closing this needs, in order: a `Colorspace`/
`HDR_OUTPUT_METADATA` property in msm (or a Hyprland-side shim that does not
need it), 10-bit output on the DSI link, and panel static metadata. None of
those exist [V: the two sections above]. Treat it as out of M3 scope.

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
[V: `AQ/` Props.cpp:50-55], submits the CTM blob when it changes
[V: `AQ/` Atomic.cpp, the `ctmBlob` arm; `AQ/` DRM.cpp:52-63
`shouldSubmitCTM()`]. The message "no ctm prop support" that #175 quotes from
husky is the compositor reporting that the property is missing — the same
failure reported for a virtio display, which has no DRM CTM at all
[V: <https://github.com/omacom/try-omarchy/pull/251>]. On msm the property
exists [V: above], so that message is not expected here.

Verdict: **reachable now** for CTM and for the gamma LUT. What remains
unproven is only whether the effect is visible and sane on this panel (check
C3 and C4).

## 4. Night light via CTM on DSI-1

`hyprsunset` is a Hyprland-side daemon: it computes a colour temperature and
pushes it through the compositor's `hyprland-ctm-control-v1` protocol, and it
also offers a gamma filter for perceived brightness [V: `W57/`-adjacent
stable page <https://wiki.hypr.land/hypr-ecosystem/user/hyprsunset/>,
Configuration and IPC sections]. It does not touch DRM itself, so everything
hinges on the CTM property being present — which it is (§3).

Verdict: **reachable now**; wiring is already available, nothing needs to be
built. The runtime check is `hyprctl hyprsunset temperature 3000` followed by
reading the CRTC's CTM blob back (C3). Two caveats worth writing down:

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
  would reconfigure per mode — slice size, DSC bits per component and per
  pixel, the PPS bytes themselves — is also fixed at probe [V: `D/` panel
  driver:436-450], and the PPS is only written in `prepare()` [V: `D/`
  panel driver:287-289].
- The kebab sibling in the community tree exposes both 60 and 120 Hz and
  switches at runtime, so the approach is known-good on this generation
  [V: `device/instantnoodlep/DISPLAY-M3-PLAN.md:110,253` citing
  `panel-samsung-amb655x.c:170-172`].
- Hyprland can only select what the connector offers: `mode` takes a monitor
  mode string or `preferred`/`highres`/`highrr`/`maxwidth`
  [V: `W57/` monitors fields], and `hyprctl monitors all` lists the
  connector's `availableModes`.

Verdict: **needs a panel driver change** — expose the 60 Hz descriptor too,
keep the DSC state per mode, and reprogram the PPS in `enable()`; then the
existing Hyprland monitor rule can pick between them. Proving it needs a RAM
boot and a visual plus `hyprctl` check (C6). Note that the 1080x2376 modes
are panel-internal scaling, not extra desktop sizes, so they are not the
switch users want.

VRR: **not reachable**. msm creates no `VRR_ENABLED` CRTC property and no
`vrr_capable` connector property [V: grep over `drivers/gpu/drm/msm/`,
2026-12-05], and aquamarine only drives adaptation sync through those
[V: `AQ/` Props.cpp:50-56; Atomic.cpp, the `vrr_enabled` arm]; Hyprland's
`vrr` monitor field is therefore inert on DSI-1. The upstream
`monitor-rule-vrr.patch` mention in the M3 plan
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

## Phone checks

All checks are read-only on the phone unless marked **owner-gated**. They
assume the daily kernel is booted, Hyprland is running, and `modetest` is
available (`pacman -S libdrm`, package `libdrm`). `drm_info` is an
alternative to `modetest` for C2. Run them from the USB SSH shell.

C1 — the connector and its single mode.

```sh
modetest -M msm -c
cat /sys/class/drm/card0-DSI-1/modes
```

Expect: one connector named `DSI-1`, status `connected`, **one** mode,
`1440x3168` at `120.00` Hz; `/sys/.../modes` prints exactly one line,
`1440x3168`. Two or more modes means a driver changed under this note.

C2 — the colour-management properties the compositor looks for.

```sh
modetest -M msm -p | grep -E "CTM|GAMMA_LUT|vrr|HDR_OUTPUT_METADATA|Colorspace"
```

Expect: lines for `CTM` (an id, value `0` while no filter is active),
`GAMMA_LUT` and `GAMMA_LUT_SIZE` with value `1024`; **no** lines for
`vrr_capable`, `VRR_ENABLED`, `HDR_OUTPUT_METADATA` or `Colorspace`. This is
the check that decides §2, §3 and §5: CTM/LUT present, HDR and VRR absent.

C3 — night light actually reaches the DSPP.

```sh
hyprctl hyprsunset temperature 3000
modetest -M msm -p | grep -E "^\s*CTM"
grep -i ctm "$XDG_RUNTIME_DIR"/hypr/*/hyprland.log | tail -5
hyprctl hyprsunset identity
modetest -M msm -p | grep -E "^\s*CTM"
```

Expect: the CTM value is a non-zero blob id while 3000 K is active, the log
grep prints nothing (in particular not `failed to commit ctm: no ctm prop
support`), the screen visibly warms, and after `identity` the value is `0`
and the colour is neutral. A non-zero blob with an unchanged picture means
the PCC write is wrong, not the compositor.

C4 — the gamma LUT.

```sh
hyprctl hyprsunset gamma 50
modetest -M msm -p | grep -E "GAMMA_LUT"
hyprctl hyprsunset reset
```

Expect: a non-zero `GAMMA_LUT` blob id while gamma is lowered, and the screen
noticeably dimmer without changing colour temperature; after `reset`, `0`
and a neutral picture. This is the interface `hyprsunset` uses for perceived
brightness, so it is also the fallback if the backlight path ever regresses.

C5 — 10-bit: what the compositor does, and what the controller says.

```sh
# with the monitor rule hl.monitor({ output = "DSI-1", bitdepth = 10 }) loaded:
hyprctl monitors all | grep -E "currentFormat|colorManagementPreset"
```

Expect: `currentFormat: XRGB2101010`, same `1440x3168@120.00` mode, and no
change in what the panel reports; the picture should be indistinguishable
from `bitdepth = 8` because the DSI link is `RGB888`. If the session comes up
black or the format stays `XRGB8888`, the compositor rejected the format —
record which.

**Owner-gated** (RAM boot only, no partition written): learn whether this DSI
controller accepts `RGB101010` at all. Change one line in the panel driver on
a scratch branch, `dsi->format = MIPI_DSI_FMT_RGB101010;`, build, then:

```sh
fastboot boot boot-rgb101010.img      # RAM only
adb shell dmesg | grep -i rgb101010
```

Expect: no output on success — the version gate passed and the link accepts
30 bpp. Whether the picture is then correct is a separate question, because the
DPU interface format is still `RGB888` (§1). `RGB101010 not supported on this
DSI controller` in dmesg means the gate in `M/` dsi_host.c:1733-1738 rejected
it, and 10-bit output is closed for this port. A warning containing `without
widebus` means the gate passed but DSC over 10 bpc needs the extra work the
comment describes.

C6 — refresh-rate switching, present and absent.

```sh
hyprctl monitors all | grep -E "^Monitor|availableModes"
```

Expect today: `availableModes: 1440x3168@120.00Hz` only. Then, after a panel
driver change that exposes the 60 Hz descriptor and a reload with
`mode = "1440x3168@60"`, expect `availableModes` to list both and the mode
line to read `@60.00`. Until then, asking for 60 Hz must leave the panel at
120 Hz — a mode that silently "works" at 60 Hz while the DSC PPS still says
120 would be a driver bug worth a ticket.

C7 — AOD, as a negative check.

```sh
cat /sys/class/drm/card0-DSI-1/dpms
hyprctl dispatch dpms off DSI-1
cat /sys/class/drm/card0-DSI-1/dpms
adb shell dmesg | tail -20
```

Expect: `On`, then `Off` with the panel fully dark (DCS display-off plus
sleep-in), and no AOD frame, no 1 Hz refresh, no partial update. Passing this
check confirms the "not reachable" verdict in §6 rather than a capability.

## What this note does not establish

- [I] The SM8250 DSI controller's minor version. Everything about true
  10-bit output hangs on it, and only C5 settles it.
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
