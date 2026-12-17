# nezuj

Lint-style hyphen guard checks for UUIDs and IDs, implemented in TypeScript with zero dependencies.

Hyphen guard checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about hyphen guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nezuj/releases) and [wiki](https://github.com/tahuq/nezuj/wiki)

## Setup

```sh
npm install github:tahuq/nezuj
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nezuj sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Byte order of UUIDs differs in some Microsoft formats. That alone justifies a check. Add the fact that uppercase and lowercase hex forms denote the same UUID.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- UUID version 7 is time-ordered, version 4 is random.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[OK] nezuj identifier=1 byte order of UUIDs differs in some Microsoft formats
[OK] nezuj identifier=2 uppercase and lowercase hex forms denote the same UUID
[WARN] nezuj identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] nezuj identifier=4 UUID version 7 is time-ordered, version 4 is random
[OK] nezuj identifier=5 the nil UUID (all zeros) often slips through validation
[WARN] nezuj identifier=6 ULIDs use Crockford base32 and sort lexically by time
[WARN] nezuj identifier=7 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] nezuj identifier=8 uppercase and lowercase hex forms denote the same UUID
[WARN] nezuj identifier=9 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
