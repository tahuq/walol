# mekow

mekow checks TOML files for crlf rating problems and prints a short, stable report you can diff in CI.

mekow - crlf rating for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while integers are 64-bit, so larger values must be strings.

## Running it

```sh
python -m mekow sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
mekow [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
mekow [repair] table #2: integers are 64-bit, so larger values must be strings
mekow [repair] table #3: a table cannot be defined twice, even with the same keys
mekow [pass] table #4: dotted keys and table headers can define the same table in c
mekow [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
mekow [pass] table #6: local date-times carry no offset and are easy to misread as 
mekow [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
mekow [pass] table #8: integers are 64-bit, so larger values must be strings
mekow [pass] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

mekow only handles crlf rating for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
