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
| TFA987x speaker-amp series (binding commit in D + driver patch carried in the repo) | 30179a9fb (+ device/instantnoodlep/patches/audio-tfa987x/) | A | New ASoC codec driver, no vendor firmware or calibration data; offline gates green, W=1 build clean (worked example below) | SOB on the binding (binding checkpatch error until added); MAINTAINERS warning on the new binding file; phone gate AUDIO-M5-PLAN 9 (first sound unverified) |
| Awinic AW8697 haptics (binding + driver) | ebb448f02, 53abaac40 | A | Input driver + binding; imported driver is GPL-2.0-only with Luca Weiss's copyright preserved, no vendor waveform firmware | SOB; no maintainer has accepted the bring-up driver yet [I] |
| Samsung AMS678UW01 panel (binding + DRM panel driver) | 038b58878, d670b84b6 | A, with caveat | New DRM panel driver; SOBs present; driver generated with the public panel-driver-generator from the vendor DT | Licence/method of the vendor-DT-derived init sequences must be proven before posting [I: audit 10, Licens og ophav — hold vendor-derived register data out until proven] |
| Board DTS bring-up series for sm8250-oneplus-instantnoodlep (base board, UFS, USB, touch, keys, GPU, PM8009, Wi-Fi/BT, serial alias, gauge, ramoops, Type-C port/role switch with op-sink-microwatt, display, audio nodes, ADSP/SLPI, haptics/torch) | 7a4da9692, bb3afc25f, 8b076e71d, 284e61345, 405b50ea7, e3552ee8c, 88bd68943, f9f70c9ec, 3de481f9c, 49df00647, 551e80b28, 1d034afc2, 82356a47c, 3aa99ca31, 7776abae6, 9b4c0f323, 36c5d6329, 196d3414f, 34a30a7c9, b462c94a8, eaad66e87, f2bf1a42e, 928d8d71e, c30937b7d, 4238e0801, 9d509b0f9 | A (as one board series, binding first) | New board support is mainline material; several commits are ported from the Nura/community trees with credits kept in the messages. 9d509b0f9 (op-sink-microwatt) is assigned here, not to the daily row: tcpm_fw_get_caps() rejects the 82356a47c connector node without it, so it is board-DTS correctness, class A. Each of the 64 commits is assigned to exactly one row of this table: the charger-node commits 42a1b3553 and 9bf92d6df belong to the PM8150B charger row, the front-camera enable a6e003033 to the IMX471 row, 6be23650f and 65d9f6f28 to the QMP/DP row, and 43a0a99ae to the daily row | Only 24 of 64 commits carry a SOB; send as one dtbs_check-clean series after the driver/binding rows; vendor-derived values review |
| FSA4480 USB2 routing in four-lane DP | 2e5c2b89d | A | Generic typec mux driver fix; verbatim port from the public Nura tree, author SOB present | Series hygiene only |
| QMP/DP link-rate and DP-enable fixes (assigned to this row, not duplicated in the board row) | 65d9f6f28, 6be23650f | A | DisplayPort link rates up to HBR3 (65d9f6f28) and DP enablement (6be23650f); both are board DTS commits sent with the board series to the Qualcomm DT maintainers, grouped here by theme; any drm/msm-side fix would go to dri-devel | None beyond SOB (present) |
| Qualcomm PM8150B charger (driver + binding + pm8150b.dtsi + fixes) | 879d253b3, e8b80f131, 42a1b3553, 9bf92d6df, ff3eb881a, 5cc0e7c21, 4e117fe8a, 284633eb8, 3a8c545d6, 1d9be8943, dff74252a, e19809d5b | A | New power-supply driver based on the in-tree PMI8998 plus fixes; Roman Kuraev's fixes carry his SOB | Base driver needs Teguh Sobirin's SOB; Timo's three commits need his; e19809d5b's stock-derived constants need the licence check from KERNEL-PROVENANCE.md |
| PCIe msi-parent binding (repo modem patch 0004) | patches/instantnoodlep/kernel-modem/0004 | A | Binding change for QCOM PCIe sm8250, allows an external MSI parent | Rides with the modem series; phone-gated |
| Modem flashless SDX55 binding + board DTS (repo modem patches 0001, 0003) | patches/instantnoodlep/kernel-modem/0001 and 0003 | A | DT binding + board nodes for the flashless modem | Private-state policy (MODEM-M5-DELTA gates A-C) blocks the phone test, not the DT send |
| Daily-candidate commits (peripheral-only USB, camera off, i2c15/haptics, slpi merge fix, 5 V sink cap, daily Type-C role switching) | c5e256242, 67abd0378, 31a2c5e75, 3b00ba82f, 43a0a99ae, 32be29867 | B | Daily-candidate choices of the omamobile device branch, not mainline material. 43a0a99ae (5 V sink cap) is assigned here, not to the board row: its message ties it to the daily state where no charger driver is bound (the charger loads by hand only, b1e9ea484) — a cross-series dependency on the class-A PM8150B charger row above, to be dropped or relaxed when that series lands, not a duplicate assignment | Send only as a PR to the omamobile fork |
| Device config fragment (SLPI/SSC dependencies) | 387e5a362 | B | Per-device config fragments are the omamobile packaging model; mainline takes defconfig + DT only | omamobile fork PR only |
| Device hacks to drop | 3f0630b87, 1e3599331, dd3b94625, b1e9ea484 | C | DO NOT UPSTREAM markers: stock-dtbo root-compatible match, its revert, the community charging_enabled property, the manual-load charger alias | Convert charging_enabled to mainline charge_behaviour before any future send; the rest stay local |
| Sahara loader in its current form (repo modem patch 0002) | patches/instantnoodlep/kernel-modem/0002 | C (current form) | Bounded image-only MHI Sahara loader; LEDGER marks it mainline-ready, but audit 04 A14 rules the current form a device hack while the private-state policy is open | Owner decision on EFS/NV/DDR handling (MODEM-M5-DELTA, see "Decisions for the owner"); rework before sending |

