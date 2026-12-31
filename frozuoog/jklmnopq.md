# mimix

mimix checks email addresses and headers for bimi breakdown problems and prints a short, stable report you can diff in CI.

mimix - bimi breakdown for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mimix sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted.

## Sample output

```
mimix [note] address #1: the local part is case-sensitive by spec but almost never in
mimix [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
mimix [note] address #3: a valid syntax says nothing about whether the mailbox exists
mimix [repair] address #4: header lines must be folded under 998 characters
mimix [repair] address #5: plus addressing (user+tag) is supported by many providers bu
mimix [repair] address #6: display names with commas must be quoted
mimix [note] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
