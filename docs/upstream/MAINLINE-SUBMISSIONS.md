<!-- SPDX-License-Identifier: MIT -->
# Mainline submissions: classification and workflow (issue 186)

Scope: issue 186 asks for the mechanics of sending our kernel work upstream —
a classification of every carried commit/series, the submission workflow
(b4 or git send-email), the DCO sign-off chain, and the privacy exclusions.
Nothing is sent by writing this doc; sending stays with the covered tracks.
Per-commit provenance (author name, source, licence, SOB, owner action) is in
[KERNEL-PROVENANCE.md](KERNEL-PROVENANCE.md); the range there is
`git -C ~/src/l log --no-merges origin/omamobile..inumineq/instantnoodlep-k3-daily2-qce-gmu-typec`,
64 commits on the daily branch D (head 32be29867).

## Classification

Classes: **A** = fit for the mainline kernel lists; **B** = fit for upstream
omarchy-mobile (the derekross fork / device packages) only; **C** = device
hack, drop from any upstream series. The 64 commits of D are distributed over
the rows below; the repo-carried modem patches (not in D) get their own rows.

| Series | Commits (short hashes) | Class | Reason | Blocking before send |
| --- | --- | --- | --- | --- |
| Kona root-compatible replacement (SMEM SoC-ID fallback in ubwc, pd-mapper, cpufreq-dt-platdev) | 365266a4f, fa0731ea7, aaf46a9ab | A | Generic SoC-property fix; root-compatible matching is the fragile part this replaces. Design in KONA-ROOT-DESIGN.md, prepared as "upstreamable" in closed PR 84 | SOB missing on all three; W=1 builds; unknown-SoC-ID test (audit 04 A13) |
| GMU fw_devlink sync_state | bd566b604 | A | Generic driver-core interaction fix in drm/msm/adreno; patch mirrored in device/instantnoodlep/patches/pm/ | SOB; phone gate PM-PLAN 4.5 not run |
| Sony IMX471 DT support (binding + OF enumeration + board enable) | 0e3a40b96, 25f148fd9, a6e003033 | A | New sensor DT enumeration on top of the in-tree ACPI-only driver, plus binding; SOBs present | Phone gate CAMERA-PLAN 9.1 (streaming unverified) |
| TFA987x speaker-amp series (binding in D + driver patch carried in the repo) | 30179a9fb (+ device/instantnoodlep/patches/audio-tfa987x/) | A | New ASoC codec driver, no vendor firmware or calibration data; gates green (worked example below) | SOB on the binding; phone gate AUDIO-M5-PLAN 9 (first sound unverified) |
| Awinic AW8697 haptics (binding + driver) | ebb448f02, 53abaac40 | A | Input driver + binding; imported driver is GPL-2.0-only with Luca Weiss's copyright preserved, no vendor waveform firmware | SOB; no maintainer has accepted the bring-up driver yet [I] |
| Samsung AMS678UW01 panel (binding + DRM panel driver) | 038b58878, d670b84b6 | A, with caveat | New DRM panel driver; SOBs present; driver generated with the public panel-driver-generator from the vendor DT | Licence/method of the vendor-DT-derived init sequences must be proven before posting [I: audit 10, Licens og ophav — hold vendor-derived register data out until proven] |
| Board DTS bring-up series for sm8250-oneplus-instantnoodlep (base board, UFS, USB, touch, keys, GPU, PM8009, Wi-Fi/BT, serial alias, gauge, ramoops, Type-C port/role switch, DP, display, audio nodes, ADSP/SLPI, haptics/torch, charger nodes, camera) | 7a4da9692, bb3afc25f, 8b076e71d, 284e61345, 405b50ea7, e3552ee8c, 88bd68943, f9f70c9ec, 3de481f9c, 49df00647, 551e80b28, 1d034afc2, 82356a47c, 3aa99ca31, 7776abae6, 9b4c0f323, 36c5d6329, 196d3414f, 34a30a7c9, b462c94a8, eaad66e87, f2bf1a42e, 928d8d71e, c30937b7d, 4238e0801, 42a1b3553, 9bf92d6df, 6be23650f, 65d9f6f28, 43a0a99ae, 9d509b0f9, a6e003033 | A (as one board series, binding first) | New board support is mainline material; several commits are ported from the Nura/community trees with credits kept in the messages | Only 24 of 64 commits carry a SOB; send as one dtbs_check-clean series after the driver/binding rows; vendor-derived values review |
| FSA4480 USB2 routing in four-lane DP | 2e5c2b89d | A | Generic typec mux driver fix; verbatim port from the public Nura tree, author SOB present | Series hygiene only |
| QMP/DP link-rate and DP-enable fixes | 65d9f6f28, 6be23650f | A (DTS parts ride with the board series; any drm/msm-side fix goes to dri-devel) | DisplayPort link rates up to HBR3 and DP enablement; ports with author SOB | None beyond SOB (present) |
| Qualcomm PM8150B charger (driver + binding + pm8150b.dtsi + fixes) | 879d253b3, e8b80f131, 42a1b3553, 9bf92d6df, ff3eb881a, 5cc0e7c21, 4e117fe8a, 284633eb8, 3a8c545d6, 1d9be8943, dff74252a, e19809d5b | A | New power-supply driver based on the in-tree PMI8998 plus fixes; Roman Kuraev's fixes carry his SOB | Base driver needs Teguh Sobirin's SOB; Timo's three commits need his; e19809d5b's stock-derived constants need the licence check from KERNEL-PROVENANCE.md |
| PCIe msi-parent binding (repo modem patch 0004) | device/instantnoodlep/patches/instantnoodlep/kernel-modem/0004 | A | Binding change for QCOM PCIe sm8250, allows an external MSI parent | Rides with the modem series; phone-gated |
| Modem flashless SDX55 binding + board DTS (repo modem patches 0001, 0003) | same directory, 0001 and 0003 | A | DT binding + board nodes for the flashless modem | Private-state policy (MODEM-M5-DELTA gates A-C) blocks the phone test, not the DT send |
| Daily-candidate commits (peripheral-only USB, camera off, i2c15/haptics, slpi merge fix, 5 V sink, op-sink-microwatt, daily Type-C role switching) | c5e256242, 67abd0378, 31a2c5e75, 3b00ba82f, 43a0a99ae, 9d509b0f9, 32be29867 | B | Daily-candidate choices of the omamobile device branch, not mainline material | Send only as a PR to the omamobile fork |
| Device config fragment (SLPI/SSC dependencies) | 387e5a362 | B | Per-device config fragments are the omamobile packaging model; mainline takes defconfig + DT only | omamobile fork PR only |
| Device hacks to drop | 3f0630b87, 1e3599331, dd3b94625, b1e9ea484 | C | DO NOT UPSTREAM markers: stock-dtbo root-compatible match, its revert, the community charging_enabled property, the manual-load charger alias | Convert charging_enabled to mainline charge_behaviour before any future send; the rest stay local |
| Sahara loader in its current form (repo modem patch 0002) | device/instantnoodlep/patches/instantnoodlep/kernel-modem/0002 | C (current form) | Bounded image-only MHI Sahara loader; LEDGER marks it mainline-ready, but audit 04 A14 rules the current form a device hack while the private-state policy is open | Owner decision on EFS/NV/DDR handling (MODEM-M5-DELTA); rework before sending |

