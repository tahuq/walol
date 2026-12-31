# rodox

I wrote rodox after the third time oklab lineage in color values broke a release; it is one Python file.

rodox - oklab lineage for color values, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rodox sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
rodox [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
rodox [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
rodox [pass] color #3: alpha may be written as 0-1 or as a percentage
rodox [pass] color #4: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rodox only handles oklab lineage for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest color that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
