<!-- SPDX-License-Identifier: MIT -->
# Slot-B entry material for upstream's new process (for #808)

**Status:** prepared for the maintainer's answer on
[derekross/omarchy-mobile#808](https://github.com/derekross/omarchy-mobile/issues/808).
Nothing here is posted upstream; posting is the owner's (AGENTS.md rule 1,
`docs/drafts/808-stage0-comment.md` header).

Upstream source: read-only checkout of
<https://github.com/derekross/omamobile> at `origin/main` (`4570f1cf`,
`/home/inumineq/src/omarchy-mobile`). Below, `UP/` is that tree. The slot-B
process is `tools/mark-slot-b` + the `SLOT_B_MARK` and `UFS_RW_LUNS`
descriptor keys, landed in upstream commits `f3c4da95`, `86350f84`,
`4a06d7d5` [V: `git log`/`git show --stat` in the checkout], documented at
`UP/docs/RELEASES.md:85-86` and `UP/CONTRIBUTING.md` §3.1 (the Qualcomm
bullet, `UP/CONTRIBUTING.md:60`) and `UP/AGENTS.md:14`. No device has a §3.1
entry yet [V: `UP/CONTRIBUTING.md:60` "No device has an entry yet"]; the
recorded models are dodge's GPT bit-54 record (`UP/device/dodge/BRINGUP-M1.md`
§7) and enchilada's numbers (`UP/device/enchilada/NOTES.md` 2026-11-11
section). Evidence marks per AGENTS.md rule 2: [V] checked, with the source;
[I] inference.

## 1. Proposed CONTRIBUTING.md §3.1 entry for instantnoodlep

The form §3.1 requires [V: `UP/CONTRIBUTING.md:60`]: the entry is written
into §3.1 before the write is used, and names the device, the LUN, the
sectors, the attribute bit and the CRCs it rewrites; the device's plan
records the slot flags before and after, the rollback for a corrupted GPT
and the way back (stock restored on slot A first, or the owner's written
acceptance of buttons-only recovery); it runs by hand, once per install of
slot B's boot image, never from a service or at boot. The machine-readable
form of the same entry is the `SLOT_B_MARK` line [V: `UP/docs/RELEASES.md:86`].
Proposed text, in upstream's voice — except the sector list, which is this
phone's, not the §3.1 template's (see §3):

> - **OnePlus 8 Pro (`instantnoodlep`, SM8250): the slot-B mark.** On this
>   phone the slot flags are GPT attributes of `boot_a`/`boot_b` on LUN
>   `sde` (UFS LUN 4), a disk of 4096-byte sectors whose last LBA is 655359,
>   with 96 partition entries of 128 bytes. `boot_b` is entry 34 (`sde35`);
>   its attribute field sits at byte 304 of LBA 3 (backup copy: LBA
>   655356), so attribute bit 54 (successful) is byte 310, mask 0x40.
>   Marking slot B successful is allowed only with
>   `tools/mark-slot-b --device instantnoodlep`, by hand, once per install
>   of `boot_b`, from a boot of slot B, after its dry run: it sets attribute
>   bit 54 of `boot_b` and nothing else, and rewrites the entry-array CRC
>   (header offset 88) and the header CRC (offset 16) of both headers,
>   changing exactly four sectors of `sde`: LBA 1 (primary header), LBA 3
>   (the primary entry sector holding `boot_b`), LBA 655356 (the backup
>   entry sector holding `boot_b`) and LBA 655359 (backup header).
>   Descriptor: `SLOT_B_MARK="sde boot_b 1 3 655356 655359"` with
>   `UFS_RW_LUNS=sde`. Slot A holds stock IN2023_13.1.0.591(EX01). The plan
>   (`device/instantnoodlep/BRINGUP-M1b-PLAN.md` §5, step B5) records the
>   slot flags before and after, the rollback for a corrupted GPT and the
>   way back (stock on slot A, `fastboot --set-active=a`); the mark never
>   runs from a service or at boot.

Every number in that entry, with its evidence:

