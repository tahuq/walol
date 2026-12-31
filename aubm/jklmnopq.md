# qanap

I wrote qanap after the third time timer leak in dates and durations broke a release; it is one TypeScript file.

qanap - timer leak for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx qanap sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
qanap [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
qanap [repair] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
qanap [note] timestamp #3: adding a month to January 31 has no single right answer
qanap [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
qanap [repair] timestamp #5: the IANA time zone database changes several times a year
qanap [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

qanap only handles timer leak for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
