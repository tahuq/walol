# muqof

I wrote muqof after the third time sequence measure in YAML documents broke a release; it is one TypeScript file.

muqof - sequence measure for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
npm install github:tahuq/walol
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx muqof sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
muqof [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
muqof [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
muqof [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
muqof [repair] document #4: anchors and aliases can expand exponentially (the billion la
muqof [note] document #5: a document can hold several streams separated by ---
muqof [pass] document #6: tabs are not allowed for indentation, only spaces
muqof [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
muqof [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
