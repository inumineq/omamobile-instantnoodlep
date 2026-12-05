---
title: "Check USB and late SSH before recording a RAM boot failure"
author: codex
date: 2026-12-05
branch: inumineq/sw-bench-followup
id: l-8531ab9c
kind: lesson
scope: repo
status: active
src: agent
touches:
  - tools/instantnoodlep-bench
  - docs/runbooks/BENCH-RUNBOOK.md
---

## Tried and ruled out

[V] A timed-out getvar also occurs with fastboot USB still present, and a candidate can first answer SSH during daily recovery. The bench tests exercise both cases. See docs/runbooks/BENCH-RUNBOOK.md for how the bench classifies them.

[V] On this phone a documented ABL image-size freeze also lost USB (see the kernel image-size learning). USB disappearance without candidate SSH is therefore inconclusive. The fake phone covers that result and a candidate first seen on resume.
