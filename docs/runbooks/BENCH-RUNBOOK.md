<!-- SPDX-License-Identifier: MIT -->
# instantnoodlep RAM-boot bench

[V] The existing daily plan and manual runbook cover RAM boot and slot B
recovery. Stage a reviewed RAM image and its matching modules using Part R
before using the bench. [Daily K3 plan](../../device/instantnoodlep/DAILY-K3-PLAN.md),
[Daily K3 runbook, Part R](DAILY-K3-RUNBOOK.md#part-r-ram-boot-no-partition-writes).

## Prepare the queue

[V] Create a tab-separated file with one row per item, in run order, with
five required fields and no header. The fields are a unique slug, image
path, SHA-256 of that image, expected candidate `uname -r`, and check script
path. An optional sixth field sets the candidate SSH deadline in seconds.
It defaults to the state timeout. Relative paths are relative to the queue
file. Give the candidate and the installed daily kernel distinct releases
so SSH can distinguish them.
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

[V] Each item reports `upload_seconds` for the whole fastboot boot command
and `ssh_seconds` from its return to the first confirmed candidate release.
Both measurements are in whole seconds. The SSH time is an upper bound at
the probe resolution. `ssh_timing` marks the first observation as on-time
or late. The timing fields survive resume. An elapsed time is `unobserved`
when the necessary timestamps are unavailable, including for a first SSH
observation after the host rebooted. Pending results are printed to standard
error if daily recovery stops the queue.
[State machine and journal](../../tools/instantnoodlep-bench).

[V] After a successful RAM boot request misses its SSH deadline, the bench
probes `getvar current-slot` and looks for the standard fastboot USB
interface on the host. The default inventory is `/sys/bus/usb/devices`.
`BENCH_USB_SYSFS` can point to an equivalent tree for offline tests.
[Host USB scan](../../tools/instantnoodlep-bench),
[AOSP fastboot USB interface matching](https://android.googlesource.com/platform/system/core/%2B/d741c23288096e47928e64a2a27ed764487fe694/fastboot/fastboot.cpp).

[V] After the candidate SSH deadline, the bench alternates bounded SSH and
getvar probes. If SSH first identifies the candidate in diagnosis, recovery
or resume, the bench runs the checks while the candidate is reachable.
Checks already completed before recovery keep their result.
[Handoff and recovery logic](../../tools/instantnoodlep-bench).

| Outcome | Evidence |
| --- | --- |
| `pass` | SSH confirmed the candidate release and all checks passed. |
| `fail` | SSH confirmed the candidate release and a check returned a failure status. |
| `invalid-slot-preflight` | Fastboot did not confirm active slot B, successful B and bootable B. |
| `invalid-image-checksum` | The immediate preboot SHA-256 check could not verify the queued image. |
| `invalid-ram-boot` | The fastboot boot command returned an error. |
| `invalid-no-kernel-handover` | The fastboot boot command timed out or was killed, or fastboot still answered getvar after the boot request. |
| `invalid-bootloader-frozen` | Fastboot stopped answering while a fastboot USB interface was still enumerated. |
| `invalid-no-ram-ssh` | The previously observed fastboot USB interface disappeared and no candidate SSH was confirmed during diagnosis or recovery. The journal asks whether the owner saw kernel text. |
| `invalid-handoff-unknown` | The USB inventory could not establish the transition, or SSH returned an unexpected release and the bench could not identify the handoff. |
| `invalid-late-ssh` | SSH confirmed the candidate late or during recovery, then the bench could not complete the late checks over that transport. |
| `invalid-test-transport` | A check timed out, was killed, or lost SSH after on-time candidate SSH. |
| `invalid-interrupted` | An interrupted item resumed without a recorded disposition, and recovery did not find the candidate. |

[V] A documented ABL freeze also lost USB, so a disappeared interface
alone cannot establish kernel execution.
[Recorded ABL image-size freeze](../../.trail/learnings/2026-11-17-kernel-image-size-above-0x2b60000-hangs-claude.md).

[V] The next item starts only after the daily release is confirmed on a
different boot ID. Exit 0 means all items passed, 1 means at least one result
failed or was invalid, and 2 means the run stopped on an input or recovery
error.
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

[I] Hardware testing needs to establish whether a frozen OnePlus bootloader
stays USB-enumerated and whether the host fastboot client hangs until timeout
or fails promptly against a device that stops answering.

[I] If the bootloader and USB SSH stay unresponsive, recovery may require
that forced restart. For `invalid-no-ram-ssh`, ask the owner whether kernel
text appeared on the screen. The transport probes alone cannot establish
how far the kernel got or whether the cable dropped. If a slot check
changed, stop at Part R's slot check and resolve the slot state with the
owner. After the installed daily kernel is reachable again, resume with
the same arguments. To retest an invalid item, use a fresh queue and
state directory after recovery.
