<!-- SPDX-License-Identifier: MIT -->
# OnePlus 8 Pro device package

Version 0.0.6 stages the instantnoodlep descriptor, a names-only firmware
map, session environment settings, the Bluetooth address unit, and the
USB0 network policy and firstboot mask already owned by the installed 0.0.3
package. It also masks `systemd-vconsole-setup.service`: it hung two boots on
2026-11-18; the cause is unknown [I]. It does
not contain firmware, kernel images, or per-device identifiers. Firmware
must be supplied from the owner's verified OTA or an appropriate
linux-firmware package at install/build time.

The 48 px edge inset and 32 px width are provisional proposals; calibrate
at scale 3 before shipping. The Bluetooth unit generates a stable,
locally administered address in `/var/lib/omamobile/bt-public-addr`, or
accepts an owner's address written there by hand. That state must remain on
the phone and must not be copied into source control or another device.

Version 0.0.10 adds the userspace RTC offset service
(`omamobile-rtc-offset` plus its systemd units): the PM8150 RTC cannot take
a wall-clock offset on this boot path, so the helper stores
`wall_clock - rtc_time` in `/var/lib/omamobile/rtc-offset` on clean
shutdown, hourly and after every timesyncd sync, and re-applies it to the
system clock early at boot when the clock is below the package build date.
It never writes to the RTC hardware. See
`device/instantnoodlep/RTC-OFFSET-PLAN.md`.

The device has booted successfully on slot B and B5's boot-success mark is
set, but flashing any new `boot_b` image clears that mark. This package does
not mark slots; the owner must follow the gated B5 runbook after a boot
image update. `BOOT_IMAGES` and `UFS_RW` permit only `boot_b`, `dtbo_b`, and
`userdata`; never add `super`, any `_a` partition, or `vbmeta`.

The USB0 policy follows upstream's dodge network file, matching the local
phone address in the bring-up notes. The exact old 0.0.3 payload was not
tracked, so that equivalence is inferred; inspect the existing package
manifest before upgrading on the phone.

Build with `makepkg -Csf` on a native aarch64 Arch Linux ARM host. The
descriptor and firmware map are data files; no device or firmware is needed
to build the package. On x86, run `test/all` for Bash syntax checks,
ShellCheck, `makepkg --printsrcinfo`, package staging checks, and the fake
Bluetooth management tests; this does not build the ARM package.

Package release 0.0.4-2 adds an [I] Chromium/mobile-app profile. Its user
service runs after Omarchy's `omamobile-setup-user.service`, then updates
`~/.config/chromium-flags.conf` without adding duplicate scale, UA or IME
switches. It wraps the listed PWA and Electron launchers only when their
desktop files exist; per-app scale defaults to `inherit`, Ozone to `auto`,
and overlay scrollbars, touch events and pinch stay at Chromium's defaults.
Every device-specific value remains provisional until the morning survey.

Revert with
`omamobile-instantnoodlep-mobile-profile reset`; it restores Chromium flags
and launchers only when they have not changed since setup, then disables the
profile for that user. `... disable` stops future application while preserving
the current files; `... enable` re-applies the profile.

Release 0.0.5-1 also adds a per-user Foot and desktop scaling profile and
Hyprland dialog rules. Foot changes only known upstream defaults; app desktop
files are copied to `~/.local/share/applications` only if no user entry
already exists. All candidate values and app IDs are [I] pending the morning
survey. The setup never writes toolkit scales to global `environment.d`.

## Power profile

The package selects `s2idle` in the systemd sleep drop-in and sets
`OMAMOBILE_SLEEP_AFTER_OFF=30` in `environment.d`; upstream `omamobile-sleepd`
reads the latter from the user's systemd environment. This is a 30-second
delay after secure lock and display-off, not the compositor's display blank
timeout. The upstream shell enables automatic sleep by default only when
`/usr/share/omamobile/auto-sleep-default` exists; this package deliberately
does not install that marker because no wake source has passed the handset
gates. [V: upstream `omamobile-setup-user` at
[`c462357`](https://github.com/derekross/omarchy-mobile/blob/c4623572be1c141d602cf99a83ae0bf9e3eea09c/packages/omamobile-shell/bin/omamobile-setup-user#L331),
`omamobile-sleepd.service` and device sleep drop-ins.]

Power key, RTC alarm, USB attach, Wi-Fi WoWLAN, and modem events each remain
unqualified. Their individual enable switches are the respective discovered
driver/device `power/wakeup` controls; enable only the one under test after
its owner-gated PM-PLAN step passes, and do not assume an IRQ or sysfs device
name before discovery. The global automatic-sleep switch is the upstream
`auto-sleep-default` marker, which stays absent until the required wake
matrix passes. [I: sysfs paths and end-to-end wake behavior remain unmeasured.]

## Version 0.0.11

- The Bluetooth public-address unit now starts for the controller only (`ENV{DEVTYPE}=="host"`), not for every per-connection hciN:M device.
