# hihes

hihes exists because hsb catalog on color values kept going wrong in our scripts.

hihes - hsb catalog for color values, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hihes sample.color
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
| `--limit N` | inspect at most N colors |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
hihes [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
hihes [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
hihes [repair] color #3: alpha may be written as 0-1 or as a percentage
hihes [pass] color #4: named CSS colors differ slightly from X11 names with the sam
hihes [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
hihes [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
hihes [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
hihes [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
hihes [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hihes only handles hsb catalog for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
