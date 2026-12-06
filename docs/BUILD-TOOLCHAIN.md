<!-- SPDX-License-Identifier: MIT -->
# Building the instantnoodlep daily kernel

[V] The daily source commit is `32be298676d2d4bd190c6e84f573b801f77d9015`
(`instantnoodlep-k3-daily2-qce-gmu-typec`). The source tree is
`96859072c1b73acf918629d4b7469de420dfdcd6`
(`git rev-parse 32be29867^{tree}` on omabook and omaserver).
The original build on omaserver reported
`7.3.0-rc6-instantnoodlep-k3-daily2-qce-gmu-typec`
(`~/android/build/k3-daily2-qce-gmu-typec/include/config/kernel.release`).
Its `.config` is byte-identical to omabook's copy in `artifacts/kernel.config`
(`sha256sum`, both `bf4dd55351e76921ff1f74b9f9007d9075d1e82afba34fb8ca4e4d86dd468488`).

## Toolchain

[V] The builder reads the Clang and LLD version pins from
`device/instantnoodlep/kernel-daily.toolchain`. A mismatch fails before
creating output. An explicit `--allow-toolchain-mismatch` run reports the
mismatch on stderr and records `toolchain_match=false` in the manifest
(`tests/build-kernel`). Omaserver is the only host verified to have both pins.

