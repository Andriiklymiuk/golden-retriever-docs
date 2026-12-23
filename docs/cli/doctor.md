---
sidebar_position: 11
title: doctor
---

# `golden doctor`

Health-check the workspace and its collections, and optionally fix what it can.

```bash
golden doctor [--fix] [--json]
```

```bash
golden doctor          # report problems
golden doctor --fix    # also seed collections/ if it's missing
```

| Flag | Description |
| --- | --- |
| `--fix` | Auto-fix what it can, e.g. seed `collections/` when absent. |
| `--json` | One JSON document: `ok`, `problems`, `warnings`, and for each collection `file`, `valid`, `error` and the `unresolved` variables. Exit 1 when there is a problem. |

Run it first when a `run` behaves unexpectedly: it surfaces missing folders, unreadable collections, and other workspace issues before you debug the requests themselves.
