# bowuh

bowuh checks version strings for feature listing problems and prints a short, stable report you can diff in CI.

bowuh - feature listing for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx bowuh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
bowuh [repair] version #1: a leading v is common in tags but not part of the semver gra
bowuh [pass] version #2: numeric pre-release identifiers compare numerically, others 
bowuh [repair] version #3: pre-release versions sort before the release with the same c
bowuh [repair] version #4: build metadata after + is ignored for precedence
bowuh [pass] version #5: leading zeros in numeric fields are invalid
bowuh [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
bowuh [note] version #7: a leading v is common in tags but not part of the semver gra
bowuh [repair] version #8: numeric pre-release identifiers compare numerically, others 
bowuh [note] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

bowuh only handles feature listing for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
