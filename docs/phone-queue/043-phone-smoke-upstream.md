<!-- SPDX-License-Identifier: MIT -->
# 043-phone-smoke-upstream

- id: 043-phone-smoke-upstream
- title: T4 — `tools/phone-smoke` from an upstream clone, read through before running
- source: audit 05:T4; upstream omarchy-mobile tools/phone-smoke
- image: none (installed daily on `boot_b`)
- image-sha256: ce752094… [V: docs/agents/state.md]
- owner-present: no
- est-minutes: 10
- flash-gate: no
- unblocks: item 9 in the PR checklist

## Commands

```sh
# laptop: clone upstream at the pinned commit, READ tools/phone-smoke first (AGENTS.md rule: read before run)
git clone <upstream> /tmp/omamobile-up && cd /tmp/omamobile-up && git checkout 6c11752ae4c3bc59f0c7a7fd3cacc12e65d3c0c4
cat tools/phone-smoke
scp tools/phone-smoke root@172.16.42.1:/root/
ssh root@172.16.42.1 'chmod +x /root/phone-smoke && /root/phone-smoke' > phone-smoke.log 2>&1 || true
```

## Expect

The smoke script's checks run read-only and produce its report; anything it flags is recorded, not fixed on the spot.

## Stop condition

The script wants to write anything (do not let it — read it first, run only its read-only parts); phone unreachable.

## Rollback

Read-only; remove /root/phone-smoke. No flash.