| Number | Value | Mark | Source |
| --- | --- | --- | --- |
| LUN holding `boot_b`/`dtbo_b` | `sde`, UFS LUN 4 | [V] | `device/instantnoodlep/BRINGUP-M1b-PLAN.md:43`; `device/instantnoodlep/NOTES.md:589`; `device.conf:90` (`UFS_RW_LUNS=sde`) |
| Logical sector size | 4096 bytes | [V] | `BRINGUP-M1b-PLAN.md:43`; `tools/instantnoodlep-slot-b-mark:24` (`SECTOR = 4096`) |
| Last LBA of `sde` | 655359 | [V] | `BRINGUP-M1b-PLAN.md:43-44`; `tools/instantnoodlep-slot-b-mark:25` (`LAST_LBA = 655359`) |
| Entry count / entry size | 96 entries of 128 bytes | [V] | `BRINGUP-M1b-PLAN.md:44-45` (primary array LBA 2-4, backup LBA 655355-655357) |
| `boot_b` entry index | 34 (`sde35`) | [V] | `BRINGUP-M1b-PLAN.md:49`; `tools/instantnoodlep-slot-b-mark:28` (`BOOT_B_INDEX = 34`) |
| Attribute field in the entry sector | byte 304 (= 34·128 mod 4096 + 48) | [V] | `BRINGUP-M1b-PLAN.md:51`; derived from `tools/instantnoodlep-slot-b-mark:31,53-56` (`ATTR_OFFSET = 48`, `entry_location`) |
| Bit 54 position | byte 310, mask 0x40 | [V] | `BRINGUP-M1b-PLAN.md:51-52`; `tools/instantnoodlep-slot-b-mark:29` (`SUCCESS_BIT = 54`) |
| P_HDR / P_ENT / B_ENT / B_HDR | 1 / 3 / 655356 / 655359 | [V] | `BRINGUP-M1b-PLAN.md:51-53,123-125`; `tools/instantnoodlep-slot-b-mark:53-56,91-94` (recomputed from the tool's constants: 2 + ⌊34·128/4096⌋ = 3, 655355 + 1 = 655356); matches the draft `SLOT_B_MARK="sde boot_b 1 3 655356 655359"` named in `BRINGUP-M1b-PLAN.md:52-53` |
| CRCs rewritten | entry-array CRC (header offset 88) and header CRC (offset 16), in both headers | [V] | `BRINGUP-M1b-PLAN.md:123-124`; `tools/instantnoodlep-slot-b-mark:78-84` (`mark_copy` recomputes both) |
| `boot_b` attributes seen | stock 0x007a000000000000; after `flash boot_b` not successful, retry 7; after B5 bit 54 set (0x002f…→0x006f… at B4-B5, 0x000f…→0x004f… at F5) | [V] | `BRINGUP-M1b-PLAN.md:49-50`; `NOTES.md:139-141,377-380`; `device/instantnoodlep/NOTES.md:411` |
| Stock on slot A | IN2023_13.1.0.591(EX01) | [V] | `docs/drafts/808-stage0-comment.md` "Known facts so far" |
| Way back | stock on slot A; `fastboot --set-active=a` (costs `userdata`: stock reformats it); never anything in stock recovery | [V] | `BRINGUP-M1b-PLAN.md` §4; `NOTES.md` 2026-11-16 night; `.trail/learnings/2026-11-25-run-b5-after-every-boot-b-claude.md:25-27` |
| Buttons to fastboot | cold-start combo still unsettled (plan B0.3); Volume Up + Volume Down with the cable in lands in EDL, fastboot was reached with Volume Up + Volume Down from recovery's reboot, and 2026-11-25 with Power + Volume Up + Volume Down | [V] for the observations, [I] for a settled cold-start combo | `BRINGUP-M1b-PLAN.md:131-132`; `NOTES.md:463`; learning `:25-27` |
| If both GPT copies on `sde` are corrupt | expected EDL-only (abl shares the boot LUN on typical Qualcomm layouts), so the entry leans on stock-on-slot-A first; whether `abl_a`/`abl_b` are on `sde` was not recorded | [I] | `docs/research/gpt-exception-prep.md` §6.2; `UP/device/enchilada/NOTES.md` 2026-11-11 (same case on enchilada) |

## 2. Descriptor lines in upstream's syntax

For `device/instantnoodlep/device.conf`, once the §3.1 entry lands upstream
[UP/docs/RELEASES.md:85-86, key table §3.1]:

```sh
UFS_RW_LUNS=sde
SLOT_B_MARK="sde boot_b 1 3 655356 655359"
```

The syntax is upstream's; the four LBA values are this phone's, not the
§3.1 template's `1, 2, last-1, last` — see §3.

- `UFS_RW_LUNS` — optional, disk names `sdb` to `sdz` only, validated at
  `UP/bin/omamobile:155-156` and packed as `/etc/omamobile-ufs-rw-luns`
  (`UP/bin/omamobile:646-647`); the init guards each named LUN like `sda`
  (`UP/initramfs/init:49-56,153`), and `push` finds slot-B images on these
  LUNs too (commit `f3c4da95`) [V]. Already set in our descriptor:
  `device.conf:90` [V]. The allowlist itself stays
  `UFS_RW="boot_b dtbo_b userdata"` (`device.conf:88`) [V].
- `SLOT_B_MARK` — `LUN PART P_HDR P_ENT B_ENT B_HDR` [V:
  `UP/docs/RELEASES.md:86`]: the LUN,
  slot B's boot partition and the four LBAs (primary header, primary entry
  sector holding it, backup entry sector, backup header). Only
  `tools/mark-slot-b` reads it; the tool validates six fields, `sd[b-z]`, a
  `*_b` partition name, digits, and that the LUN is in `UFS_RW_LUNS` [V:
  `UP/tools/mark-slot-b` `main()`]. Upstream sets the key only once the
  device has its §3.1 entry ("none does yet", `UP/docs/RELEASES.md:86`); our
  `device.conf:92` carries `#SLOT_B_MARK=TODO` with the known values in its
  comment [V: `device.conf:91-92`].