## Submission workflow

### Tools: b4 or git send-email

Recommended: **b4**, because it tracks the series on lore and collects review
tags back into the branch. Alternative: `git format-patch` + `git send-email`
with exactly the same gates — the requirements do not differ. Either way the
series leaves from a clean branch based on the target's own tree: for mainline,
the subsystem maintainer's tree and branch as given by the `T:` entry in
MAINTAINERS and that subsystem's own instructions — the kernel's
submitting-patches guide says most subsystem maintainers run their own trees
and want patches prepared against those; linux-next is for integration checks
when no subsystem tree applies. For class-B series, the omamobile branch of
the omarchy-mobile fork. [V: kernel.org submitting-patches, "Obtain a current
source tree"]

1. Clean the series on that base branch: drop every class-C commit, add the
   missing SOBs, keep the original credits.
2. Run the per-series checklist (below) until green.
3. `scripts/get_maintainer.pl` on each patch: it prints the target lists and
   maintainers (addresses are produced at send time, never stored in docs).
4. Write the cover letter: what and why, version history, testing summary,
   open questions. Class-B series go to the omamobile fork as a PR instead.
5. Send: initialize the b4 series first — on an existing branch run
   `b4 prep -e <base>` (enrolls that branch with `<base>` as the fork-point
   tracking base), or create the topical branch up front with
   `b4 prep -n <name>` before adding the commits. Then set the recipients
   with `b4 prep --auto-to-cc` (runs get_maintainer.pl against MAINTAINERS
   and adds the found lists/maintainers as To/Cc in the cover letter) before
   the send step, `b4 prep --edit-cover` for the cover letter
   (non-interactive: `b4 prep --show-cover` > file, edit, then
   `b4 prep --cover-from-file file`), then `b4 send` (or `git send-email` on
   the format-patch output). [V: b4 contributor prep docs]
6. After replies, `b4 trailers --update` (add `-i` to review each trailer
   before applying) to collect Reviewed-by/Tested-by/Acked-by into the branch
   commits. Do not run `b4 shazam` on a contributor branch: shazam retrieves a
   posted series and applies it to the current branch (maintainer-side), so on
   your own branch it would apply the posted patches on top of your work.
   Iterate with new `[PATCH vN]` versions via b4, and never rebase a series
   that already has replies without saying so in the cover letter.
   [V: b4 contributor trailers docs; b4 am,shazam docs]

### DCO and the sign-off chain

- Every commit in a sent series needs a `Signed-off-by:` from a human who can
  certify the Developer's Certificate of Origin 1.1 clauses (a)–(d), using a
  known identity — the kernel guide says there are "no anonymous
  contributions". `Acked-by:` and `Reviewed-by:` record review and acceptance
  but are not sign-offs and never satisfy the DCO. [V: kernel.org
  submitting-patches, "Sign your work" and "When to use Acked-by: ..."]
- Own commits (the owner authored 46 of the 64): the owner signs. 40 of the 64
  currently lack any SOB — that is the gap this closes.
- Third-party commits: preserve the original attribution — never re-author a
  commit to fix a missing trailer; the SoB chain must reflect the real route,
  with the first SoB signalling primary authorship and the last SoB always
  that of the developer submitting the patch. Keep the original author and
  their SOB where present (Roman Kuraev's 9 commits; Timo's display/panel
  commits). Where the author did not sign (879d253b3 by Teguh Sobirin;
  ff3eb881a, dff74252a, e19809d5b by Timo), ask the author to add their own
  SoB (a reply on the list is collected with `b4 trailers --update`).
  Independently of that, the owner as the human submitter adds his own SoB
  last, certifying DCO clause (b) where the work is under an appropriate open
  licence. An Acked-by from anyone does not substitute for either sign-off.
- LLM-authored commits (32be29867 authored by an LLM agent; bd566b604
  co-authored by one): per the kernel's AI-coding-assistants guidance, AI
  agents MUST NOT add Signed-off-by tags — only humans can legally certify the
  DCO. The human submitter (the owner) reviews all LLM-generated code, ensures
  licensing compliance, adds his own SoB, and takes full responsibility for
  the contribution; disclose tool assistance in the cover letter where the
  list asks for it. [V: kernel.org process/coding-assistants]
- The sign-off identity the owner will use on the lists is an open owner
  decision — see "Decisions for the owner" below. This doc stores no address
  either way.

### Per-series checklist (run before every send)

- `scripts/checkpatch.pl --strict`: 0 errors, 0 warnings, 0 checks.
- DT bindings: `dt_binding_check` clean; bindings go first in the series and to
  the devicetree list with its maintainers.
- `W=1` build of every touched driver; `dtbs_check` for DTS changes.
- `scripts/get_maintainer.pl` on each patch for recipients: the subsystem
  list(s) it prints (Qualcomm SoC changes also to the linux-arm-msm list;
  DT bindings to the devicetree list; ASoC to the linux-sound list; DRM to
  dri-devel; USB/typec to the USB list; input to the input list; power-supply
  to the power-supply list). `linux-kernel` is a list of last resort, used
  only for patches that have no subsystem-specific list. [V: kernel.org
  submitting-patches] Addresses are produced at send time, never stored in
  docs.
- Cover letter with version history and a testing summary; no private data.
- Trailer hygiene: mainline does not recognise `Assisted-by`; strip LLM
  `Assisted-by`/co-author trailers from the sent series (keep them in our
  branch) and disclose tool use in the cover letter where asked;
  `Co-developed-by` only for human co-authors who also sign off.

### Worked example: the TFA987x series walked through the checklist (nothing sent)

Series: two patches, binding first.

1. `30179a9fb` — "dt-bindings: sound: add NXP/Goodix TFA9872/9873/9874", adds
   `Documentation/devicetree/bindings/sound/nxp,tfa987x.yaml` (SPDX
   `(GPL-2.0-only OR BSD-2-Clause)`), from the daily branch D. The binding is
   NOT in `origin/omamobile` (`317d87dc`) [V: `git -C ~/src/l cat-file -e
   origin/omamobile:Documentation/devicetree/bindings/sound/nxp,tfa987x.yaml`
   fails, run 2026-12-05], so it must be an explicit patch of the series, not
   assumed present in the base.
2. `device/instantnoodlep/patches/audio-tfa987x/0001-ASoC-codecs-add-NXP-Goodix-TFA987X-TFA9872-9873-9874.patch`
   — driver `sound/soc/codecs/tfa987x.c` (SPDX `GPL-2.0-only`).

Checklist run and recorded results (no send). Each patch was checked on a
clean two-patch send base: a scratch worktree at `origin/omamobile`
(`317d87dc`, which does not contain the binding) with both patches applied
(the ASoC maintainer tree is not available locally):

- checkpatch `--strict`, per patch [V: run 2026-12-05 with the kernel tree's
  checkpatch.pl; its SPDX sub-check was skipped — no Python ply installed]:
  - driver patch (`0001-ASoC-...patch`): 0 errors, 0 warnings, 0 checks over
    651 lines. Run alone on a tree without the binding it additionally
    warns about the three undocumented `nxp,tfa987x` compatibles. First
    recorded 2026-11-18 in patches/audio-tfa987x/README.md.
  - binding patch (`git format-patch -1 30179a9fb`): 1 error (missing
    `Signed-off-by:`), 1 warning (added file — does MAINTAINERS need
    updating?), 0 checks over 76 lines. Both unresolved: the SOB is added at
    send time, the MAINTAINERS entry is an open question.
- compile: `tfa987x.o` builds with zero warnings (clang 23.1.3,
  `ARCH=arm64 LLVM=1`) [V: patches/audio-tfa987x/README.md, run 2026-11-18].
- `dt_binding_check` on `nxp,tfa987x.yaml`: clean (CHKDT/LINT/STYLE/DTEX/DTC)
  [V: same README, dtschema 2026.9].
- W=1 build of the touched driver on the same two-patch send base:
  `make ARCH=arm64 LLVM=1 W=1 sound/soc/codecs/tfa987x.o` → `CC [M]
  sound/soc/codecs/tfa987x.o`, exit 0, zero warnings (clang 23.1.5)
  [V: run 2026-12-05 in the scratch worktree].
- Recipients, recorded without sending: `scripts/get_maintainer.pl`
  (MAINTAINERS at the D head) on `sound/soc/codecs/tfa987x.c` and on
  `Documentation/devicetree/bindings/sound/nxp,tfa987x.yaml` names the ASoC
  maintainers (Liam Girdwood, Mark Brown) and the SOUND maintainers (Jaroslav
  Kysela, Takashi Iwai), and the devicetree maintainers (Rob Herring,
  Krzysztof Kozlowski, Conor Dooley); lists: the linux-sound list (ASoC) and
  the devicetree list. `linux-kernel` is not added — it is a last-resort list
  and subsystem lists exist. [V: run 2026-12-05; kernel.org submitting-patches]
  Addresses are resolved at send time, never stored here.
- Cover letter draft (v1, not sent):

  ```
  ASoC: add NXP/Goodix TFA987x (TFA9872/9873/9874) codec driver

  The OnePlus 8 Pro carries two TFA9874 speaker amplifiers on i2c15. This
  series adds the DT binding and an ASoC codec driver that programs the chips
  directly over I2C. No vendor firmware, calibration data or decompiled code
  is included; register field definitions are credited to the public
  GPL-2.0-only community driver (NXP 2014-2020 register definitions). The
  boost-converter DT ABI is deliberately not exposed.

  Testing: tfa987x.o compiles with zero warnings (clang 23.1.3, ARCH=arm64
  LLVM=1), also under W=1 (clang 23.1.5), dt_binding_check clean for the
  binding, checkpatch --strict 0/0/0 on the driver patch. The on-device
  sound test is still pending (phone-gated, AUDIO-M5-PLAN 9). Version
  history: v1.
  ```

Send mechanics on the send branch (not done here, nothing is sent by this
doc): enroll the send branch with `b4 prep -e <ASoC base>` (or create it
with `b4 prep -n <name>`), `b4 prep --auto-to-cc` for the recipients,
`b4 prep --edit-cover` with the cover above, add the owner's SOB to
30179a9fb (it has none), then `b4 send`; after replies `b4 trailers
--update`. The patch content does not change in this walk-through [V:
issue 186 scope]. Status: the example stays explicitly pending — nothing is
sent — until the binding patch's checkpatch error (the missing SOB, added
at send time) and its MAINTAINERS warning are resolved.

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

