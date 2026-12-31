# funew

funew exists because vacation rollup on email addresses and headers kept going wrong in our scripts.

funew - vacation rollup for email addresses and headers, in Python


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
python -m funew sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
funew [pass] address #1: a valid syntax says nothing about whether the mailbox exists
funew [pass] address #2: header lines must be folded under 998 characters
funew [pass] address #3: the local part is case-sensitive by spec but almost never in
funew [note] address #4: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

funew only handles vacation rollup for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
