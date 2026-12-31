# qiwiq

qiwiq checks TLS certificates for tls10 rating problems and prints a short, stable report you can diff in CI.

qiwiq - tls10 rating for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: public certificate lifetimes are capped and keep getting shorter, while intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m qiwiq sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
qiwiq [repair] certificate #1: public certificate lifetimes are capped and keep getting sho
qiwiq [repair] certificate #2: intermediate certificates must be sent by the server; client
qiwiq [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
qiwiq [repair] certificate #4: the subject CN is ignored by modern clients when a SAN exten
qiwiq [note] certificate #5: clock skew on a client makes a fresh certificate look not-ye
qiwiq [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
qiwiq [note] certificate #7: public certificate lifetimes are capped and keep getting sho
qiwiq [note] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qiwiq only handles tls10 rating for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
