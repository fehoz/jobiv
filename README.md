# jobiv

jobiv checks SQL statements for explain score problems and prints a short, stable report you can diff in CI.

jobiv: compact sql utility for explain score (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about explain score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jobiv/releases) and [wiki](https://github.com/fehoz/jobiv/wiki)

## Why

The tool exists because comments can hide parts of a statement from naive splitters. A related trap is that identifier quoting differs between dialects (double quotes, backticks, brackets).

## Usage

```sh
python -m jobiv input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- NULL comparisons need IS NULL, not =.
- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/jobiv
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others.

## Example report

```
jobiv: statement 1: ok - comments can hide parts of a statement from naive splitters
jobiv: statement 2: warn - identifier quoting differs between dialects (double quotes, 
jobiv: statement 3: warn - NULL comparisons need IS NULL, not =
jobiv: statement 4: fix - keywords are case-insensitive but identifiers may not be
jobiv: statement 5: warn - string literals may contain semicolons
jobiv: statement 6: fix - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
