<!-- SPDX-License-Identifier: MIT -->
# BOOT-IMAGE-MANIFEST: what built a probe boot image

[V] The probe packer,
[`tools/build-instantnoodlep-probe`](../tools/build-instantnoodlep-probe),
edits the board DTB on the way into the boot image: it removes or disables
nodes, changes properties, and adds the overlay sink and the stock board
selectors (`tools/build-instantnoodlep-probe:878-907`). An image alone does
not say which flags produced those edits. [V] Every build now writes
`OUT.manifest.json` beside `OUT.img`
(`tools/build-instantnoodlep-probe:1341-1348`), and `--report IMAGE` prints
the DTB differences between the input DTB and a packed image
(`tools/build-instantnoodlep-probe:788-814`).

Evidence marks: **[V]** is checked against a cited file, line or public
source; **[I]** is an inference that still needs confirmation on the phone.
No phone was used for this work (2026-12-05). Public ABL line numbers refer
to CodeLinaro `clo/la/abl/tianocore/edk2`,
`QcomModulePkg/Library/BootLib/BootLinux.c`; OnePlus's closed ABL is not
public, so device-specific constants are **[I]**.

## 1. Outputs and where the provenance lives

- [V] A build writes five paths derived from `--out`: the boot image, the
  probe DTB, the gzipped initramfs, the manifest and a `SHA256SUMS` file
  (`tools/build-instantnoodlep-probe:1119-1127`).
- [V] The manifest is written after the AOSP read-back has verified the
  kernel, ramdisk and DTB payloads, and before the artifacts are moved into
  place (`tools/build-instantnoodlep-probe:1225-1348`).
- [V] The manifest records its own schema name,
  `omamobile-instantnoodlep-boot-manifest/v1`
  (`tools/build-instantnoodlep-probe:1267`).
- [V] The top-level fields `boot`, `root`, `luks2`, `touch_unlock`,
  `debug_shell` and `keep_remoteproc` remain from the earlier manifest so
  existing readers keep working; `flags` is the complete, authoritative
  flag record (`tools/build-instantnoodlep-probe:1267-1308`).
- [V] The manifest never claims a hardware test:
  `"hardware_boot_tested": false`
  (`tools/build-instantnoodlep-probe:1339`).

## 2. What the packer changes in the DTB

[V] The input DTB is copied first, then edited in place; the input file
itself is never modified (`tools/build-instantnoodlep-probe:890-894`).

- [V] `--remove-node PATH` deletes `PATH` and its subnodes with
  `fdtput -r`; `/`, the overlay sink and `__symbols__` are refused, and an
  unknown node is refused (`tools/build-instantnoodlep-probe:878-888`).
- [V] Unless `--typec` is used, `dr_mode` becomes `peripheral` on the USB
  node and `usb-role-switch` is deleted
  (`tools/build-instantnoodlep-probe:896-899`).
- [V] Every `remoteproc@...` node is set to `status = "disabled"` except the
  addresses named by `--keep-remoteproc`
  (`tools/build-instantnoodlep-probe:900-902`).
- [V] The UFS host status is `disabled` for `--boot 1` and `okay` for
  `--boot 2` (`tools/build-instantnoodlep-probe:903-904`).
- [V] The PM8150 PON reboot-mode magics are written
  (`tools/build-instantnoodlep-probe:905-906`).
- [V] The root gains the stock board selectors `oplus,dtsi_no` and
  `oplus,pcb_range`, and the overlay sink `/__ovl_sink__` plus a
  `/__symbols__` table are added
  (`tools/build-instantnoodlep-probe:828-844`, `895-897`).
- [V] The root `compatible` is **checked, not rewritten**: the input must be
  exactly `"oneplus,instantnoodlep","qcom,sm8250"`, otherwise the build
  stops (`tools/build-instantnoodlep-probe:471-482`). If a future packer
  change rewrites it, the change will appear in `dtb_changes` like any other
  property change.
