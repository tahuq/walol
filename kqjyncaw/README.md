# wavew

I wrote wavew after the third time quoting review in TOML files broke a release; it is one Python file.

wavew - quoting review for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: a table cannot be defined twice, even with the same keys. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m wavew sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
wavew [repair] table #1: a table cannot be defined twice, even with the same keys
wavew [pass] table #2: inline tables cannot span multiple lines in TOML 1.0
wavew [pass] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
wavew [repair] table #4: integers are 64-bit, so larger values must be strings
wavew [pass] table #5: local date-times carry no offset and are easy to misread as 
wavew [note] table #6: dotted keys and table headers can define the same table in c
wavew [repair] table #7: a table cannot be defined twice, even with the same keys
wavew [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
wavew [repair] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

wavew only handles quoting review for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
