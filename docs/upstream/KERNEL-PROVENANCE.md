<!-- SPDX-License-Identifier: MIT -->
# Kernel provenance: one row per carried commit on the daily branch

Scope: the commits on the daily kernel branch D that are not in its upstream
base — everything this fork carries for the OnePlus 8 Pro (instantnoodlep) on
top of upstream omamobile. Companion doc: [MAINLINE-SUBMISSIONS.md](MAINLINE-SUBMISSIONS.md)
(issue 186) classifies the same commits into mainline / omamobile-only / drop.

## Range, count and command

Kernel tree: `~/src/l` (fork `inumineq/linux-omarchy-mobile`, upstream
`derekross/linux-omarchy-mobile`). [V] The base ref exists:
`origin/omamobile` = `inumineq/omamobile` =
`317d87dc2db0c3580be70a9c6341ca1fbd0a762a`. The head of D exists in that clone
only as the remote-tracking ref
`refs/remotes/inumineq/instantnoodlep-k3-daily2-qce-gmu-typec` (there is no
local branch of that name), so the literal range
`origin/omamobile..instantnoodlep-k3-daily2-qce-gmu-typec` does not resolve;
the same range with the remote shorthand does, and that is the command used:

```
git -C ~/src/l log --no-merges origin/omamobile..inumineq/instantnoodlep-k3-daily2-qce-gmu-typec
```

[V] Count: **64 commits** (`git rev-list --no-merges --count` over the same
range prints 64; the full range including merges is 67 with 3 merges, matching
audit 2026-12-05 section 04). Head of D:
`32be298676d2d4bd190c6e84f573b801f77d9015`. The table below has one row per
commit, oldest first; its row count is 64, equal to the count above.

[V] Sign-off census over the same range: 24 commits carry at least one
`Signed-off-by:` trailer, 40 do not (per-commit loop over
`git cat-file commit <sha>` grepping `^Signed-off-by:`; matches audit 04:
"40 of 64 commits in D without Signed-off-by").

## How to read the table

- Author is the NAME only. No e-mail address appears in this file on purpose
  (AGENTS.md rules 4/4a); a grep for the at-sign character on this file
  prints 0.
- Source names where the change came from: own work, or the named project with
  its pin (commit/tag), as stated in the commit message itself.
- Licence: kernel and DTS work in this project is GPL-2.0 (AGENTS.md rule 5);
  the imported trees carry GPL/SPDX notices on their kernel files [V: audit
  2026-12-05 section 10, "Licens og ophav"]. Rows that add a file quote that
  file's SPDX header verbatim; where one commit touches files with different
  grants (a new binding plus a modified PMIC schema), both are recorded
  [V: `git -C ~/src/l show <commit>:<path>` on each named file, re-checked
  2026-12-05].
- SOB: whether the commit message carries a `Signed-off-by:` trailer, with the
  trailer count in parentheses.
- Owner action: what the owner must sign, or ask someone else for, before the
  commit can travel upstream.

## Table (64 rows, one per commit in the range)

