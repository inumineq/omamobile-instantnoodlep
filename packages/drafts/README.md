<!-- SPDX-License-Identifier: MIT -->
# Nura userspace drafts

[V] These recipes are drafts. Verification covers metadata, pinned source bytes
and patch application. No packages were built or installed. See the
[packaging audit](../../docs/research/nura-userspace-packaging.md).

[V] On a host with Bash, Arch's `makepkg` and `sha256sum`, run from the
repository root as a regular user. The default cache is
`${XDG_CACHE_HOME:-$HOME/.cache}/omamobile/draft-sources`. Missing or
corrupt sources are fetched and verified against the PKGBUILD SHA-256
checksums before being atomically published to the cache. Every hit is
verified as well.

```sh
scripts/check-all
packages/drafts/check-drafts --cache /path/to/source-cache
```

[V] For a strictly offline check, prepopulate a directory using the URL
basename or the explicit name before `::`. For pmaports entries, cache the
outer patch byte-for-byte, before extracting any inner diffs. A missing
or corrupt source causes this mode to fail without fetching.

```sh
packages/drafts/check-drafts /path/to/source-cache
NURA_DRAFT_SRCDEST=/path/to/source-cache scripts/check-all
```

[V] `check-drafts` runs `makepkg --printsrcinfo` and
`makepkg --verifysource -A -d` for misses, then `makepkg -o -A -d`
with private source and build directories. This verifies all source
checksums and runs `prepare()` without compiling or installing any
package. The checker also reports how many patch hashes it checked.
CI sets `NURA_DRAFT_SRCDEST=--download` to use a fresh temporary cache
on each run. The check reports a skip when `makepkg` is unavailable.
