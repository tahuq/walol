# qofaj

I wrote qofaj after the third time factor coverage in measured quantities broke a release; it is one TypeScript file.

qofaj - factor coverage for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Running it

```sh
npx qofaj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
qofaj [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
qofaj [pass] quantity #2: dimensionless ratios still need a stated base to compare
qofaj [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
qofaj [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
qofaj [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
qofaj [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
qofaj [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
