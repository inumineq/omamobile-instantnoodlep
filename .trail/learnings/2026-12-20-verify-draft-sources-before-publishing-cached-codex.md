---
title: "Verify draft sources before publishing cached copies"
author: codex
date: 2026-12-20
branch: inumineq/sw-draft-cache
id: l-3760eecb
kind: decision
scope: repo
status: active
src: agent
touches:
  - packages/drafts/check-drafts
  - scripts/check-all
---

<!-- SPDX-License-Identifier: MIT -->

## Decided

[V] The draft checker stages sources privately, verifies pinned SHA-256 hashes, and publishes verified copies by same-filesystem rename. CI explicitly uses a fresh cache. See packages/drafts/check-drafts and tests/draft-sources.
