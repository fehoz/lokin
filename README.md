# lokin

lokin checks JSON documents for ref score problems and prints a short, stable report you can diff in CI.

lokin: compact json utility for ref score (typescript)


## Links

- [Releases](https://github.com/fehoz/lokin/releases) and [wiki](https://github.com/fehoz/lokin/wiki)

## Why

The tool exists because integers above 2^53 lose precision when parsed as IEEE-754 doubles. A related trap is that a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/lokin
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lokin input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Integers above 2^53 lose precision when parsed as IEEE-754 doubles. A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
lokin: document 1: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
lokin: document 2: ok - a UTF-8 byte order mark before the first brace breaks many s
lokin: document 3: fix - duplicate object keys are legal per RFC 8259 but most parser
lokin: document 4: fix - key order is not significant, so canonical output needs an e
lokin: document 5: ok - NaN and Infinity are not valid JSON even though JavaScript c
lokin: document 6: warn - deeply nested arrays can exhaust a recursive parser's stack
lokin: document 7: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
lokin: document 8: warn - a UTF-8 byte order mark before the first brace breaks many s
lokin: document 9: ok - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
