<!-- SPDX-License-Identifier: MIT -->
# Read the daily kernel suspend baseline

class: read
source: [V] device/instantnoodlep/PM-PLAN.md:184

## Step suspend-baseline

### Commands

```sh
adb shell 'uname -r'
adb shell 'cat /sys/power/mem_sleep'
adb shell 'cat /sys/power/state'
adb shell 'cat /sys/power/wakeup_count'
```

### Expect

> [I] The installed daily release answers, s2idle is selected, mem is available, and wakeup_count is readable. This is the suspend-state subset of G0.

### Stop

> [I] Stop on an unexpected kernel release, missing transport or a missing suspend interface.

### Rollback

> [I] Leave the current boot running. This probe changes no configuration.
