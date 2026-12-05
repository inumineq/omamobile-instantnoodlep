<!-- SPDX-License-Identifier: MIT -->
# Host test dependencies

- [V] Run `scripts/check-all` from an x86_64 Arch Linux checkout. Use a
  host with the required tools, such as omaserver, for `scripts/land`.
  Sources: `tests/localrepo.sh`, `scripts/land`.
- [V] Test entry points are regular files directly under `tests/` that
  are executable or start with a shebang, plus `tests/*/check` and
  `packages/*/test/all`. The latter two naming conventions always
  designate tests. Nothing under `tests/fixtures/` is discovered.
  Every entry point must be executable. Source: `scripts/check-all`.
- [V] The runner clears inherited Git repository overrides before tests,
  then finishes with the commit email check and Trail lint. The default
  commit range is `origin/main..HEAD`. Pass another range as a positional
  argument. Source: `scripts/check-all`.
- [V] The workflow uses `archlinux:latest` and installs
  `git gcc clang lld python shellcheck dtc cpio openssh patch gnupg diffutils ripgrep`.
  The base image supplies `makepkg`, `repo-add`, `repo-remove`, and
  `bsdtar`. Run the tests as an ordinary user. The workflow enables
  user namespaces for the encryption fixture and uses Docker `--init`
  to reap background fixture writers. Source: `.github/workflows/check.yml`.
- [V] The summary lists every reported skip and its reason. A failure
  exits 1 after the summary. A missing required tool, including
  ShellCheck, exits 2 and is named before any test runs. With `--no-skip`,
  any skip fails unless its exact `test: reason` is passed to
  `--allow-skip`. Source: `scripts/check-all`, `tests/check-all`.

## Coverage outside the CI gate

- [V] CI runs with `--no-skip` and allows only the documented
  prerequisite skips. The two QEMU tests do not exercise a guest in CI.
  On a host with root access, loop devices and the listed utilities,
  run those tests directly with a suitable x86_64 kernel and config
  (`QEMU_KERNEL` and `QEMU_KERNEL_CONFIG`).
  Sources: `.github/workflows/check.yml`,
  `tests/instantnoodlep-cryptroot-qemu`,
  `tests/instantnoodlep-touch-unlock-qemu`.
- [V] CI runs the probe CLI checks and generates the disposable SSH key.
  The pure patch checks, initramfs build and refusal checks, AOSP header
  and cpio read-back checks, and generated-DTB and boot image scenarios
  need external source inputs. Supply an upstream checkout (`OMAMOBILE`)
  and the AOSP boot image tools (`MKBOOTIMG` alongside
  `unpack_bootimg.py`) to exercise those subtests. Source:
  `tests/instantnoodlep-probe`.
