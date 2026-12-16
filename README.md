# tutew

Lint-style attr dupe checks for XML documents, implemented in TypeScript with zero dependencies.

Attr dupe checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/tutew/releases) and [wiki](https://github.com/tahuq/tutew/wiki)

## Quick start

```sh
npx tutew sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: external entities can read local files if the parser resolves them (XXE); and separately, namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/tutew
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Whitespace between elements may or may not be significant.
- CDATA sections and escaped text are equivalent after parsing.
- Attribute order is not significant, so canonical form needs sorting.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. Attribute order is not significant, so canonical form needs sorting. An XML declaration's encoding must match the actual bytes.

## Example run

```
[FIXABLE] tutew element=1 external entities can read local files if the parser resolve
[OK] tutew element=2 namespace prefixes are arbitrary; only the URI identifies th
[OK] tutew element=3 whitespace between elements may or may not be significant
[OK] tutew element=4 CDATA sections and escaped text are equivalent after parsing
[WARN] tutew element=5 attribute order is not significant, so canonical form needs 
[FIXABLE] tutew element=6 an XML declaration's encoding must match the actual bytes
[FIXABLE] tutew element=7 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
