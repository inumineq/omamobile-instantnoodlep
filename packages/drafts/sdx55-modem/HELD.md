<!-- SPDX-License-Identifier: MIT -->
# SDX55 modem helpers held

[V] The Nura pin `498f769` has no repository-wide licence, and the loose
GNSS, SIM and state scripts and their supporting rules, drop-ins and unit
have no established grant. The readiness drop-in and modprobe configuration
also depend on the held SIM helper. Source: `git show 498f769:modem/<file>`.

[I] Release the ordinary runtime pieces after darknagel and any other
copyright holders publish a redistribution grant covering the specific
files, or replace them with independently licensed public implementations.

[V] The devcoredump hook and `modem/efssave.py` handle EFS and raw dumps.
`modem/rfsd.py` mounts the modem partition and permits backed writes.
`modem/install.sh` includes owner-local firmware and private-state steps.
These paths are excluded under `AGENTS.md` and `MODEM-M5-DELTA.md`.
[I] A replacement eligible for packaging needs licensed public source and
must run without private EFS/NV/DDR, dumps or modem partition writes.
