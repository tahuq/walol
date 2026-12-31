# gekeh

I wrote gekeh after the third time constraint breakdown in version strings broke a release; it is one TypeScript file.

gekeh - constraint breakdown for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gekeh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. A leading v is common in tags but not part of the semver grammar. On top of that, build metadata after + is ignored for precedence.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
gekeh [repair] version #1: a leading v is common in tags but not part of the semver gra
gekeh [note] version #2: build metadata after + is ignored for precedence
gekeh [note] version #3: leading zeros in numeric fields are invalid
gekeh [note] version #4: numeric pre-release identifiers compare numerically, others 
gekeh [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
gekeh [pass] version #6: pre-release versions sort before the release with the same c
gekeh [pass] version #7: a leading v is common in tags but not part of the semver gra
gekeh [repair] version #8: build metadata after + is ignored for precedence
gekeh [pass] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
