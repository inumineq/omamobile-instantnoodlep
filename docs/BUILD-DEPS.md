<!-- SPDX-License-Identifier: MIT -->
# Host test dependencies

- [V] Run `scripts/check-all` from an x86_64 Arch Linux checkout. It
  discovers executable files under `tests/` and each package's `test/all`.
  It finishes with the commit email check and Trail lint. The default commit
  range is `origin/main..HEAD`. Pass a different range as the first argument
  if needed. Sources: `scripts/check-all`, `tests/localrepo.sh`.
- [V] The workflow uses the `archlinux:latest` base packages and installs
  `git gcc clang lld python shellcheck dtc cpio openssh patch gnupg diffutils`. The base image
  supplies `makepkg`, `repo-add`, `repo-remove`, and `bsdtar`. Run the
  tests under an ordinary user as in `.github/workflows/check.yml`. For
  Docker, the workflow uses `--init` to reap the power baseline fixture’s
  background writers and enables the encryption fixture’s user namespace
  on the disposable GitHub runner.
- [V] A failed test exits the runner with status 1 after the summary. A
  missing required tool is named before any test runs and exits with status
  2. Run `tests/check-all` to exercise both paths in a fixture.
- [V] The QEMU tests report SKIP when the root/loop-device or kernel
  prerequisites are unavailable. To run them, supply an x86_64 kernel and
  config via `QEMU_KERNEL` and `QEMU_KERNEL_CONFIG`. Run the two test
  executables on a host with root access, loop devices, and the utilities
  listed in `tests/instantnoodlep-cryptroot-qemu` and
  `tests/instantnoodlep-touch-unlock-qemu`.
- [V] The probe test also reports which subtests need an upstream checkout
  (`OMAMOBILE`) or the AOSP boot image tools (`MKBOOTIMG`). The phone-key
  fixture needs unprivileged user namespaces. Sources:
  `tests/instantnoodlep-probe`, `tests/instantnoodlep-encryption`.
