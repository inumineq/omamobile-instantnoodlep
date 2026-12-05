<!-- SPDX-License-Identifier: MIT -->
# Phone test results: `docs/phone-queue/results/`

One result file per executed queue entry, named `NNN-slug.md` with the same
stem as the queue entry in `docs/phone-queue/`. The format is in
`docs/phone-queue/README.md` (section "Result format"); `scripts/phone-gates
lint` enforces it:

```markdown
<!-- SPDX-License-Identifier: MIT -->
# 004-pr208-g1-suspend-idle

- id: 004-pr208-g1-suspend-idle
- date: 2026-12-10
- outcome: pass | fail | blocked
- image-sha256: <full 64-hex actually booted>
- gates-closed: PM-PLAN G1, PR #208 G1
- evidence: redacted summary
```

Rules:

- `id` must match an existing queue entry; `gates-closed` must name ids that
  exist in `../gates.tsv`.
- Record the full sha256 of the image actually booted or flashed, even when
  the queue entry carried only a prefix.
- Evidence is redacted before it lands here: no serials, IMEI, MAC
  addresses, e-mail addresses or phone numbers (AGENTS.md rules 4 and 4a),
  and nothing copied from `captures/`. Quote the fact, not the file.
- A failed or blocked test still gets a result file; the queue entry stays
  queued and the `Stop condition` that fired is what matters next.

No results yet: the queue was seeded on 2026-12-05 and no session has run
since. [V: `docs/phone-queue/` contains no `NNN-*.md` in `results/` yet.]
