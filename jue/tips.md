# qacix

qacix is a Python utility that inspects TLS certificates for tls11 review issues and returns a precise exit code.

qacix - tls11 review for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m qacix sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N certificates |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
qacix [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
qacix [repair] certificate #2: intermediate certificates must be sent by the server; client
qacix [pass] certificate #3: PEM bundles can hold certificates in any order, but servers 
qacix [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
qacix [note] certificate #5: the subject CN is ignored by modern clients when a SAN exten
qacix [note] certificate #6: public certificate lifetimes are capped and keep getting sho
qacix [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
qacix [note] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qacix only handles tls11 review for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
