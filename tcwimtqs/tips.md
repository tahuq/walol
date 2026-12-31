# ninoj

ninoj exists because lumen baseline on measured quantities kept going wrong in our scripts.

ninoj - lumen baseline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Running it

```sh
npx ninoj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
ninoj [note] quantity #1: US customary and imperial gallons differ by about 20 percent
ninoj [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
ninoj [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
ninoj [note] quantity #4: the abbreviation m can mean metre or minute depending on con
ninoj [note] quantity #5: dimensionless ratios still need a stated base to compare
ninoj [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
ninoj [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
ninoj [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
ninoj [note] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
