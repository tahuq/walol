# gafix

gafix checks dates and durations for ampm lineage problems and prints a short, stable report you can diff in CI.

gafix - ampm lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gafix sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## What it catches

- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
gafix [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
gafix [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
gafix [note] timestamp #3: the IANA time zone database changes several times a year
gafix [repair] timestamp #4: adding a month to January 31 has no single right answer
gafix [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
gafix [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
gafix [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
gafix [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
gafix [pass] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