| Hash | Subject | Author (name) | Source of the change | Licence | SOB | Owner action |
| --- | --- | --- | --- | --- | --- | --- |
| 7a4da9692 | dt-bindings: arm: qcom: Document OnePlus 8 Pro | Mikkel Inumineq Jørgensen | Own work by the owner | GPL-2.0 | no | Owner adds Signed-off-by (DCO) under the chosen list identity |
| bb3afc25f | arm64: dts: qcom: Add OnePlus 8 Pro | Mikkel Inumineq Jørgensen | Community SM8250 tree (gitlab.nura.eco/soc/qualcomm-sm8250/linux, tag 7.2.0-dev, commit 66a72dc49013; community authors Pangwalla, Denys Vitali, tomaszduda23, Jianhua Lu), reduced to first-boot needs | GPL-2.0 | no | Owner adds SOB; keep the community authors credited in the commit message |
| 8b076e71d | arm64: dts: qcom: instantnoodlep: Enable UFS | Mikkel Inumineq Jørgensen | Own work; rail names/voltages/loads from the community instantnoodlep DTS (qualcomm-sm8250 tree, tag 7.2.0-dev) | GPL-2.0 | no | Owner adds SOB |
| 284e61345 | arm64: dts: qcom: instantnoodlep: Enable USB peripheral | Mikkel Inumineq Jørgensen | Own work; supplies per the community instantnoodlep DTS (tag 7.2.0-dev) | GPL-2.0 | no | Owner adds SOB |
| 405b50ea7 | arm64: dts: qcom: instantnoodlep: Add touchscreen | Mikkel Inumineq Jørgensen | Own work (touch controller wiring; S6SY761 protocol handled by the in-tree driver) | GPL-2.0 | yes (1) | None; SOB present |
| 038b58878 | dt-bindings: display: panel: Add Samsung AMS678UW01 | Timo | Nura unofficial tree for this phone (github darknagel/oneplus-instantnoodlep-nura-unofficial, commit 498f7698), patch 0001 by Timo — this commit's diff has the same stable patch-id as that patch (07ad8e88c4e3f3de4adc17fa0798645b1479c5e6); Nura patch 0003 only changes the board DTS | GPL-2.0-only OR BSD-2-Clause (SPDX header of samsung,ams678uw01.yaml) | yes (2) | Keep the author SOB; owner adds his own as porter if re-sent |
| d670b84b6 | drm/panel: Add Samsung AMS678UW01 panel driver | Timo | Generated with the public linux-mdss-dsi-panel-driver-generator from the vendor DT of the owner factory image; brightness/PPS fixes squashed from Nura patches 0070/0115, by Timo | GPL-2.0-only (file header of panel-samsung-ams678uw01.c); licence/method of the vendor-DT-derived init sequences unproven [I] | yes (3) | Owner verifies licence/method of the vendor-derived sequences before any list send (audit 10, Licens og ophav); owner adds SOB |
| 9b4c0f323 | arm64: dts: qcom: instantnoodlep: Keep the boot framebuffer clocked | Timo | Split out of Nura patch 0003 by Timo; mainline sm8250-oneplus-common.dtsi precedent | GPL-2.0 | yes (2) | Keep the author SOB |
| 7776abae6 | arm64: dts: qcom: instantnoodlep: Enable display | Timo | Split out of Nura patch 0003 by Timo; L14A/L11C values from the community sm8250-oneplus-instantnoodlep.dts | GPL-2.0 | yes (2) | Keep the author SOB |
| 3f0630b87 | DO NOT UPSTREAM: match the stock dtbo root compatible qcom,kona | Mikkel Inumineq Jørgensen | Own test hack matching the stock dtbo root compatible | GPL-2.0 | no | Drop from any upstream series (device hack; superseded by the kona series) |
| e3552ee8c | arm64: dts: qcom: instantnoodlep: Add power and volume keys | Mikkel Inumineq Jørgensen | Own work; key GPIOs as in the stock DT | GPL-2.0 | yes (1) | None; SOB present |
| 88bd68943 | arm64: dts: qcom: instantnoodlep: Enable the GPU | Mikkel Inumineq Jørgensen | Own work; zap firmware path points at the vendor-signed image from the owner factory image (non-free, device-local) | GPL-2.0 | yes (1) | None; SOB present |
| f9f70c9ec | arm64: dts: qcom: instantnoodlep: Add PM8009 | Mikkel Inumineq Jørgensen | Own work; voltage range per the community SM8250 tree for this board | GPL-2.0 | no | Owner adds SOB |
| 3de481f9c | arm64: dts: qcom: instantnoodlep: Enable Wi-Fi and Bluetooth | Mikkel Inumineq Jørgensen | Own work (QCA6390 PMU, PCIe0, UART6 wiring) | GPL-2.0 | no | Owner adds SOB |
| 49df00647 | arm64: dts: qcom: instantnoodlep: Add a serial alias for the Bluetooth UART | Mikkel Inumineq Jørgensen | Own work; serial-alias shape follows the mainline qrb5165-rb5.dts precedent | GPL-2.0 | no | Owner adds SOB |
| 551e80b28 | arm64: dts: qcom: instantnoodlep: Add the battery fuel gauge | Mikkel Inumineq Jørgensen | Own work; gauge on QUP SE16 at 0x55, 100 kHz per the stock DT | GPL-2.0 | no | Owner adds SOB |
| dd3b94625 | DO NOT UPSTREAM: power: supply: Add the charging_enabled property | Mikkel Inumineq Jørgensen | Community SM8250 kernel property (qualcomm-sm8250 tree, tag sm8250-7.2.0_git20261010, added there to the power_supply core) | GPL-2.0 | no | Drop; mainline has charge_behaviour, convert first |
| 879d253b3 | power: supply: Add the Qualcomm PM8150B charger driver | Teguh Sobirin | Taken unchanged from the community SM8250 kernel (gitlab.nura.eco/soc/qualcomm-sm8250/linux, tag sm8250-7.2.0_git20261010, commit 3c5440e9dd3c), based on the in-tree PMI8998 driver; carries Teguh Sobirin copyright | GPL-2.0-only (SPDX header of qcom_pm8150b_charger.c) | no | Ask Teguh Sobirin for his SOB on the lists; the owner as human submitter meets the DCO clause and signs in his real role (DCO chain in MAINLINE-SUBMISSIONS.md) |
| ff3eb881a | power: supply: qcom_pm8150b: Fix the float voltage encoding | Timo | Own fix by Timo; float-voltage encoding per the vendor smb5 driver; found by naorunaoru | GPL-2.0 | no | Ask Timo for his SOB; the owner as human submitter signs in his real role (MAINLINE-SUBMISSIONS.md) |
| 5cc0e7c21 | power: supply: qcom_pm8150b: read USB telemetry while online | Roman Kuraev | Own fix by Roman Kuraev on top of 879d253b3 | GPL-2.0 | yes (1) | Keep the author SOB |
| 4e117fe8a | power: supply: qcom_pm8150b: release the wake IRQ on detach | Roman Kuraev | Own fix by Roman Kuraev | GPL-2.0 | yes (1) | Keep the author SOB |
| 284633eb8 | power: supply: qcom_pm8150b: scale the USB input current reading | Roman Kuraev | Own fix by Roman Kuraev | GPL-2.0 | yes (1) | Keep the author SOB |
| 3a8c545d6 | power: supply: qcom_pm8150b: report battery over-voltage health | Roman Kuraev | Own fix by Roman Kuraev | GPL-2.0 | yes (1) | Keep the author SOB |
| 1d9be8943 | power: supply: qcom_pm8150b: follow TCPM limits and refresh legacy detection | Roman Kuraev | Own fix by Roman Kuraev; tested on an IN2023 handset | GPL-2.0 | yes (1) | Keep the author SOB |
| dff74252a | power: supply: qcom_pm8150b: keep USB input while VBUS is present | Timo | Own fix by Timo | GPL-2.0 | no | Ask Timo for his SOB; the owner as human submitter signs in his real role (MAINLINE-SUBMISSIONS.md) |
| e19809d5b | power: supply: qcom_pm8150b: charge by the fuel gauge like the stock firmware | Timo | Charging policy ported by Timo from the stock oplus_chg firmware behaviour and stock DT limits; tested on a OnePlus 8 Pro | GPL-2.0; which stock constants are uncopyrightable facts vs vendor expression is unverified [I] | no | Ask Timo for a SOB; owner verifies the stock-derived constants before a list send |
| 42a1b3553 | arm64: dts: qcom: pm8150b: Add the charger and its USB input ADC channels | Mikkel Inumineq Jørgensen | Own work; node shape as in the community SM8250 pm8150b.dtsi (tag sm8250-7.2.0_git20261010) | GPL-2.0 | no | Owner adds SOB |
| 9bf92d6df | arm64: dts: qcom: pm8150b: add the charger source-change interrupt | Roman Kuraev | Own DTS addition by Roman Kuraev | GPL-2.0 | yes (1) | Keep the author SOB |
| e8b80f131 | dt-bindings: power: supply: Add the Qualcomm PM8150B charger | Mikkel Inumineq Jørgensen | Own binding for the qcom_pm8150b charger | GPL-2.0 OR BSD-2-Clause (new qcom,pm8150b-charger.yaml) + GPL-2.0-only (modified mfd/qcom,spmi-pmic.yaml) | no | Owner adds SOB |
| 4238e0801 | arm64: dts: qcom: instantnoodlep: Enable the PM8150B charger | Mikkel Inumineq Jørgensen | Own work; battery node values as in the community kernel battery node, stock 2 A limit | GPL-2.0 | no | Owner adds SOB |
| 1d034afc2 | arm64: dts: qcom: instantnoodlep: Add a pmsg area to ramoops | Mikkel Inumineq Jørgensen | Own work (ramoops pmsg area) | GPL-2.0 | no | Owner adds SOB |
| b1e9ea484 | DO NOT UPSTREAM: power: supply: qcom_pm8150b: load only by hand for testing | Mikkel Inumineq Jørgensen | Own test hack (drops the OF module alias so the charger loads by hand only) | GPL-2.0 | no | Drop from any upstream series (device hack; goes away when charging works unaided) |
| ebb448f02 | dt-bindings: input: Describe Awinic AW8697 actuator parameters | Mikkel Inumineq Jørgensen | Own binding describing the parameters consumed by the public GPL haptics driver in the qualcomm-sm8250 tree (tag 7.2.0-dev) | (GPL-2.0-only OR BSD-2-Clause) (SPDX header of awinic,aw8697.yaml) | no | Owner adds SOB |
| 53abaac40 | Input: aw8695 - add firmware-free AW8697 finite-burst support | Mikkel Inumineq Jørgensen | Port of Luca Weiss's aw8695-haptics driver from the public qualcomm-sm8250 tree, pinned at <https://gitlab.nura.eco/soc/qualcomm-sm8250/linux/-/blob/3c5440e9dd3c3e3b5735ad8f1b22bdfd02c707d9/drivers/input/misc/aw8695-haptics.c> (resolves; GPL-2.0-only header with Luca Weiss's copyright; also tag 7.2.0-dev); copyright preserved; adapted (fixed-point sine at this actuator 170 Hz resonance, no vendor waveform firmware) | GPL-2.0-only for the imported driver (file header) | no | Keep Luca Weiss copyright; owner adds SOB as porter; ask the original author to ack on the lists if reachable |
| 36c5d6329 | arm64: dts: qcom: instantnoodlep: Describe gated haptics and torch | Mikkel Inumineq Jørgensen | Wiring from Nura patches 0074 and 0075 (darknagel tree, commit 4e04b523eefa) | GPL-2.0 | no | Owner adds SOB; keep the Nura credit |
| 196d3414f | arm64: dts: qcom: instantnoodlep: Enable ADSP | Mikkel Inumineq Jørgensen | Board wiring adapted from Nura patch 0005 (commit 4e04b523eefa) by Timo | GPL-2.0 | no | Owner adds SOB; keep the Timo credit |
| 34a30a7c9 | arm64: dts: qcom: instantnoodlep: Enable WCD9385 on SoundWire | Mikkel Inumineq Jørgensen | Board wiring adapted from Nura patch 0005 (4e04b523eefa) | GPL-2.0 | no | Owner adds SOB; keep the Timo credit |
| b462c94a8 | arm64: dts: qcom: instantnoodlep: Describe disabled speaker amplifiers | Mikkel Inumineq Jørgensen | Board wiring adapted from Nura patch 0005 (4e04b523eefa) | GPL-2.0 | no | Owner adds SOB; keep the Timo credit |
| eaad66e87 | arm64: dts: qcom: instantnoodlep: Enable VA digital microphones | Mikkel Inumineq Jørgensen | Board wiring adapted from Nura patch 0005 (4e04b523eefa) | GPL-2.0 | no | Owner adds SOB; keep the Timo credit |
| f2bf1a42e | arm64: dts: qcom: instantnoodlep: Add q6 audio DAIs and sound card | Mikkel Inumineq Jørgensen | Board wiring adapted from Nura patch 0005 (4e04b523eefa) by Timo | GPL-2.0 | no | Owner adds SOB; keep the Timo credit |
| 928d8d71e | arm64: dts: qcom: instantnoodlep: Tidy audio node formatting | Mikkel Inumineq Jørgensen | Own work (formatting tidy) | GPL-2.0 | no | Owner adds SOB |
| 30179a9fb | dt-bindings: sound: add NXP/Goodix TFA9872/9873/9874 | Mikkel Inumineq Jørgensen | Own binding; boost-converter register codes deliberately not exposed (not documented in public sources) | (GPL-2.0-only OR BSD-2-Clause) (SPDX header of nxp,tfa987x.yaml) | no | Owner adds SOB |
| c30937b7d | arm64: dts: qcom: instantnoodlep: Enable SLPI | Mikkel Inumineq Jørgensen | Own work; SLPI firmware is the device-specific image from the owner OTA (non-free, device-local) | GPL-2.0 | yes (1) | None; SOB present |
| 387e5a362 | config: instantnoodlep: Add SLPI and SSC dependency fragment | Mikkel Inumineq Jørgensen | Own device config fragment | GPL-2.0 | yes (1) | None; SOB present (omamobile-only class, see MAINLINE-SUBMISSIONS) |
| 1e3599331 | Revert "DO NOT UPSTREAM: match the stock dtbo root compatible qcom,kona" | Mikkel Inumineq Jørgensen | Own revert of 3f0630b87, local to this tree | GPL-2.0 | no | Drop from any upstream series (local only) |
| 365266a4f | soc: qcom: ubwc: Fall back to the SMEM SoC ID | Mikkel Inumineq Jørgensen | Own work (device/instantnoodlep/KONA-ROOT-DESIGN.md design; prepared in closed PR 84) | GPL-2.0 | no | Owner adds SOB |
| fa0731ea7 | soc: qcom: pd-mapper: Fall back to the SMEM SoC ID | Mikkel Inumineq Jørgensen | Own work (KONA-ROOT-DESIGN.md; PR 84 design) | GPL-2.0 | no | Owner adds SOB |
| aaf46a9ab | cpufreq: dt-platdev: Skip cpufreq-dt when a QCOM cpufreq-hw node exists | Mikkel Inumineq Jørgensen | Own work (KONA-ROOT-DESIGN.md; PR 84 design) | GPL-2.0 | no | Owner adds SOB |
| 0e3a40b96 | dt-bindings: media: Add Sony IMX471 image sensor | Mikkel Inumineq | Own binding; public wiring documented by Nura patch 0012 | (GPL-2.0-only OR BSD-2-Clause) (SPDX header of sony,imx471.yaml) | yes (1) | None; SOB present |
| 25f148fd9 | media: i2c: imx471: Support device tree enumeration | Mikkel Inumineq | Own work; extends the in-tree ACPI-only imx471 driver with OF/I2C matching; wiring per Nura patch 0012 | GPL-2.0 | yes (1) | None; SOB present |
| a6e003033 | arm64: dts: qcom: instantnoodlep: Enable the front camera | Mikkel Inumineq | Own work; board wiring per Nura patch 0012 (link in the commit message) | GPL-2.0 | yes (1) | None; SOB present |
| 82356a47c | arm64: dts: qcom: sm8250-oneplus-instantnoodlep: Add the PM8150B Type-C port, PD PHY, FSA4480 mux and VBUS regulator | Mikkel Inumineq Jørgensen | Ported from the Nura base board DTS plus patch 0060 (darknagel tree, commit 498f7698) and the pmaports community tree (DTS-PORT-PLAN C:751-786) | GPL-2.0 | yes (1) | None; SOB present |
| 3aa99ca31 | arm64: dts: qcom: sm8250-oneplus-instantnoodlep: Switch dwc3 to OTG with a Type-C role switch | Mikkel Inumineq Jørgensen | Own work; graph shape follows the mainline qrb5165-rb5.dts precedent and Nura patch 0095 | GPL-2.0 | yes (1) | None; SOB present |
| 6be23650f | arm64: dts: qcom: sm8250-oneplus-instantnoodlep: enable DisplayPort | Roman Kuraev | Ported by Roman Kuraev from Nura patch 0095 (commit 498f7698), adapted to this kernel base | GPL-2.0 | yes (1) | Keep the author SOB |
| 65d9f6f28 | arm64: dts: qcom: instantnoodlep: allow DisplayPort link rates up to HBR3 | Roman Kuraev | Ported verbatim by Roman Kuraev from Nura patch 0138 (commit 498f7698) | GPL-2.0 | yes (1) | Keep the author SOB |
| 2e5c2b89d | usb: typec: fsa4480: retain USB2 routing in four-lane DP mode | Roman Kuraev | Ported verbatim by Roman Kuraev from Nura patch 0088 (commit 498f7698) | GPL-2.0 | yes (1) | Keep the author SOB |
| 43a0a99ae | arm64: dts: qcom: instantnoodlep: Sink 5 V only until the charger is qualified | Mikkel Inumineq Jørgensen | Own work; stock dtbo sink PDOs observed on the device | GPL-2.0 | yes (1) | None; SOB present |
| 3b00ba82f | arm64: dts: qcom: instantnoodlep: fix the slim-all merge of &slpi | Mikkel Inumineq Jørgensen | Own work (slim-all merge fix) | GPL-2.0 | no | Owner adds SOB |
| 9d509b0f9 | arm64: dts: qcom: instantnoodlep: give the Type-C connector op-sink-microwatt | Mikkel Inumineq Jørgensen | Own work (op-sink-microwatt required by tcpm_fw_get_caps) | GPL-2.0 | no | Owner adds SOB |
| 31a2c5e75 | arm64: dts: qcom: instantnoodlep: slim-all keeps i2c15 on for the FSA4480, enables haptics | Mikkel Inumineq Jørgensen | Own work (slim-all i2c15/haptics fix) | GPL-2.0 | no | Owner adds SOB |
| 67abd0378 | arm64: dts: qcom: instantnoodlep: slim-all keeps the front camera off | Mikkel Inumineq Jørgensen | Own work (slim-all keeps camera off) | GPL-2.0 | no | Owner adds SOB |
| c5e256242 | arm64: dts: qcom: instantnoodlep: Keep daily USB peripheral-only | Mikkel Inumineq | Own work (daily candidate keeps USB peripheral-only) | GPL-2.0 | no | Owner adds SOB |
| bd566b604 | drm/msm/adreno: bind the GMU device so fw_devlink sync_state can complete | Mikkel Inumineq Jørgensen | Own work; co-authored by an LLM agent (Mistral Vibe) | GPL-2.0 | no | Owner reviews the change and adds SOB; an LLM cannot hold the DCO |
| 32be29867 | arm64: dts: qcom: enable daily PM8150B Type-C role switching | Codex | Authored by an LLM agent (Codex) on the owner instruction | GPL-2.0 | no | Owner reviews the change and adds SOB; an LLM cannot hold the DCO |