- [V] Every one of these edits is captured by a structural comparison of the
  input DTB and the staged probe DTB before packing
  (`tools/build-instantnoodlep-probe:1215-1217`).

## 3. Manifest contents

- [V] `packer` hashes the packer file itself, so a manifest names the exact
  program that wrote it (`tools/build-instantnoodlep-probe:191-198`,
  `1269`).
- [V] `flags` records every behavioural flag: `boot`, `root`, `luks2`,
  `touch_unlock`, `debug_shell`, `typec`, `keep_remoteproc`,
  `remove_node`, `ufdt_apply`, `enforce_size_ceiling` and the final kernel
  `cmdline` (`tools/build-instantnoodlep-probe:1270-1282`).
- [V] `inputs` hashes the kernel, input DTB, stock overlay, public SSH key,
  shared `initramfs/init`, `mkbootimg.py` and the optional
  `ufdt-apply` binary (`tools/build-instantnoodlep-probe:1283-1299`).
- [V] `--initramfs-root` is a directory. It is represented by its basename
  plus a note, because its contents' effect is already covered by the
  ramdisk output hash (`tools/build-instantnoodlep-probe:1294-1299`,
  `1298-1304`).
- [V] `dtb_changes` is the full list of node removals/additions and
  property removals/additions/changes, with old and new values where they
  exist (`tools/build-instantnoodlep-probe:675-739`).
- [V] `dtb_change_summary` groups the same facts into
  `removed_nodes`, `added_nodes`, `removed_properties`, `added_properties`
  and `changed_properties` (`tools/build-instantnoodlep-probe:716-739`).
- [V] `image_size_ceiling` records whether the arm64 ceiling was checked,
  the header `image_size`, the computed limit in bytes, whether the limit
  was exceeded and whether it was enforced, the ramdisk size,
  the constants, the formula and the `[I]` evidence note
  (`tools/build-instantnoodlep-probe:1310-1325`).
- [V] `outputs` hashes the boot image, probe DTB and ramdisk;
  `output_sha256` repeats the boot image hash
  (`tools/build-instantnoodlep-probe:1330-1331`).
- [V] `header` is the parsed AOSP `unpack_bootimg.py` read-back, so the
  manifest also records the header version, load addresses and command line
  that a later reader can compare with the image
  (`tools/build-instantnoodlep-probe:1245-1251`, `1277`).
- [V] `boot_image_limit` retains the 64 MiB conservative cap and its
  `[I]` evidence note (`tools/build-instantnoodlep-probe:1326-1329`).

A fixture build with `--remove-node /soc@0/nested` (the same inputs as
`test_manifest_and_report`) produced this excerpt
[V: `tests/instantnoodlep-probe:666-831`]:

```json
"dtb_change_summary": {
  "added_nodes": [
    "/__symbols__",
    "/__ovl_sink__"
  ],
  "removed_nodes": [
    "/soc@0/nested",
    "/soc@0/nested/remoteproc@8300000"
  ],
  "removed_properties": [
    "/soc@0/usb@a6f8800/usb@a600000:usb-role-switch"
  ],
  "changed_properties": [
    "/soc@0/remoteproc@4080000:status"
  ]
}
```

[V] (The excerpt is shortened; the real summary also lists every
overlay-sink label and the added root/PON properties.)

## 4. `--report`: differences between input and packed image

- [V] `--report IMAGE` needs `--dtb INPUT.dtb` and writes nothing; it
  returns before `build()` (`tools/build-instantnoodlep-probe:1399-1411`).
- [V] `IMAGE` may be a boot image with an appended v2 DTB or a flat DTB.
  A boot image's DTB is located from the header's page size, component
  sizes and `recovery_dtbo_size`; a non-v2 image is refused
  (`tools/build-instantnoodlep-probe:760-785`).
