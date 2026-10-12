# Issue Map: OpenElections Reloaded Migration

> Parent: **#2** (runbook + per-state tracker)

## Phase 1 — Foundation (parallelizable)

| Issue | Title | Type | Blocked by | Status |
|-------|-------|------|------------|--------|
| **#3** | core: make it import and run on Python 3.12 | — | — | ❌ |
| **#5** | Replace the dead OpenElections metadata API with a local source | — | — | ❌ |
| **#9** | Interactive results viewer with compressed data on GitHub Pages | — | — | ❌ |
| **#2** | Runbook: port a state's OpenElections data repo into openelections-reloaded | — | — | ❌ |

## Phase 2 — Runnable core / first port

| Issue | Title | Type | Blocked by | Status |
|-------|-------|------|------------|--------|
| **#4** | core: modernize dependencies and packaging | — | **#3** | ❌ |
| **#1** | Ohio: 2026 results moved to data.ohiosos.gov — datasource is stale and Cloudflare-gated | — | **#5** | ❌ |

## Phase 3 — Tests

| Issue | Title | Type | Blocked by | Status |
|-------|-------|------|------------|--------|
| **#6** | Get the core test suite running green on modern Python | — | **#3**, **#4** | ❌ |

## Phase 4 — Reproducible environment

| Issue | Title | Type | Blocked by | Status |
|-------|-------|------|------------|--------|
| **#7** | Root flake: per-component dev shells and nix flake check | — | **#3**, **#4**, **#6** | ❌ |

## Phase 5 — CI

| Issue | Title | Type | Blocked by | Status |
|-------|-------|------|------------|--------|
| **#8** | Add monorepo CI with path-filtered workflows | — | **#7** | ❌ |

## Execution order

#3 → #4 → #6 → #7 → #8. #5 unblocks #1 (and future state ports); #9 is parallel to the whole core chain; #2 is the process umbrella applied by #1.

## Changelog

**10/12/26**
*Issue affected: all*
Initial map. Monorepo restructure is complete (`core/`, `tests/`, `specs/`, `docs/` imported with history; pushed to `main`). Remaining work filed as #3–#9.
