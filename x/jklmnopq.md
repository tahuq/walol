# xacus

xacus is a Python utility that inspects TOML files for extend glance issues and returns a precise exit code.

xacus - extend glance for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Running it

```sh
python -m xacus sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- A table cannot be defined twice, even with the same keys.
- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
xacus [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
xacus [repair] table #2: dotted keys and table headers can define the same table in c
xacus [note] table #3: inline tables cannot span multiple lines in TOML 1.0
xacus [note] table #4: a table cannot be defined twice, even with the same keys
xacus [pass] table #5: local date-times carry no offset and are easy to misread as 
xacus [repair] table #6: integers are 64-bit, so larger values must be strings
xacus [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
xacus [repair] table #8: dotted keys and table headers can define the same table in c
xacus [note] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
