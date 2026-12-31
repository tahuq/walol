# quler

I wrote quler after the third time complement overview in color values broke a release; it is one Python file.

quler - complement overview for color values, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m quler sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
quler [repair] color #1: hex colors come in 3, 4, 6 and 8 digit forms
quler [repair] color #2: named CSS colors differ slightly from X11 names with the sam
quler [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
quler [note] color #4: alpha may be written as 0-1 or as a percentage
quler [note] color #5: sRGB values are gamma-encoded, so averaging them darkens the
quler [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
quler [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
quler [repair] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

quler only handles complement overview for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

quler only handles complement overview for color values. Anything else is left to other tools.
