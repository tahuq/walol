# govuf

govuf exists because hashmark scorecard on TOML files kept going wrong in our scripts.

govuf - hashmark scorecard for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m govuf sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
govuf [repair] table #1: a table cannot be defined twice, even with the same keys
govuf [repair] table #2: local date-times carry no offset and are easy to misread as 
govuf [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
govuf [note] table #4: inline tables cannot span multiple lines in TOML 1.0
govuf [note] table #5: integers are 64-bit, so larger values must be strings
govuf [repair] table #6: dotted keys and table headers can define the same table in c
govuf [pass] table #7: a table cannot be defined twice, even with the same keys
govuf [pass] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

govuf only handles hashmark scorecard for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

govuf only handles hashmark scorecard for TOML files. Anything else is left to other tools.
