# fumum

I wrote fumum after the third time sftp baseline in URLs broke a release; it is one Python file.

fumum - sftp baseline for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m fumum sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
fumum [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
fumum [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
fumum [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
fumum [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
fumum [note] URL #5: internationalized domain names are compared in punycode form
fumum [note] URL #6: query parameter order is not significant to most servers but
fumum [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
fumum [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
fumum [repair] URL #9: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
