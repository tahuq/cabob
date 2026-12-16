# cabob

Use cabob when you want ksuid time on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Ksuid time checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ksuid time
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/cabob/releases) and [wiki](https://github.com/tahuq/cabob/wiki)

## The problem

Edge cases drive this project. Example one: the nil UUID (all zeros) often slips through validation. Example two: some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:tahuq/cabob
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx cabob sample.uuid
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- Byte order of UUIDs differs in some Microsoft formats.
- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. Byte order of UUIDs differs in some Microsoft formats. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time.

## Example run

```
[WARN] cabob identifier=1 the nil UUID (all zeros) often slips through validation
[WARN] cabob identifier=2 some systems store UUIDs with braces or without hyphens
[OK] cabob identifier=3 UUID version 7 is time-ordered, version 4 is random
[OK] cabob identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] cabob identifier=5 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] cabob identifier=6 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] cabob identifier=7 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
