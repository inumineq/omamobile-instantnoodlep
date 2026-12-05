<!-- SPDX-License-Identifier: MIT -->
# Draft PKGBUILDs (not built into any image)

Task V8 (swarm wave 0, 2026-12-05). One draft per packageable Nura userspace
piece, analysed in
[`docs/research/nura-userspace-packaging.md`](../../docs/research/nura-userspace-packaging.md).

Rules for this directory:

- **Drafts only.** Nothing here is referenced by
  `tools/omamobile-localrepo-packages.tsv`, the image build or any runbook.
  Landing a draft means moving it out of `drafts/`, resolving the Arch
  details marked `TODO(land)` and listing it in the package TSV in a
  separate change.
- **Sources are pinned by URL and commit**, with sha256 sums computed from
  those URLs on 2026-12-05. Nura-side files are pinned at the reference
  clone commit `498f76983128d04bda7afde4b0954e427883ed0f`
  (`darknagel/oneplus-instantnoodlep-nura-unofficial`), verified
  byte-identical to the local read-only clone `~/src/nura-ref/nura`.
- Patches that exist only as inner diffs of a Nura pmaports patch are
  extracted in `prepare()` by the `extract_inner` helper instead of being
  copied into this repo.
- Provenance limits (stock camera tuning, `fingerprint/tools/`, private
  modem state, vendor firmware) are honoured: no draft packages any of them.
  See the research note, "What must stay out".

Checks run on every draft (2026-12-05): `bash -n` passes. `namcap` is not
installed on this host, so no namcap output is attached; run
`namcap -i PKGBUILD` where it is available before landing.

Known draft-level gaps, all marked `TODO(land)` in the files: exact Arch
-devel package names, systemd unit names of the built daemons, vendoring of
cargo dependencies for `usb-signaller`, and the licence clarification needed
for the header-less Nura scripts (`sdx55-modem`, `sdx55-callaudio`).
