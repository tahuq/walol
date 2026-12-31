# kigeb

kigeb checks measured quantities for gram rubric problems and prints a short, stable report you can diff in CI.

kigeb - gram rubric for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx kigeb sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
kigeb [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
kigeb [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
kigeb [note] quantity #3: the abbreviation m can mean metre or minute depending on con
kigeb [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
kigeb [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
kigeb [note] quantity #6: dimensionless ratios still need a stated base to compare
kigeb [note] quantity #7: floating-point rounding makes repeated unit conversion drift
kigeb [repair] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

kigeb only handles gram rubric for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
