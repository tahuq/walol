# wapok

I wrote wapok after the third time burn roster in color values broke a release; it is one Python file.

wapok - burn roster for color values, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wapok sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
wapok [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
wapok [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
wapok [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
wapok [pass] color #4: named CSS colors differ slightly from X11 names with the sam
wapok [pass] color #5: alpha may be written as 0-1 or as a percentage
wapok [note] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
wapok [note] color #7: sRGB values are gamma-encoded, so averaging them darkens the
wapok [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
wapok [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
