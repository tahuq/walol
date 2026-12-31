# qidaj

qidaj exists because gammaramp roster on color values kept going wrong in our scripts.

qidaj - gammaramp roster for color values, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m qidaj sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
qidaj [pass] color #1: named CSS colors differ slightly from X11 names with the sam
qidaj [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
qidaj [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
qidaj [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
qidaj [repair] color #5: alpha may be written as 0-1 or as a percentage
qidaj [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
qidaj [repair] color #7: named CSS colors differ slightly from X11 names with the sam
qidaj [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qidaj only handles gammaramp roster for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

qidaj only handles gammaramp roster for color values. Anything else is left to other tools.
