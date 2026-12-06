<!-- SPDX-License-Identifier: MIT -->
# Nura userspace drafts

[V] These recipes are drafts. Verification covers metadata, pinned source bytes
and patch application. No packages were built or installed. See the
[packaging audit](../../docs/research/nura-userspace-packaging.md).

[V] On a host with Bash, Arch's `makepkg` and `sha256sum`, put the raw patch
files from each PKGBUILD's pinned `source` URLs in one local cache directory.
Use the URL basename or the explicit name before `::`. For pmaports entries,
cache the outer patch byte-for-byte, before extracting any inner diffs. Run
from the repository root as a regular user:

```sh
packages/drafts/check-drafts /path/to/patch-cache
```

[V] `check-drafts` runs `makepkg --printsrcinfo` and checks cached patch
SHA-256 values. It needs no network access or source archives.
