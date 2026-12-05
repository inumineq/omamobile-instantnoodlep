<!-- SPDX-License-Identifier: MIT -->
# Drift fixtures

[V] `tests/instantnoodlep-drift` stages the baseline package in a temporary
root and generates an Arch local database from its staged paths. It clones
that root for the three differences in `payload-drift.expected` and checks
additional cases for unit enablement, recursive ownership, generated path
counts, sensitive paths and unit names, unreadable directories, mtree
attribution and build provenance.
