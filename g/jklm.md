# hepih

hepih exists because dsn verdict on email addresses and headers kept going wrong in our scripts.

hepih - dsn verdict for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m hepih sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
hepih [note] address #1: internationalized addresses need SMTPUTF8 support end to end
hepih [repair] address #2: the local part is case-sensitive by spec but almost never in
hepih [repair] address #3: header lines must be folded under 998 characters
hepih [note] address #4: display names with commas must be quoted
hepih [note] address #5: a valid syntax says nothing about whether the mailbox exists
hepih [pass] address #6: plus addressing (user+tag) is supported by many providers bu
hepih [note] address #7: internationalized addresses need SMTPUTF8 support end to end
hepih [note] address #8: the local part is case-sensitive by spec but almost never in
hepih [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hepih only handles dsn verdict for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