## Submission workflow

### Tools: b4 or git send-email

Recommended: **b4**, because it tracks the series on lore and collects review
tags back into the branch. Alternative: `git format-patch` + `git send-email`
with exactly the same gates — the requirements do not differ. Either way the
series leaves from a clean branch based on the current maintainer tree
(linux-next for mainline, the omamobile branch for the omarchy-mobile fork).

1. Clean the series on that base branch: drop every class-C commit, add the
   missing SOBs, keep the original credits.
2. Run the per-series checklist (below) until green.
3. `scripts/get_maintainer.pl` on each patch: it prints the target lists and
   maintainers (addresses are produced at send time, never stored in docs).
4. Write the cover letter: what and why, version history, testing summary,
   open questions. Class-B series go to the omamobile fork as a PR instead.
5. Send: `b4 prep` the series, `b4 prep --cover-letter` for the cover, then
   `b4 send` (or `git send-email` on the format-patch output).
6. After replies, `b4 shazam` to collect Reviewed-by/Tested-by/Acked-by into
   the branch; iterate with new `[PATCH vN]` versions via b4, and never rebase
   a series that already has replies without saying so in the cover letter.

### DCO and the sign-off chain

- Every commit in a sent series needs a `Signed-off-by:` from a human who
  wrote or reviewed it (Developer Certificate of Origin); the kernel's
  tooling rejects series without it.
- Own commits (the owner authored 46 of the 64): the owner signs. 40 of the 64
  currently lack any SOB — that is the gap this closes.
