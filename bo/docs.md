# conek

conek checks URLs for protorel findings problems and prints a short, stable report you can diff in CI.

conek - protorel findings for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m conek sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form.

## Sample output

```
conek [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
conek [pass] URL #2: query parameter order is not significant to most servers but
conek [note] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
conek [repair] URL #4: default ports (80, 443) are usually dropped in canonical for
conek [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
conek [repair] URL #6: internationalized domain names are compared in punycode form
conek [pass] URL #7: percent-encoding is case-insensitive in hex digits but many 
conek [pass] URL #8: query parameter order is not significant to most servers but
conek [repair] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
