# lumuh

Lint-style dotdot resolve checks for file paths, implemented in Python with zero dependencies.

Dotdot resolve checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dotdot resolve
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lumuh/releases) and [wiki](https://github.com/tahuq/lumuh/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/lumuh
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m lumuh sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that symlinks can make two different paths point to one file.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads paths incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Unicode file names may be stored in NFC or NFD depending on the OS. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[FIXABLE] lumuh path=1 path length limits differ between systems and APIs
[OK] lumuh path=2 symlinks can make two different paths point to one file
[OK] lumuh path=3 Unicode file names may be stored in NFC or NFD depending on 
[OK] lumuh path=4 Windows accepts both slashes but some APIs only one
[FIXABLE] lumuh path=5 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] lumuh path=6 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
