# cawup

cawup is a small Python tool for submodule pin on Git repositories: it reads input, reports what it finds, and exits with a clear status code.

cawup: compact git utility for submodule pin (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about submodule pin
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/cawup/releases) and [wiki](https://github.com/fehoz/cawup/wiki)

## Usage

```sh
python -m cawup input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, default branch names vary between main, master and others. Second, commit dates and author dates differ after a rebase.

## Install

```sh
pip install git+https://github.com/fehoz/cawup
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Merged branches are not always deleted on the remote.
- Shallow clones hide history that age checks depend on.
- Tags can be lightweight or annotated, with different metadata.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Merged branches are not always deleted on the remote. Shallow clones hide history that age checks depend on. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths.

## Example report

```
cawup: ref 1: warn - default branch names vary between main, master and others
cawup: ref 2: ok - commit dates and author dates differ after a rebase
cawup: ref 3: ok - merged branches are not always deleted on the remote
cawup: ref 4: ok - shallow clones hide history that age checks depend on
cawup: ref 5: fix - tags can be lightweight or annotated, with different metadat
cawup: ref 6: fix - branch names can contain slashes, which look like paths
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
