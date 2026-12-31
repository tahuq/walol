# povoh

I wrote povoh after the third time init recap in Dockerfiles broke a release; it is one Python file.

povoh - init recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m povoh sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/tahuq/walol
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
povoh [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
povoh [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
povoh [note] instruction #3: a .dockerignore file controls what reaches the build context
povoh [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
povoh [repair] instruction #5: build arguments declared before FROM are only visible to FRO
povoh [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
povoh [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
povoh [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
povoh [pass] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

povoh only handles init recap for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