- Third-party commits: keep the original author and their SOB where present
  (Roman Kuraev's 9 commits; Timo's display/panel commits). Where the author
  did not sign (879d253b3 by Teguh Sobirin; ff3eb881a, dff74252a, e19809d5b by
  Timo), ask the author on the list for a SOB, or record an Acked-by, or the
  owner re-authors the change with the provenance kept in the message and
  signs it himself.
- LLM-authored commits (32be29867 authored by an LLM agent; bd566b604
  co-authored by one): an LLM cannot hold the DCO. The owner must review the
  change and add his own SOB; disclose tool assistance in the cover letter
  where the list asks for it.
- **The one owner decision still open (issue 186):** which identity signs on
  the lists. AGENTS.md rule 4a pins the GitHub noreply address for the owner's
  commits in this repo; issue 91 ruled that a public DCO identity in a trailer
  is not private data. Options: (a) sign list submissions with the same
  noreply identity — one identity everywhere, but some maintainers treat an
  unreachable address as a smell; (b) the owner designates a separate reachable
  identity used only in list postings, kept out of this repo and out of the
  commits here. Record the decision in this section when made. This doc stores
  no address either way. [I: decision pending with the owner]

### Per-series checklist (run before every send)

- `scripts/checkpatch.pl --strict`: 0 errors, 0 warnings, 0 checks.
- DT bindings: `dt_binding_check` clean; bindings go first in the series and to
  the devicetree list with its maintainers.
- `W=1` build of every touched driver; `dtbs_check` for DTS changes.
- `scripts/get_maintainer.pl` on each patch for recipients (list names: the
  subsystem list plus linux-kernel; Qualcomm SoC changes also to the
  linux-arm-msm list; devicetree changes to the devicetree list; ASoC to the
  ALSA development list; DRM to dri-devel; USB/typec to the USB list; input to
  the input list; power-supply to the power-supply/pm list).
- Cover letter with version history and a testing summary; no private data.
- Trailer hygiene: mainline does not recognise `Assisted-by`; strip LLM
  `Assisted-by`/co-author trailers from the sent series (keep them in our
  branch) and disclose tool use in the cover letter where asked;
  `Co-developed-by` only for human co-authors who also sign off.

### Worked example: the TFA987x series to "ready to post"

Patch: `device/instantnoodlep/patches/audio-tfa987x/0001-ASoC-codecs-add-NXP-Goodix-TFA987X-TFA9872-9873-9874.patch`
plus the `nxp,tfa987x.yaml` binding already in the base branch.
[V: patches/audio-tfa987x/README.md — `tfa987x.o` compiles with zero
warnings (clang 23.1.3, ARCH=arm64 LLVM=1), `dt_binding_check` clean,
`checkpatch.pl --strict` 0/0/0 over 651 lines; run 2026-11-18.]
Walk-through, without changing the patch: (1) apply to a fresh linux-next
branch; (2) re-run the three gates above; (3) `get_maintainer.pl` names the
ASoC maintainers and the ALSA development list for the driver (plus
linux-kernel), and the devicetree list for the binding; (4) `b4 prep` the
two-patch series with a cover letter ("ASoC: add NXP/Goodix TFA987x codec
driver — no vendor firmware or calibration data; compile- and
binding-checked; on-device sound test still pending"); (5) `b4 send`;
(6) `b4 shazam` after replies. The patch content does not change in this
walk-through [V: issue 186 scope].

### Privacy exclusions for any public posting (AGENTS.md rules 4/4a)

- Never post: device serials, IMEI codes, MAC addresses, personal contact
  details (e-mail, phone, home address), anything from `captures/`, private modem
  data (EFS/NV/DDR, dumps, persistence state), proprietary firmware, vendor
  tuning data or decompiled code.
- Commit messages in a sent series carry only the chosen sign-off identity —
  no personal address in any trailer.
- Scrub test logs before quoting them in a cover letter: quote the fact (for
  example "charges from 88 % to 100 % in about 50 minutes"), never the capture
  file.
- These two docs contain no addresses on purpose: a grep for the at-sign
  character on each prints 0.

## Evidence

- [V] Range, count and SOB census: commands and numbers in KERNEL-PROVENANCE.md
  (64 commits; 24 with SOB, 40 without).
- [V] Issue 186 scope and done-when; `docs/upstream/LEDGER.md` homes and
  blockers per carried patch; audit 2026-12-05 section 04 rows A8 and A14;
  audit 2026-12-05 section 10 "Licens og ophav" for the licence/provenance
  facts reused above.
- [I] Items marked [I] in the tables: the sign-off identity decision, the
  vendor-DT-derived sequence licence, maintainer acceptance of the AW8697
  driver.