## Named sources behind the table

- **darknagel/oneplus-instantnoodlep-nura-unofficial** (GitHub,
  <https://github.com/darknagel/oneplus-instantnoodlep-nura-unofficial>),
  pinned at commits 498f7698 and 4e04b523eefa; public GPL tree for this exact
  phone; patches 0003, 0005, 0012, 0060, 0070, 0074, 0075, 0088, 0095, 0115,
  0138 are cited in the commit messages above. [V: audit 2026-12-05 section 10
  "Licens og ophav": the clone's kernel files and diffs carry GPL/SPDX
  notices; keep the original credits and review each imported hunk against
  the named public source.]
- **Community SM8250 kernel** (GitLab,
  <https://gitlab.nura.eco/soc/qualcomm-sm8250/linux>), tags 7.2.0-dev and
  sm8250-7.2.0_git20261010, commits 66a72dc49013 and 3c5440e9dd3c: the
  instantnoodlep board DTS (community authors listed in row bb3afc25f), the
  pm8150b.dtsi, the qcom_pm8150b charger driver (Teguh Sobirin, based on the
  in-tree PMI8998 driver) and Luca Weiss's aw8695-haptics driver
  (GPL-2.0-only, pinned at
  <https://gitlab.nura.eco/soc/qualcomm-sm8250/linux/-/blob/3c5440e9dd3c3e3b5735ad8f1b22bdfd02c707d9/drivers/input/misc/aw8695-haptics.c>).
  [V: commit messages of bb3afc25f, 42a1b3553, 879d253b3, 53abaac40; the
  pinned URL resolves and carries the GPL-2.0-only header with Luca Weiss's
  copyright, checked 2026-12-05.]
- **pmaports community tree**, cited via DTS-PORT-PLAN C:751-786 for the
  Type-C wiring in 82356a47c.
- **Stock OnePlus 8 Pro DT/dtbo/firmware from the owner's own factory image**
  (AGENTS.md rule 8): hardware facts only — GPIO numbers, I2C addresses,
  regulator names, sink PDOs, charger limits. Register init sequences,
  DSC/PPS tables and tuning data derived from it are held back until licence
  and method are proven [V: audit 2026-12-05 section 10, "Licens og ophav":
  panel-DSC PPS and stock tuning matrices stay out until then].
- **Mainline precedents** already in the upstream base: qrb5165-rb5.dts,
  sm8150-hdk.dts, sm8250-oneplus-common.dtsi.

## Privacy note

This file records author names only. A grep for the at-sign character prints
0 here: no e-mail address, serial, IMEI or MAC address appears (AGENTS.md
rules 4/4a). The
sign-off identity the owner will use on the lists is decided in
MAINLINE-SUBMISSIONS.md; no address is stored in this repo either way.