## Decisions for the owner

1. **List sign-off identity (issue 186 done-when 1).** Which identity signs
   list submissions. AGENTS.md rule 4a pins the GitHub noreply address for the
   owner's commits in this repo; issue 91 ruled that a public DCO identity in
   a trailer is not private data; the kernel requires a known identity for the
   SoB. Options:
   - (a) sign list submissions with the same GitHub noreply identity — one
     identity everywhere; cost: some maintainers treat an unreachable address
     as a smell and may ask for a reachable one;
   - (b) the owner designates a separate reachable identity used only in list
     postings, kept out of this repo and out of the commits here — cost: two
     identities to keep consistent, and this repo cannot record which one was
     used.
   Every workflow step above holds under either option; this doc stores no
   address either way. [I: decision pending with the owner] Issue 186
   done-when 1 is not met until the owner records the choice; that decision
   stays with the owner, outside the files of this PR.
2. **Sahara loader EFS/NV/DDR handling (MODEM-M5-DELTA)** — referenced by the
   class-C row in the classification table: whether and how the loader may
   touch modem private state decides whether repo modem patch 0002 can ever
   leave class C. [I: decision pending with the owner]

## Evidence

- [V] Range, count and SOB census: commands and numbers in KERNEL-PROVENANCE.md
  (64 commits; 24 with SOB, 40 without).
