# dibeq

dibeq validates UUIDs and IDs for prefix score and reports problems in a stable, sortable format.

Prefix score checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about prefix score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dibeq/releases) and [wiki](https://github.com/tahuq/dibeq/wiki)

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/dibeq
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx dibeq sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Some systems store UUIDs with braces or without hyphens.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[FIXABLE] dibeq identifier=1 uppercase and lowercase hex forms denote the same UUID
[OK] dibeq identifier=2 UUID version 7 is time-ordered, version 4 is random
[OK] dibeq identifier=3 some systems store UUIDs with braces or without hyphens
[FIXABLE] dibeq identifier=4 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] dibeq identifier=5 the nil UUID (all zeros) often slips through validation
[WARN] dibeq identifier=6 byte order of UUIDs differs in some Microsoft formats
[WARN] dibeq identifier=7 uppercase and lowercase hex forms denote the same UUID
[WARN] dibeq identifier=8 UUID version 7 is time-ordered, version 4 is random
[WARN] dibeq identifier=9 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
