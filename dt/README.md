# xatel

xatel is a TypeScript utility that inspects measured quantities for nano sample issues and returns a precise exit code.

xatel - nano sample for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Running it

```sh
npx xatel sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
xatel [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
xatel [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
xatel [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
xatel [repair] quantity #4: dimensionless ratios still need a stated base to compare
xatel [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
xatel [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
xatel [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
xatel [repair] quantity #8: the abbreviation m can mean metre or minute depending on con
xatel [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