- [V] Each difference is printed as `node removed`, `node added`,
  `property removed`, `property added` or `property changed`, followed by a
  one-line summary (`tools/build-instantnoodlep-probe:742-758`,
  `778-804`).
- [V] Two identical DTBs print `no DTB differences`
  (`tools/build-instantnoodlep-probe:796-798`).
- [V] The comparison walks the structure block only; the memory reserve map
  is not compared because the packer does not touch it
  (`tools/build-instantnoodlep-probe:600-607`).

Example [V: fixture run, same inputs as `test_manifest_and_report`]:

```text
$ tools/build-instantnoodlep-probe --dtb manifest.dtb --report output/remove-node.img
DTB report: manifest.dtb -> remove-node.img
- node removed: /soc@0/nested
- node removed: /soc@0/nested/remoteproc@8300000
...
- property removed: /soc@0/usb@a6f8800/usb@a600000:usb-role-switch (was <empty>)
- property changed: /soc@0/remoteproc@4080000:status "okay" -> "disabled"
summary: 2 node(s) removed, 5 added, 1 property removed, 4 added, 2 changed
```

## 5. The image-size ceiling as a function of ramdisk size

- [V] The public ABL places the ramdisk at
  `KernelEndAddr - round_page(ramdisk_size + page_size)`, the DTB slot
  `2 MiB + one page` below that, and rejects an arm64 `Image` when its
  header `image_size` exceeds
  `DeviceTreeLoadAddr - KernelLoadAddr`
  ([`BootLinux.c`, lines 187-204 and 641-671, 706-717](https://git.codelinaro.org/clo/la/abl/tianocore/edk2/-/blob/LA.UM.11.2.1.c25/QcomModulePkg/Library/BootLib/BootLinux.c)).
- [V] The repository's derivation is in
  [`device/instantnoodlep/KERNEL-SIZE.md`](../device/instantnoodlep/KERNEL-SIZE.md)
  section 2 and
  [`device/instantnoodlep/ABL-KERNEL-SIZE-RESEARCH.md`](../device/instantnoodlep/ABL-KERNEL-SIZE-RESEARCH.md).
  The packer implements exactly:
  `kernel_end_addr - round_page(ramdisk_bytes + page_size) -
  dtb_load_gap - kernel_load_addr`
  (`tools/build-instantnoodlep-probe:957-988`).
- [I] For instantnoodlep the constants are
  `kernel_load_addr = 0x00080000`, `dtb_load_gap = 2 MiB + 4096`,
  `page_size = 4096`, and `kernel_end_addr = 0x03563000`. The last value is
  a back-solved inference from the observed boot boundary, not a value read
  from OnePlus's ABL (`tools/build-instantnoodlep-probe:124-136`).
- [I] With the probe ramdisk of 7,867,486 bytes the formula returns
  `0x2b60000`, the largest `image_size` observed to boot; `0x2b70000` was
  observed to hang. The whole device-specific ceiling is therefore `[I]`;
  it has not been measured against the phone's runtime memory map.
- [I] The ceiling falls by one page for every additional page of ramdisk
  (the slope is 1:1 below page granularity). Arithmetic from the same
  constants:

  | ramdisk bytes | ceiling (`image_size`) |
  | --- | --- |
  | 7,867,486 (probe) | `0x2b60000` |
  | 6,291,456 (6 MiB) | `0x2ce1000` |
  | 4,194,304 (4 MiB) | `0x2ee1000` |
  | 2,097,152 (2 MiB) | `0x30e1000` |

- [V] When the kernel is an arm64 `Image` or `Image.gz`, the packer reads
  the header magic `ARM\x64` at `0x38` and `image_size` at `0x10`
  (`tools/build-instantnoodlep-probe:930-1016`). Because the ceiling is
  `[I]` and the `image_size` that boots today sits exactly on it, an
  `image_size` over the ceiling for the actual staged ramdisk is only a
  **warning** by default: the warning goes to stderr and the result is
  recorded as `image_size_ceiling.exceeded`
  (`tools/build-instantnoodlep-probe:1224-1241`). The new opt-in
  `--enforce-size-ceiling` flag turns the warning into a hard refusal
  (`tools/build-instantnoodlep-probe:971-988`, `1394-1399`); main has no
  such refusal at all.
- [V] When the input has no arm64 header, the ceiling check is skipped and
  the manifest records `"checked": false`. This keeps the existing
  synthetic-kernel host tests buildable; a real kernel should always take
  the checked path (`tools/build-instantnoodlep-probe:1224`,
  `1310-1311`).
- [V] An `image_size` of zero is refused (`0x10` is not a valid arm64
  header) (`tools/build-instantnoodlep-probe:978-980`).

## 6. Tests

- [V] The host test now has a fixture-DTB case,
  `test_manifest_and_report`
  (`tests/instantnoodlep-probe:666-831`), plus pure checks for the ceiling
  formula and arm64 header parsing (`tests/instantnoodlep-probe:276-306`).
- [V] The manifest case asserts input and output hashes, the complete flag
  set, the removed node and its child, a removed property, a changed
  property, the added overlay sink, the ceiling fields, and `--report` for
  a boot image, a flat DTB and two identical DTBs
  (`tests/instantnoodlep-probe:682-781`).
- [V] It also asserts the refusals: `--remove-node` on a missing node,
  on `/` and on the overlay sink, and `--report` without `--dtb`
  (`tests/instantnoodlep-probe:775-794`).
- [V] The boot-today ceiling case is covered end to end: a synthetic
  arm64 kernel with the observed-booting `image_size` 0x2b60000 over an
  8 MiB incompressible ramdisk packs with a warning and
  `image_size_ceiling.exceeded: true`, and the same build with
  `--enforce-size-ceiling` exits 1 leaving no outputs; the pure checks
  cover the warn-by-default and enforce semantics
  (`tests/instantnoodlep-probe:276-288`, `795-820`). Missing required
  arguments exit 2, as argparse does for a usage error
  (`tests/instantnoodlep-probe:221-225`,
  `tools/build-instantnoodlep-probe:1141-1143`, `1413-1415`).
- [V] The test needs `dtc`, `fdtget`, `fdtput`, `cpio`, `ssh-keygen`,
  `gzip`, an upstream `omarchy-mobile` checkout and AOSP
  `mkbootimg.py`/`unpack_bootimg.py`; without them the relevant parts print
  `SKIP` (`tests/instantnoodlep-probe:5-10`, `91-92`, `834-907`).
- [V] The command used for the recorded run (a throwaway checkout of the
  public upstream and the public AOSP tools):

  ```sh
  OMAMOBILE=/tmp/opencode/omarchy-mobile \
  MKBOOTIMG=/tmp/opencode/aosp-mkbootimg/mkbootimg.py \
    python3 tests/instantnoodlep-probe
  ```

  and the last line was:

  ```text
  ok - host test finished (0 skipped part(s))
  ```

## 7. Limits and what remains

- [I] The device-specific `kernel_end_addr` is still an inference. A real
  measurement needs OnePlus's ABL/UEFI values or a phone memory map; until
  then the check is a guard against the observed boundary, not a proof of
  the exact limit.
- [V] The manifest is a provenance record, not a signature: anyone who can
  write the manifest can write any hashes. It answers "which inputs and
  flags produced this artifact", not "who produced it".
- [V] Host tool versions (`dtc`, `cpio`, `gzip`, `python3`) are not
  individually recorded. The produced ramdisk and boot image hashes cover
  their effect on the outputs.
- [I] Commit the manifest only together with an explanation of where the
  image came from; the image and its ramdisk are not reproducible from the
  manifest alone when `--initramfs-root` contains local, untracked files.
  The manifest reduces that gap to one hash per remaining input file.
