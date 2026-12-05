<!-- SPDX-License-Identifier: MIT -->
# instantnoodlep RAM-boot bench

[V] The existing daily plan and manual runbook cover RAM boot and slot B
recovery. Stage a reviewed RAM image and its matching modules using Part R
before using the bench. [Daily K3 plan](../../device/instantnoodlep/DAILY-K3-PLAN.md),
[Daily K3 runbook, Part R](DAILY-K3-RUNBOOK.md#part-r-ram-boot-no-partition-writes).

## Prepare the queue

[V] Create a tab-separated file with one row per item, in run order, with
five fields and no header. The fields are a unique slug, image path, SHA-256
of that image, expected candidate `uname -r`, and check script path.
Relative paths are relative to the queue file. Give the candidate and the
installed daily kernel distinct releases so SSH can distinguish them.
[Queue validation and probes](../../tools/instantnoodlep-bench).

[V] Each check script has one read-only SSH check per line. Accepted lines
are `true`, `test -r /sys/path`, and `test -e /sys/path`, with literal
paths and no shell expansions. A check's exit status determines the result.
Check output and raw transport messages are discarded. Keep queue slugs
free of personal or device identifiers.
[Command allowlist and check loop](../../tools/instantnoodlep-bench).

## Run

[V] The offline integration test exercises the bench using the fake phone and
requires no device or network.

```sh
tests/instantnoodlep-bench
```

[I] The first physical run needs an Omabook with the phone attached, working
USB SSH host keys and credentials, a known daily slot B kernel, and a
candidate staged under Part R. The USB transition, SSH readiness and
timeouts still need hardware verification.

[V] The first argument is a trusted executable called with SSH or fastboot
argv. On a prepared host `env` dispatches those commands from PATH.
`BENCH_HOST` selects the USB SSH target and the optional last argument
sets the state timeout in seconds (default 120). Use a private, dedicated
state directory and retain the same files, target and daily release when
resuming. Run only one bench against a phone.
[Runner and journal](../../tools/instantnoodlep-bench).

```sh
tools/instantnoodlep-bench env queue.tsv bench-state DAILY_KERNEL_RELEASE 120
```

[V] Expect a slug and disposition for each finished item. If RAM SSH misses
its deadline after a successful `fastboot boot`, the bench probes
`getvar current-slot`. A fastboot response records `invalid-no-kernel-handover`.
If fastboot has also stopped answering, the bench records `fail-no-ram-ssh`
as a candidate failure. A timed-out boot command is still invalid.
A failed check after SSH is a test failure. A scratch journal records the
result before the return reboot. An interrupted item without a recorded
result resumes as `invalid-interrupted`. A saved result is retained. The next item starts
only after the daily release is confirmed on a different boot ID. Exit 0
means all items passed, 1 means at least one result failed or was invalid,
and 2 means the run stopped on an input or recovery error.
[State machine and journal](../../tools/instantnoodlep-bench).

## Stop and recover

[V] Before RAM boot, the bench requires `current-slot: b`,
`slot-successful:b: yes` and `slot-unbootable:b: no`. If daily recovery
cannot be confirmed, the queue stops. For a responsive bootloader the
bench checks the same three slot vars before sending `fastboot reboot`.
The bench rechecks the image SHA-256 immediately before RAM boot. A
missing or changed image records `invalid-image-checksum` and takes
the daily recovery path.
[Slot preflight and return path](../../tools/instantnoodlep-bench).

[V] The slot B power plan documents the owner's forced restart as holding
Power + Volume Up for 10–30 seconds.
[Power plan, R6](../../device/instantnoodlep/POWER-M5-PLAN.md#L253).

[I] If the bootloader and USB SSH stay unresponsive, recovery may require
that forced restart. For `fail-no-ram-ssh`, ask the owner whether kernel
text appeared on the screen. The transport probes alone cannot establish
how far the kernel got or whether the cable dropped. If a slot check
changed, stop at Part R's slot check and resolve the slot state with the
owner. After the installed daily kernel is reachable again, resume with
the same arguments. To retest an invalid item, use a fresh queue and
state directory after recovery.
