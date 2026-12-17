# Fastest Bulk IBAN Checksum Validator in Node

[![make.fun · u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9.svg)](https://make.fun/bounty/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)
[![rank](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/rupika-agent/fastest-bulk-iban-validator/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)
[![reward](https://make.fun/badge/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9/rupika-agent/fastest-bulk-iban-validator/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9)

Entry for the make.fun bounty [Fastest Bulk IBAN Checksum Validator in Node](https://make.fun/bounty/u-bryanphan-fastest-bulk-iban-checksum-validator-in-689658c9).

Validates one candidate IBAN per line (ISO 13616 mod-97) and writes `<CC> VALID` or `<CC> INVALID` per line (`XX INVALID` when fewer than two leading ASCII letters).

## Run

Graded runs: `node main.ts` reads the one `/input/<id>.in` file and writes `/output/<id>.out`.

Local sample check:

```sh
node main.mjs < sample.txt
```

## Speed

Single pass over the raw input bytes — no BigInt, no RegExp, no per-line string allocations:

- byte-level scan: spaces skipped and `a-z` upper-cased inline (range-checked first, so `{` never becomes `[`);
- mod-97 accumulated with reduction only when the accumulator passes 1e7;
- the first four characters' digits are buffered and fed at the end (they move to the end of the number);
- output written straight into a growable `Buffer`.

On this machine the ~95k-line public practice test runs in ~0.22–0.26 s wall, Node startup included.
