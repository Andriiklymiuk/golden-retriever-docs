---
sidebar_position: 2
title: run
---

# `golden run`

Run collections: fire the requests, execute the `pm.*` test scripts, and exit with a CI/agent-friendly code.

```bash
golden run [PATHS...] [OPTIONS]
```

`PATHS` are collection files or directories. With no path, discovery falls back to `collections/` (and `.golden/`, `.retriever/`).

```bash
golden run collections/                                 # run everything
golden run collections/auth.json collections/users.json # specific files
golden run                                              # discover collections/
```

## Options

| Flag | Description |
| --- | --- |
| `--env NAME\|PATH` | Select an environment (`.env` file). |
| `--iterations N` | Number of iterations. |
| `--bail` | Stop on the first failure. |
| `--reporter [pretty\|junit\|json\|tap\|json-stream\|markdown\|html\|annotations]` | Output format (repeatable). With `--output`, `pretty` and `annotations` stay on stdout and the file gets the other format. |
| `--output FILE` | Write reporter output to a file (written even on failure). |
| `--filter GLOB` | Only matching requests/folders. A glob with a `/` matches the folder path too: `'Auth/*'`. |
| `--method METHOD` | Only requests with this HTTP method (repeatable). |
| `--data FILE` | Data-driven runs, one iteration per JSON/CSV row. |
| `--timeout MS` | Per-request timeout. |
| `--connect-timeout MS` | Give up on a host that does not accept the connection. Default 10000. |
| `--retry N` | Send a request again, up to N times, when the server gave no answer. An answered request is never repeated. |
| `--insecure` | Skip TLS verification. |
| `--no-cookies` | Do not carry cookies from one request to the next. |
| `--parallel N` | Run N collection files at the same time. The report stays in file order. |
| `--failed` | Run only the requests that failed the last time these collections ran. |
| `--changed[=REF]` | Run only the requests whose definition changed since a git ref (default `HEAD`). |
| `--snapshot` | Compare each response with its saved snapshot. See [Snapshots](./snapshots.md). |
| `--update-snapshots` | Accept the responses of this run as the new snapshots. |
| `--snapshot-ignore FIELD` | A response field snapshots ignore (comma list, repeatable). |
| `--watch` | Run again when a collection, data file or `.env` changes. Ctrl-C stops. |
| `--collections PATH` | Add a discovery path (repeatable). |

## Exit codes

`0` all passed · `1` an assertion failed · `2` network/exec error or bad path/name · `>2` crash. `golden run --help` prints them with examples.

:::warning
A `--filter` matching nothing runs 0 requests and still exits `0`. golden says so on stderr. Check `.totals.requests` (JSON reporter) if a script needs to be sure something ran.
:::

## Run again, faster

```bash
golden run --failed                  # only what failed last time
golden run --changed                 # only what you edited since the last commit
golden run --changed=origin/main     # only what this branch changed
golden run --watch                   # on every save
golden run collections/ --parallel 4 # four files at the same time
```

- `--failed` remembers the last result of each collection file, outside the repo. `GOLDEN_STATE_DIR` moves that folder.
- `--changed` compares each request with the same request at the git ref: its own definition, the folders above it, the collection settings and the collection variables it reads. It also runs the earlier requests that set a variable a changed request reads, and says so. In CI, fetch the ref first.
- `--watch` runs once, then again 200 ms after the last save. A change to a file the run does not read starts nothing.

## Cookies and connections

A run keeps one connection pool and one cookie jar, so a login cookie reaches the requests after it. `--no-cookies` switches the jar off.

## When a request fails

The pretty report shows, under the failed test, the file and line of the request, a hint when golden knows the likely cause, and the response. The JSON reporter adds the same as `failure` on that request, with secrets masked and bodies capped. Every request has an `id` (folder path + name), `path` and `line`, so two requests with one name are told apart.

## Recipes

```bash
golden run collections/ --env .env.staging                       # pick an environment
golden run collections/ --filter 'Auth/*'                        # only matching folders/requests
golden run collections/ --data users.csv                         # data-driven
golden run collections/ --reporter junit --output results.xml    # CI report
golden run collections/ --reporter json  --output run.json       # machine-readable for an agent
golden run --collections api/collections --collections web/collections   # many services at once
golden run collections/ --parallel 4 --snapshot                  # fast, and every response compared
```

See [Using it in CI](../ci.md) for the full pipeline story.