## 3. Mismatch with the §3.1 template: the LBAs this phone actually needs

Upstream's definition of the entry fixes the sector list: the §3.1
Qualcomm bullet has the entry name "the device, the LUN, the sectors (LBAs
1, 2, last-1 and last), the attribute bit and the CRCs it rewrites", and
`AGENTS.md` repeats "the LUN, the four sectors (LBAs 1, 2, last-1 and
last), the attribute bit and the CRCs it rewrites" [V: both quotes read
in `UP/CONTRIBUTING.md` §3.1 and `UP/AGENTS.md` §1 at `4570f1cf`; cited
above as `UP/CONTRIBUTING.md:60`, `UP/AGENTS.md:14`]. The template's
P_ENT and B_ENT are 2 and last-1: it presumes the slot-B boot partition's
entry sits in the first sector of each entry array.

That presumption does not hold on this phone:

- `sde` has 4096-byte sectors and 96 entries of 128 bytes, so one entry
  sector holds 32 entries; the primary array is LBA 2-4, the backup array
  LBA 655355-655357, and the backup header is at last LBA 655359 [V:
  `BRINGUP-M1b-PLAN.md:43-44`; `tools/instantnoodlep-slot-b-mark:24-25`].
- `boot_b` is entry 34 (`sde35`) [V: `BRINGUP-M1b-PLAN.md:49`;
  `tools/instantnoodlep-slot-b-mark:28`]. Entry 34 starts at byte
  34·128 = 4352 of the entry array and ⌊4352/4096⌋ = 1, so it lives in the
  second entry sector of each array, not the first [V: derived from
  `tools/instantnoodlep-slot-b-mark:31,53-56` (`entry_location`), same
  constants as above].
- The four sectors the entry must name here are therefore P_HDR 1,
  P_ENT 2+1 = 3, B_ENT 655355+1 = 655356 and B_HDR last = 655359 [V:
  `BRINGUP-M1b-PLAN.md:51-53,123-125`;
  `tools/instantnoodlep-slot-b-mark:53-56,91-94`] — not the template's
  1, 2, last-1, last.

| Sector | §3.1 / AGENTS.md template | This phone (`sde`) | Why they differ |
| --- | --- | --- | --- |
| P_HDR | 1 | 1 | same |
| P_ENT | 2 | 3 | entry 34 sits in the second primary entry sector (4096-byte sectors, 32 entries per sector) |
| B_ENT | last-1 = 655358 | 655356 (= last-3) | same offset within the backup array (655355-655357) |
| B_HDR | last = 655359 | 655359 | same |

So the entry in §1 and the `SLOT_B_MARK` line in §2 are not in upstream's
exact form: the descriptor syntax `LUN PART P_HDR P_ENT B_ENT B_HDR` [V:
`UP/docs/RELEASES.md:86`] already lets a device name its actual LBAs, and
`tools/mark-slot-b` refuses a disk whose `boot_b` entry sectors differ from
the descriptor's P_ENT/B_ENT [V: `UP/tools/mark-slot-b` `main()`, `plan()`],
but the §3.1/`AGENTS.md` prose pins the list at 1, 2, last-1, last.