| Host | Clang | Evidence |
| --- | --- | --- |
| omaserver | 23.1.3, LLD 23.1.3 | [V] `clang --version` and `ld.lld --version`. The original build reports the same versions in `include/generated/compile.h`. |
| omabook | 23.1.5 | [V] `clang --version` on this run. The older successful slim RAM test used 23.1.3 (Trail learning `l-e03ff7fe`). |
| obsidian | Unavailable on the SSH shell's PATH | [V] `ssh obsidian 'clang --version'` reports command not found. |
| macbookpro | Debian 23.1.6 in the recorded daily2 container, Debian 19.1.7 in the older audio-base container | [V] [Daily plan §8](../device/instantnoodlep/DAILY-K3-PLAN.md#8-daily2-candidate-2026-11-18) and Trail learning `l-e03ff7fe`. The current host version is unverified (`ssh macbookpro` could not resolve the host). |

[V] On the same slim source tree, the older clang 19.1.7 build froze at the
splash while the clang 23.1.3 build booted. Both were below the size ceiling
(Trail learning `l-e03ff7fe`). [I] The compiler or its Kconfig feature probes
account for that behavior. The exact cause and this rebuild's boot behavior
remain unverified.

## Build and audit

[V] `scripts/build-kernel` uses Bash, Git, Kbuild with `ARCH=arm64 LLVM=1`,
Python 3, LLVM binutils, GNU tar and zstd. The kernel configuration determines further
Kbuild requirements. The omaserver build used Make 4.4.1, pahole 1.32,
Rust 1.99.1 and zstd 1.5.7 (host version commands). Invoke these commands
from the port repository. The source checkout is read through `git archive`.

```bash
commit=32be298676d2d4bd190c6e84f573b801f77d9015
kernel_repo="$HOME/src/l"
work=$(mktemp -d)
mkdir "$work/source" "$work/config"
git -C "$kernel_repo" archive "$commit" | tar -xf - -C "$work/source"
make -C "$work/source" O="$work/config" ARCH=arm64 LLVM=1 defconfig
mv "$work/config/.config" "$work/base.config"
fragment="$PWD/device/instantnoodlep/kernel-daily.config"
(cd "$work" && source/scripts/kconfig/merge_config.sh -m -Q -O config base.config "$fragment")
make -C "$work/source" O="$work/config" ARCH=arm64 LLVM=1 olddefconfig
JOBS=12 scripts/build-kernel "$kernel_repo" "$commit" "$work/config/.config" "$work/daily"
```

[V] The fragment applies to arm64 `defconfig` on that commit. The config
test resolves Kconfig again with the selected toolchain and compares the
entire result except the generated kernel banner and tool version values.
Feature probes and `CONFIG_LOCALVERSION` remain in the comparison.
With no arguments the test checks the fragment syntax and release suffix
before skipping parity. Pass the original daily `.config` or its
`artifacts/kernel.config` copy as the test's second argument. Run parity
with the same Kconfig tool probes as the original host, including Rust.
The builder warns whenever `olddefconfig` changes the input config.

```bash
tests/instantnoodlep-kernel-config "$work/source" /path/to/original/kernel.config
tests/build-kernel
```

[V] The builder preserves the configured suffix by fixing the Make
`LOCALVERSION` variable to empty and exporting a Git-free kernel tree.
Build user and host are fixed to `kbuild`, build number to `1`, and timestamp
to the UTC epoch. It reads the little-endian arm64 header size at offset
`0x10` and rejects values above `0x2b60000`
([device ceiling](../device/instantnoodlep/KERNEL-SIZE.md#4-size-budget-and-offline-verification-before-any-ram-boot)).
The artifact directory contains `Image`, `Image.gz`, the raw board DTB,
the resolved config, modules in `lib/modules/<release>/` and
`manifest.txt`. The manifest records the exact Clang and LLD version lines,
the pin result, commit and source tree hash, release, size, build stamps
and SHA-256 values. The stripped module-set SHA-256 covers sorted
release-relative `.ko` paths and module contents after stripping DWARF
and GNU build IDs.
The module archive omits checkout links and has fixed ordering, ownership
and timestamps. Module debug objects can still capture build paths.
Run depmod on the destination rootfs after installing modules.

## Repeating the comparison

[V] The original reference is the omaserver
`~/android/build/k3-daily2-qce-gmu-typec` build and its `artifacts/` subdirectory.
For the manifest build, use `~/build/sw-kbuild/daily/artifacts`.
The historical control relink replaced `~/build/sw-kbuild/daily/build` output.
The following commands create a separate control directory and read the
module trees. Pass the directory immediately containing `kernel/` to
the comparison for each module set. Extract the corresponding tarballs to
scratch directories if module staging trees are unavailable.

```bash
ref="$HOME/android/build/k3-daily2-qce-gmu-typec"
work="$HOME/build/sw-kbuild"
commit=32be298676d2d4bd190c6e84f573b801f77d9015
rel=$(cat "$ref/include/config/kernel.release")
JOBS=12 scripts/relink-kernel-control "$ref/source" "$commit" "$ref" "$work/control"
scripts/compare-kernel-build "$ref" "$work/control/build" \
    "$ref/modinst/lib/modules/$rel" "$work/daily/staging/lib/modules/$rel"
```

[V] The control script copies the reference config into fresh Kbuild
output. It reproduces the original temporary and final build stamps and
embedded cpio timestamps before comparing all three inputs. The comparison
reports the raw byte difference and masks each GNU build ID at its location
in the Image. It fails on remaining Image differences or a changed
stripped module set (`tests/compare-kernel-build`).

## Comparison with the daily artifacts

[V] The build on omaserver used `JOBS=12`, the daily commit above and the
original daily `.config` as input. The omaserver source repository was the
daily build's source checkout (`readlink -f ~/android/build/k3-daily2-qce-gmu-typec/source`).
The builder exported the commit from that repository.
The manifest is `~/build/sw-kbuild/daily/artifacts/manifest.txt`.
Both Images are 23,972,352 bytes and report `image_size=0x1780000`
(header offset `0x10`), below the `0x2b60000` ceiling. Both report the
same release. The comparison uses the raw DTB, before any boot-image overlay.

[V] SHA-256 from `sha256sum` in the original and rebuilt artifact directories.

| Artifact | Original | Rebuild |
| --- | --- | --- |
| Image | `78fcf43a2913570d55e73f71bbd17581cf30aa752c6dd92ff3d569cb2171074c` | `f1375738aee3dae1401c07396a569262337a6863971ed1651a08042a0692d35c` |
| Image.gz | `a123120e05e3cd217ecfa60194dfc90da368f3600a4003ccc3e25f3cf91f165b` | `13242f9ebd791d2613896a8575063e0034cc37fec3037a5b2523e0db8f2ea1cd` |
| Board DTB | `7dc10ea777fc8f4d9f029ad49acf31cb0ed939fe961523c8d912155edb243686` | same |
| Modules tar.zst | `6be2c02209f1e549a1f3823cfe479d4b8e8a7e78c16f3ca0f78d31f6ab41b85a` | `66f7a437d4305068efb4be453ac4ff776c6612ceaccd5e605de08197999f6b66` |
| Resolved config | `bf4dd55351e76921ff1f74b9f9007d9075d1e82afba34fb8ca4e4d86dd468488` | same |

- [V] The fixed build identity, number and timestamp change both the
  temporary and final build banners (`strings Image`, kernel
  `init/Makefile`). The fixed timestamp also changes the embedded default
  initramfs entry mtimes to zero (`strings Image`, kernel `usr/Makefile`).
  Different banner lengths shift linked addresses and references to them
  (`diff -u` of the original and rebuilt `System.map`).
  In a control relink on omaserver, restoring the original temporary and
  final banners and the original embedded cpio mtimes left exactly 60
  differing bytes. They were the three 20-byte GNU build IDs from vmlinux,
  the arm64 vDSO and the compat vDSO (`cmp -l`, `llvm-readelf -n`).
  Masking those three IDs in each Image yielded byte-for-byte equality.
- [V] Both Kbuild gzip commands are `gzip -n -f -9`
  (`arch/arm64/boot/.Image.gz.cmd`). Decompressing each with `gzip -dc`
  yields its corresponding raw Image hash.
- [V] The tar listing shows a different archive prefix and fixed ownership
  and timestamps in the rebuild (`tar --numeric-owner -tvf`). The earlier
  archive also includes 11 depmod index files. Both carry identical
  `modules.builtin`, `modules.builtin.modinfo` and `modules.order`.
  After normalizing the archive prefix, all 1,109 `.ko` paths match.
  All raw module hashes differ. Each pair matches byte-for-byte after
  `llvm-strip --strip-debug -R .note.gnu.build-id`. DWARF compilation
  directory paths differ (`llvm-dwarfdump --debug-info`).

[I] The rebuilt kernel still needs the offline pack checks and the
coordinator's gated RAM checks in the daily runbook before any phone use.
