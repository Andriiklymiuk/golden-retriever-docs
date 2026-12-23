---
sidebar_position: 3
title: snapshots
---

# Snapshots

A test for every endpoint that has none yet. The first run saves each response. Later runs compare the new response with the saved one and fail on a difference.

```bash
golden run --snapshot                  # save what is missing, compare the rest
golden run --update-snapshots          # the change is right: accept it
golden run --snapshot --snapshot-ignore updatedAt,items.*.price
```

## The file

One file per collection, next to it: `collections/__snapshots__/<collection file>.snap.json`. Commit it. Each request is saved under its id with the status, the content type and the body.

Values that change on every call are saved as a type, not a value:

| Marker | Matches |
| --- | --- |
| `<uuid>` | any UUID |
| `<date-time>` | any ISO date and time |
| `<timestamp>` | any Unix time |
| `<jwt>` | any signed token |
| `<any>` `<string>` `<number>` `<boolean>` `<array>` `<object>` | a value of that type; write these by hand |
| `<and N more items>` | the rest of a long list |

golden writes the first four by itself. Edit the file to loosen any other field; an update keeps the markers you wrote.

## Ignore a field

`--snapshot-ignore` takes field names. A bare name matches at any depth; a path is exact: `items.*.price`, `meta.**`. The run prints the fields that differ and the flag that ignores them.

## In CI

When the `CI` variable is set, golden never writes a snapshot. A request with no snapshot fails, so a new endpoint cannot pass untested.

## In the report

A snapshot shows as one more test on the request, named `snapshot`. The JSON reporter adds `"snapshot": "matched" | "written" | "updated" | "mismatch" | "missing"`.
