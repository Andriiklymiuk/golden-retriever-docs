---
sidebar_position: 6
title: Using it in CI
---

# Using it in CI

`golden run` is built to gate a build: it runs your collections, runs the `pm.*` test scripts, and exits with a code your pipeline can branch on. Reporters write machine-readable artifacts.

## The exit-code contract

| Exit | Meaning |
| --- | --- |
| `0` | All requests and assertions passed. |
| `1` | An assertion failed. |
| `2` | Network/exec error, or a bad path/collection/request name. |
| `>2` | Crash. |

A typo'd collection or request name is `2`: it **fails the build** instead of silently passing.

:::warning
A `--filter` that matches nothing runs 0 requests and still exits `0`. golden warns on stderr. If "something must run", assert on `.totals.requests` from the JSON reporter.
:::

## Reporters

`--reporter` is repeatable; `--output FILE` is written even when the run fails.

```bash
golden run collections/ --reporter junit --output results.xml     # JUnit XML for CI test tabs
golden run collections/ --reporter json  --output run.json        # machine-readable
golden run collections/ --reporter tap                            # TAP to stdout
golden run collections/ --reporter pretty                         # default, human-readable
golden run collections/ --reporter markdown --output summary.md   # totals and each failure with its response
golden run collections/ --reporter html --output report.html      # one self-contained file to keep as an artifact
golden run collections/ --reporter annotations                    # one ::error file=…,line=…:: line per failed test
```

`pretty` and `annotations` are for the screen and the job log. When `--output` is set together with another format, they stay on stdout and the file gets the other one:

```yaml
      - name: Run collections
        run: golden run collections/ --reporter annotations --reporter markdown --output "$GITHUB_STEP_SUMMARY"
```

The job page then shows the report, and each failed test is marked on its line of the collection file in the pull request.

## GitHub Actions

```yaml
name: API tests
on: [push, pull_request]

jobs:
  api-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install golden
        run: |
          curl --proto '=https' --tlsv1.2 -LsSf \
            https://github.com/Andriiklymiuk/golden-cli/releases/latest/download/golden-cli-installer.sh | sh
      - name: Run collections
        run: golden run collections/ --env .env.ci --reporter junit --output results.xml --timeout 15000
```

Static musl Linux binaries mean there's nothing to install at runtime beyond the binary itself. The same line works on macOS runners; on Windows use the `.ps1` installer.

## Handy run flags

| Flag | Purpose |
| --- | --- |
| `--env NAME\|PATH` | Select an environment (`.env`). |
| `--filter GLOB` | Only matching requests/folders (e.g. `'Auth/*'`). |
| `--iterations N` | Repeat the run N times. |
| `--data FILE` | Data-driven: one iteration per JSON/CSV row. |
| `--bail` | Stop on the first failure. |
| `--timeout MS` | Per-request timeout. |
| `--insecure` | Skip TLS verification. |
| `--parallel N` | Run N collection files at the same time; the report stays in file order. |
| `--changed=REF` | On a pull request, run only the requests it changed. Fetch the ref first. |
| `--snapshot` | Compare every response with its saved snapshot. In CI a snapshot is never written; a missing one fails. |
| `--collections PATH` | Add a discovery path (repeatable). |

See [CLI → run](./cli/run.md) for the full list.

## A faster pull request job

```yaml
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Run what this pull request changed
        run: golden run collections/ --changed=origin/${{ github.base_ref }} --parallel 4 --reporter junit --output results.xml
```

## A latency gate

[`golden load`](./cli/load.md) against a service the job started itself:

```bash
golden load collections/ --users 10 --duration 1m --max-p95 300 --max-error-rate 1
```
