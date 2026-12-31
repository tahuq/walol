# mawuk

mawuk is a TypeScript utility that inspects version strings for monotonic survey issues and returns a precise exit code.

mawuk - monotonic survey for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, build metadata after + is ignored for precedence.

## Running it

```sh
npx mawuk sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
mawuk [repair] version #1: leading zeros in numeric fields are invalid
mawuk [pass] version #2: build metadata after + is ignored for precedence
mawuk [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
mawuk [pass] version #4: pre-release versions sort before the release with the same c
mawuk [pass] version #5: numeric pre-release identifiers compare numerically, others 
mawuk [note] version #6: a leading v is common in tags but not part of the semver gra
mawuk [note] version #7: leading zeros in numeric fields are invalid
mawuk [pass] version #8: build metadata after + is ignored for precedence
mawuk [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mawuk only handles monotonic survey for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