**Question proposed for upstream (#808):** should the §3.1 entry format
name the four LBAs the device actually needs — as the `SLOT_B_MARK`
descriptor already does — instead of the fixed "LBAs 1, 2, last-1 and
last", so that a device whose boot-partition entry falls outside the
first entry sector (here entry 34, at 4096-byte sectors) can carry an
entry without contradicting the template?

## 4. Our tool vs upstream `tools/mark-slot-b`

Purpose of both: set attribute bit 54 (successful) on `boot_b` in both GPT
copies of the boot LUN, recompute the entry-array CRC and both header CRCs,
and change nothing else.

| Aspect | `tools/instantnoodlep-slot-b-mark` (ours) | `UP/tools/mark-slot-b` (upstream, `f3c4da95`+`86350f84`) |
| --- | --- | --- |
| Where it runs | Laptop, offline; never touches the phone (docstring `:4-16`) | Laptop, but phone-side over `tools/phone-ssh`; makes a private block node `/dev/.omamobile-mark-slot-b/<lun>` (devtmpfs; `/run` is nodev, commit `86350f84`) and removes it on exit |
| Input | Two 8-sector reads of `sde` (LBA 0-7 and 655352-655359) pulled from the phone, `--primary/--backup/--out` | Reads the four LBAs plus both entry arrays itself, `iflag=direct` |
| Layout assumptions | Hardcoded: `sde`, 4096-byte sectors, last LBA 655359, `boot_b` = entry 34 (`tools/instantnoodlep-slot-b-mark:24-28`) | Live: sector size and disk size read from `/sys/block` (512 or 4096 accepted), last LBA must equal B_HDR; `boot_b` found by name exactly once; its entry-sector LBAs must equal the descriptor's P_ENT/B_ENT, else refused |
| Phone-state checks | None possible offline; the runbook supplies them (getvar before/after, B5 step 3) | Before any node is made: first `/proc/device-tree/compatible` == descriptor `COMPATIBLE`; `androidboot.slot_suffix=_b` in `/proc/cmdline`; LUN in `UFS_RW_LUNS`; `/sys/block/<lun>/ro` == 0; slot B active and not unbootable |
| GPT checks | Header signature/size 92 and CRC, `my LBA` matches, entry size 128, array CRC, array inside the read window, entry 34 named `boot_b`, not unbootable, not already successful, both copies agree on attributes, exactly the expected four sectors differ, rebuilt CRCs re-verify (`mark_copy`/`build`, `:58-98`) | Both headers describe each other (alternate LBA), same count/array CRC, entry arrays equal, array CRC, partition found once, changed bytes whitelisted to the CRC and attribute fields only (`plan()`, `UP/tools/mark-slot-b:160-190`) |
| What it writes | Nothing. Output: four `sde-lba<N>.bin` files + `manifest.json` (LBAs, sha256, attributes before/after) | The four sectors itself; dry run by default, `--write` needed |
| Write mechanics | Runbook B5: one-off `blockdev --setrw /dev/sde` from Arch, four `dd … conv=notrunc,fsync oflag=direct`, `--setro`, read-back sha256 (`BRINGUP-M1b-PLAN.md` §7 B5 step 2) | Primary pair first (entries, then header), backup pair second, a pair with one sector old and one new written first, so a valid copy is never the only one touched; each sector staged to a file on the phone and sha256-checked before `dd`, then read back O_DIRECT (`apply()`, `UP/tools/mark-slot-b:265-283`) |
| Save / rollback | Original four sectors kept privately (with SHA256SUMS) beside the new ones; rollback = runbook writes the `orig/` sectors back before any reboot (`BRINGUP-M1b-PLAN.md` §2, §7 B5) | Saves old+new sectors on the laptop in `~/android/reference/<device>/mark-slot-b-<lun>/` with SHA256SUMS, off-repo (they hold the disk GUID), keeping an earlier set under a dated name; an interrupted `--write` is recognised on the next run and finished or undone under a typed `mark boot_b` / `restore boot_b` (`save()`/`load()`/`main()`, `UP/tools/mark-slot-b:220-263,300-330`) |
| Confirmation | Owner go per AGENTS.md rule 1, after the fresh reads; the flash approval never covers it (learning `:29-33`) | Typed `mark boot_b` on stdin; wrong input writes nothing |
| Already marked / unbootable | Refuses both (`tools/instantnoodlep-slot-b-mark:74-77`) | Prints "already marked successful; nothing to write"; refuses if not active or unbootable (`UP/tools/mark-slot-b:334-340`) |

Differences flagged:

- **Phone-state checks exist only upstream.** Ours cannot check
  compatible, slot suffix, `ro`, active/unbootable or the live last LBA; the
  B5 runbook covers them by hand (getvar, fresh reads). Switching to
  upstream's tool moves all of these into checked code. [V: both tools' sources
  above]
- **Layout is pinned in ours, live in upstream's.** Ours refuses if entry 34
  is not `boot_b` or the changed set is not exactly {1, 3, 655356, 655359};
  upstream refuses if `boot_b`'s entry sectors differ from the descriptor's
  LBAs and if the disk's last LBA differs from B_HDR. Both refuse rather than
  write blind, but only upstream's check is authoritative against the
  descriptor. [V]
