<!-- SPDX-License-Identifier: MIT -->
# Device package changes

Add one `<slug>.md` for each PR that changes the device package payload
or build recipe. Use a unique lowercase slug with hyphen-separated words.
Put the MIT SPDX comment on the first line and a single unindented summary
of the package change on the next line.

[V] At landing, the script increments the patch version, updates the
localrepo manifest, appends the summary to the package README, and removes
the fragment. See [the landing script](../../../scripts/land-device-package).
