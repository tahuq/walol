# cuses

cuses is a TypeScript utility that inspects measured quantities for kilogram leak issues and returns a precise exit code.

cuses - kilogram leak for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cuses sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
cuses [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
cuses [note] quantity #2: US customary and imperial gallons differ by about 20 percent
cuses [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
cuses [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
cuses [pass] quantity #5: the abbreviation m can mean metre or minute depending on con
cuses [pass] quantity #6: dimensionless ratios still need a stated base to compare
cuses [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
cuses [note] quantity #8: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
