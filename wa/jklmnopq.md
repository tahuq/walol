# ziqic

ziqic checks dates and durations for isoweek health problems and prints a short, stable report you can diff in CI.

ziqic - isoweek health for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ziqic sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
ziqic [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
ziqic [pass] timestamp #2: adding a month to January 31 has no single right answer
ziqic [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
ziqic [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
ziqic [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
ziqic [repair] timestamp #6: the IANA time zone database changes several times a year
ziqic [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

ziqic only handles isoweek health for dates and durations. Anything else is left to other tools.
