<!-- SPDX-License-Identifier: MIT -->
# Nura userspace drafts

[V] These recipes are drafts. Verification covers metadata, pinned source bytes
and patch application. No packages were built or installed. See the
[packaging audit](../../docs/research/nura-userspace-packaging.md).

[V] On a host with Bash, Arch's `makepkg` and `sha256sum`, put the source
archives and raw patches from each PKGBUILD in one local cache directory.
Use the URL basename or the explicit name before `::`. For pmaports entries,
cache the outer patch byte-for-byte, before extracting any inner diffs. Run
from the repository root as a regular user:

```sh
packages/drafts/check-drafts /path/to/source-cache
NURA_DRAFT_SRCDEST=/path/to/source-cache scripts/check-all
```

[V] `check-drafts` runs `makepkg --printsrcinfo` and
`SRCDEST=<cache> makepkg -o -A -d` in a temporary build directory. This
verifies all source checksums and runs `prepare()` without compiling or
installing any package. The checker also reports how many patch hashes it
checked. With no cache override, `scripts/check-all` uses `--download` to
populate a temporary source cache. The check reports a skip when
`makepkg` is unavailable.
