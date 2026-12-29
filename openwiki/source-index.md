---
type: guide
title: Source and test index
description: Tracked implementation, checks and operating documentation by area.
---

# Source and test index

[Wiki home](index.md)

Use the area and test links together. Categories follow path names. Fingerprints cover all matched Git blobs in each row, including files beyond the examples. They identify changes, not passing tests or deployed state.

## .github

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Delivery | 1 | [`.github/workflows/openwiki-index.yml`](../.github/workflows/openwiki-index.yml) | `18182ef5071d46b3` |
| Implementation | 1 | [`.github/openwiki_index.py`](../.github/openwiki_index.py) | `097017187b09e73c` |

## Root

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Project files | 3 | [`README.md`](../README.md) · [`AGENTS.md`](../AGENTS.md) · [`CLAUDE.md`](../CLAUDE.md) | `4b5c3b9e8013d0a6` |

## Maintenance

Run `python3 .github/openwiki_index.py` after committing source changes. Use `--check` to detect drift. Review the affected narrative pages against the implementation and tests when a fingerprint changes. This index covers tracked source, tests, docs and delivery files. It excludes datasets, generated assets and private evidence.
