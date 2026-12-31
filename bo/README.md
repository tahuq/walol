# kazaj

kazaj is a TypeScript utility that inspects YAML documents for colon quota issues and returns a precise exit code.

kazaj - colon quota for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: anchors and aliases can expand exponentially (the billion laughs pattern), while tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kazaj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
kazaj [pass] document #1: anchors and aliases can expand exponentially (the billion la
kazaj [repair] document #2: tabs are not allowed for indentation, only spaces
kazaj [note] document #3: a document can hold several streams separated by ---
kazaj [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
kazaj [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
kazaj [pass] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
kazaj [note] document #7: anchors and aliases can expand exponentially (the billion la
kazaj [note] document #8: tabs are not allowed for indentation, only spaces
kazaj [repair] document #9: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
