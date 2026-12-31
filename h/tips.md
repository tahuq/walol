# xosis

xosis is a Python utility that inspects Dockerfiles for network coverage issues and returns a precise exit code.

xosis - network coverage for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/walol/releases) and [wiki](https://github.com/tahuq/walol/wiki)

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m xosis sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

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
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
xosis [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
xosis [note] instruction #2: build arguments declared before FROM are only visible to FRO
xosis [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
xosis [note] instruction #4: a .dockerignore file controls what reaches the build context
xosis [pass] instruction #5: each RUN line creates a layer, so cleanup in a later line do
xosis [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
xosis [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
xosis [note] instruction #8: build arguments declared before FROM are only visible to FRO
xosis [pass] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
