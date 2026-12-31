# gotar

gotar checks geographic coordinates for radius verdict problems and prints a short, stable report you can diff in CI.

gotar - radius verdict for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gotar sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Distance on a sphere is not Euclidean; haversine is the usual approximation. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Polygons that cross the antimeridian need special handling.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
gotar [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
gotar [repair] point #2: ring winding order matters in GeoJSON RFC 7946
gotar [repair] point #3: polygons that cross the antimeridian need special handling
gotar [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
gotar [repair] point #5: degrees-minutes-seconds strings use several symbol conventio
gotar [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
gotar [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
gotar [note] point #8: ring winding order matters in GeoJSON RFC 7946
gotar [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
