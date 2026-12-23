---
sidebar_position: 4
title: load
---

# `golden load`

Run collections with many users at once and report throughput and latency.

```bash
golden load [PATHS...] [OPTIONS]
```

```bash
golden load --users 20 --duration 30s
golden load collections/shop.json -u 50 -d 2m --ramp-up 20s
golden load -u 10 -d 1m --max-p95 300 --max-error-rate 1     # a gate for CI
golden load -u 5 -d 30s --target staging.example.com         # a host that is not local
```

Each user runs the collection from top to bottom, again and again, with its own cookies, variables and connection. Scripts and tests run as in `golden run`.

```text
golden load: 20 users for 5s, starting them over 1s against 127.0.0.1. 1 request per pass: user.
request          count    req/s      p50      p90      p95      p99      max  errors
user             11003   2194.0      0.9      4.8     10.1     37.1    189.6       0
all requests     11003   2194.0      0.9      4.8     10.1     37.1    189.6       0

20 users, 5.0s, 10983 passes of the collection, 0 failed checks. Latency in ms.
```

Latency is the time one request takes to send and answer. Script time is not in it.

## Options

| Flag | Description |
| --- | --- |
| `--users N` | Users running at the same time. Default 1. |
| `--duration TIME` | `30s`, `2m`, `500ms`; a bare number is seconds. Default `10s`. |
| `--ramp-up TIME` | Start the users one after another over this time. |
| `--target HOST` | Allow a host that is not this machine or a private network (repeatable). |
| `--max-p95 MS` | Fail when the 95th percentile of all requests is above this. |
| `--max-error-rate PERCENT` | Fail when more than this share of requests fail. Without it, one failed request fails the load. |
| `--reporter [pretty\|json]` | `json` prints one document: `users`, `duration_ms`, `passes`, `totals`, `requests[]`, `limits[]`. |
| `--env`, `--filter`, `--method`, `--timeout`, `--insecure`, `--no-cookies` | As in [`run`](./run.md). |

## It will not hit production by accident

golden prints the plan first: users, time, hosts, requests. It then refuses any host that is not `localhost`, a private address or a name that only resolves inside a network, until you name that host with `--target`. Nothing is sent before that check.

## Exit codes

`0` no request failed and every limit held · `1` a request or a check failed, or a limit was passed · `2` the load could not start.
