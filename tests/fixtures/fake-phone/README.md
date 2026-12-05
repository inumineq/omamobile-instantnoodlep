<!-- SPDX-License-Identifier: MIT -->
# Fake instantnoodlep

[V] Copy or read the static `sys/` tree from tests that accept a filesystem
root. The files are synthetic examples (see `sys/class/`).

[V] For transport tests, initialize a scratch directory with `mode` containing
`daily` and `generation` containing `1`. Set `FAKE_PHONE_DIR` to that directory
and pass this fixture's `run` executable as the runner. It implements the
bench's SSH and fastboot argv contract using `answers/` and `sys/`. It logs
argv to `calls`. Override a getvar answer by copying a replacement into the
scratch directory with the corresponding filename. See `tests/instantnoodlep-bench`
for initialization and failure injection.
