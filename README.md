# casid

I wrote casid after the third time entrypoint report in Dockerfiles broke a release; it is one Python file.

casid - entrypoint report for Dockerfiles, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about entrypoint report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/casid/releases) and [wiki](https://github.com/gomyx/casid/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m casid sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/casid
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context.

## Sample output

```
casid [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
casid [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
casid [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
casid [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
casid [pass] instruction #5: build arguments declared before FROM are only visible to FRO
casid [repair] instruction #6: a .dockerignore file controls what reaches the build context
casid [note] instruction #7: the latest tag is mutable and breaks reproducible builds
casid [repair] instruction #8: each RUN line creates a layer, so cleanup in a later line do
casid [note] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
