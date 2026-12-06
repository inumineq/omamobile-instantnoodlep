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

[V] Point `BENCH_USB_SYSFS` at a scratch USB inventory under
`FAKE_PHONE_DIR`. The runner creates host-side USB interface attributes
there when the fake phone enters fastboot and removes them on handoff.
Image basenames select responsive and unresponsive bootloaders, missing
or delayed SSH, and an unavailable USB inventory. See
`tests/instantnoodlep-bench` for the expected outcomes.
