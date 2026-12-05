<!-- SPDX-License-Identifier: MIT -->
# Drift fixtures

[V] `tests/instantnoodlep-drift` stages the baseline package in a temporary
root and generates an Arch local database from its staged paths. It clones
that root for the three differences in `payload-drift.expected` and checks
additional cases for unit enablement, recursive ownership, generated path
counts, sensitive paths and unit names, unreadable directories, mtree
attribution and build provenance.

`public-paths.txt` supplies the tracked public names for a temporary Git
repository. The test checks the public report against that set and the
staged device package, then verifies that withheld names appear in the
mode-600 private report.