- **Whole-disk node.** Ours needs the runbook's one-off
  `blockdev --setrw /dev/sde` (the guard removes the whole-disk node in
  upstream's init); upstream's tool mknods its own private node under `/dev`
  and never needs the disk node to exist. [V: `UP/tools/mark-slot-b` NODE
  preamble; `86350f84` commit body]
- **Sector size.** Ours is 4096-only (fine for this phone); upstream accepts
  512 and 4096. [V]
- **Read window.** Ours needs the whole entry array inside LBA 0-7 / last-8
  (holds up to 256 entries at 4096 bytes); upstream reads exactly the
  headers and arrays. [V]
- **Cadence is the same in both:** by hand, once per install of slot B's
  boot image, never from a service or at boot [V: `UP/CONTRIBUTING.md:60`,
  `UP/AGENTS.md:14`, `UP/tools/mark-slot-b` docstring; `BRINGUP-M1b-PLAN.md`
  §5].

What changes when we switch: our B5 runbook steps "fresh reads + local build
+ manual dd" collapse into `tools/mark-slot-b --device instantnoodlep`
(dry run, posted for review) then `--write` with the typed confirmation; the
post-write `fastboot getvar` check (`slot-successful:b yes`) stays. Our
offline tool then retires [I: sync note §6 "adopt upstream's once the §3.1
entry exists"]. Until the entry lands, the tool refuses this phone (no
`SLOT_B_MARK` in the descriptor) [V: `UP/device/enchilada/NOTES.md:106-108`
records the same refusal for enchilada], so ours remains the working path
locally under the owner's per-step go.

## 5. The mark must run after every `boot_b` write (recorded experience)

- [V] Every `fastboot flash boot_b` (and `erase boot_b`, and
  `--set-active=b`) clears `slot-successful:b` and resets the retry count to
  the maximum — Qualcomm reference ABL `FastbootCmds.c:1024-1049,1115-1119,
  2082-2085,2170-2190` [V: `BRINGUP-M1b-PLAN.md` §3], and observed on this
  phone: after F2 the vars read `successful:b no`, `retry-count:b 7` [V:
  `NOTES.md:131-133,411`].
- [V] Until the mark runs again, each Linux boot from `boot_b` costs one of
  the 7 tries; `fastboot boot` RAM boots and fastboot visits cost none [V:
  `.trail/learnings/2026-11-25-run-b5-after-every-boot-b-claude.md:16-19`;
  `Q/LinuxLoader.c:107-122`, `Q/PartitionTableUpdate.c:1663-1666` via
  `BRINGUP-M1b-PLAN.md` §3]. When the tries run out, ABL sets
  `slot-unbootable:b yes`, switches to slot A, and stock boots over the
  Omarchy `userdata` [V: `BRINGUP-M1b-PLAN.md` §3, `Q/PartitionTableUpdate.c:1625-1690`].
- [V] 2026-11-25: B5 was skipped after the gmu (11-20) and typec (11-24)
  flashes; a day of hard resets used the 7 tries, ABL set
  `slot-unbootable:b yes` and switched to slot A, and the phone stopped on
  stock recovery's language screen. Nothing on `boot_b` or `userdata`
  changed. Recovery (owner go each): fastboot by buttons, `--set-active=b`
  (retry back to 7, unbootable no), boot, then B5 from fresh reads; nothing
  was picked in stock recovery [V: learning `:22-27`].
- [V] After B5, ABL no longer counts down: `slot-successful:b yes`,
  `slot-unbootable:b no`, and a further Linux boot left
  `slot-retry-count:b` unchanged [V: `NOTES.md:384-386`]. B5 was redone
  after every `boot_b` flash on 2026-11-17 (F2→F5, the midday K3 flash, the
  two dtbo-recovery recoveries) [V: `NOTES.md:139-145,241-242,267-270`].
- [V] House decision recorded: a `boot_b` flash block is not done until B5
  has run and `fastboot getvar` reads `slot-successful:b: yes`; B5 needs its
  own explicit owner go after the fresh sector reads, planned into the same
  session as the flash — the flash approval never covers it [V: learning
  `:29-33`]. This matches upstream's cadence: "by hand, once per install of
  slot B's boot image, never from a service or at boot" [V:
  `UP/CONTRIBUTING.md:60`, `UP/docs/RELEASES.md:86`,
  `UP/tools/mark-slot-b` docstring].
