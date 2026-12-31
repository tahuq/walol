# ranil

ranil is a Python utility that inspects URLs for hostless glance issues and returns a precise exit code.

ranil - hostless glance for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m ranil sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
ranil [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
ranil [note] URL #2: query parameter order is not significant to most servers but
ranil [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
ranil [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ranil [pass] URL #5: internationalized domain names are compared in punycode form
ranil [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
ranil [note] URL #7: percent-encoding is case-insensitive in hex digits but many 
ranil [pass] URL #8: query parameter order is not significant to most servers but
ranil [pass] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

ranil only handles hostless glance for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
