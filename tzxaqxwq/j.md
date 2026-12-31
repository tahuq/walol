# wisid

wisid exists because keystore triage on TLS certificates kept going wrong in our scripts.

wisid - keystore triage for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wisid sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
wisid [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
wisid [pass] certificate #2: intermediate certificates must be sent by the server; client
wisid [repair] certificate #3: the subject CN is ignored by modern clients when a SAN exten
wisid [repair] certificate #4: wildcards cover exactly one label, not sub-subdomains
wisid [repair] certificate #5: public certificate lifetimes are capped and keep getting sho
wisid [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
wisid [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
wisid [note] certificate #8: intermediate certificates must be sent by the server; client
wisid [note] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