- [V] Issue 186 scope and done-when; `docs/upstream/LEDGER.md` homes and
  blockers per carried patch; audit 2026-12-05 section 04 rows A8 and A14;
  audit 2026-12-05 section 10 "Licens og ophav" for the licence/provenance
  facts reused above.
- [V] Workflow commands checked against the tools' own documentation on
  2026-12-05: b4 contributor prep (`b4 prep -n`, `b4 prep -e`,
  `b4 prep --auto-to-cc`, `b4 prep --edit-cover`, `--show-cover`,
  `--cover-from-file`), b4 contributor trailers (`b4 trailers --update`), b4
  am/shazam (shazam applies a posted series to the current branch), and the
  kernel's submitting-patches guide (subsystem `T:` tree as the base,
  linux-kernel a list of last resort, DCO sign-off rules) and
  process/coding-assistants (AI agents must not add Signed-off-by).
- [V] Worked example: checkpatch re-run 2026-12-05 on both patches of a
  clean two-patch send base (driver 0/0/0 over 651 lines; binding 1 error +
  1 warning over 76 lines); W=1 build of tfa987x.o run 2026-12-05 (exit 0,
  zero warnings, clang 23.1.5); get_maintainer.pl run 2026-12-05 on the
  driver and binding paths (recipients recorded above);
  `origin/omamobile` checked not to contain `nxp,tfa987x.yaml`; SPDX
  headers read with `git show` on the D head.
- [I] Items marked [I] in the tables: the sign-off identity decision and the
  Sahara EFS/NV/DDR decision (both under "Decisions for the owner"), the
  vendor-DT-derived sequence licence, maintainer acceptance of the AW8697
  driver.
- Index link (issue 186 done-when 3): `docs/upstream/README.md` or
  `docs/upstream/LEDGER.md` should link this doc; both are shared files in
  this wave, so the link is left to the coordinator. Issue 186 therefore
  stays open until the owner records the sign-off identity decision above
  and the coordinator adds the index link; this doc does not close it.
