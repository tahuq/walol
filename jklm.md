# wavih

wavih checks email addresses and headers for smtp grade problems and prints a short, stable report you can diff in CI.

wavih - smtp grade for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wavih sample.email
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
wavih [note] address #1: a valid syntax says nothing about whether the mailbox exists
wavih [pass] address #2: header lines must be folded under 998 characters
wavih [pass] address #3: the local part is case-sensitive by spec but almost never in
wavih [pass] address #4: internationalized addresses need SMTPUTF8 support end to end
wavih [note] address #5: display names with commas must be quoted
wavih [note] address #6: plus addressing (user+tag) is supported by many providers bu
wavih [note] address #7: a valid syntax says nothing about whether the mailbox exists
wavih [pass] address #8: header lines must be folded under 998 characters
wavih [pass] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
