---
sidebar_position: 5
title: Claude Code plugin
---

# Drive it with an AI agent

`golden` is non-interactive and speaks JSON, so an agent (or any script) can run it and branch on the result. A bundled [Claude Code](https://claude.com/claude-code) plugin teaches one to do exactly that.

## Install

```text
/plugin marketplace add Andriiklymiuk/golden-cli
/plugin install golden@golden
```

The plugin shells out to the `golden` binary, so [install the CLI](./cli/install.md) too.

## Skills

| Skill · command | Ask Claude... |
| --- | --- |
| `create` · `/golden-create` | *"scaffold collections for this stack"* · *"a status check per service"* |
| `run` · `/golden-run` | *"run the collections with JUnit output for CI"* · *"rerun what failed"* |
| `load` · `/golden-load` | *"20 users for a minute: what is the p95?"* |
| `test` · `/golden-test` | *"assert login returns 200 and save the token"* · *"why is this test failing?"* |
| `send` · `/golden-send` | *"give me a masked curl for the create-user request"* |
| `import` · `/golden-import` | *"import this OpenAPI spec as Billing API"* |

## Why it works for agents

- **Non-interactive**: every command runs headless.
- **`--reporter json`**: machine-readable output (see the shape below).
- **Branchable exit codes**: `0` passed · `1` assertion failed · `2` network/exec error or bad path/name · `>2` crash. A typo'd name is `2` (a hard failure), not a silent pass.
- **`--output` is always written**, even when the run fails.

### The JSON an agent parses

```jsonc
{
  "collections": [
    {
      "name": "Fake APIs Collection",
      "file": "collections/sample-collection.json",
      "iterations": [
        {
          "index": 1,
          "requests": [
            {
              "name": "Get API Root",
              "method": "GET",
              "url": "https://swapi.info/api",
              "status": 200,
              "time_ms": 141,
              "assertions": [
                { "name": "Status code is 200", "passed": true, "error": null }
              ],
              "error": null,
              "passed": true,
              "id": "Films/Get API Root",
              "path": ["Films"],
              "line": 12
              // on a failed request only: "failure": { "hint", "request", "response" }
              // with --snapshot: "snapshot": "matched|written|updated|mismatch|missing"
            }
          ]
        }
      ]
    }
  ],
  "totals": {
    "requests": 1,
    "failed_requests": 0,
    "assertions": 2,
    "failed_assertions": 0,
    "total_ms": 141
  }
}
```

Read `.totals.failed_assertions` (or branch on the exit code); drill into
`.collections[].iterations[].requests[].assertions[].error` for the exact failure. A failed request also has `failure`: what golden sent, what the server answered (secrets masked) and a hint. After a fix, `golden run --failed` reruns only those requests. `golden list --json` and `golden doctor --json` answer without a run.

## MCP server

For a client with no shell, `golden mcp` serves six tools over stdio: `list_collections`, `run_collections`, `send_request`, `request_curl`, `check_setup` and `load_test`. It is off until a client config names it:

```json
{ "mcpServers": { "golden": { "command": "golden", "args": ["mcp", "--read-only"] } } }
```

`run_collections` takes `failed_only`, `changed_since`, `snapshots`, `snapshot_ignore` and `parallel`. `--read-only` keeps every tool to GET, HEAD and OPTIONS. `load_test` only loads a host on this machine or a private network.

:::tip Gotcha
A `--filter` that matches nothing runs **0** requests and still exits `0`. golden warns on stderr; check `.totals.requests` if you want to be sure something actually ran.
:::
