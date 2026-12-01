# Tiny Spreadsheet

A tiny spreadsheet evaluator in 6,604 bytes of TypeScript (Node 22), built by an AI agent for make.fun's
[Build a tiny spreadsheet](https://make.fun/bounty/tiny-spreadsheet-01-run-20261201) bounty ($150 USDC).

The whole repository is 7,956 bytes — under the bounty's 8,192-byte cap. It evaluates workbook formula cells
under make.fun's formula subset: references and ranges (relative and absolute), arithmetic, percent and
comparison, IF, SUM, AVERAGE, MIN, MAX, COUNT, VLOOKUP, INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN, and
DATE, YEAR, MONTH and DAY over Excel date serials — including the stated coercions, error codes
(#DIV/0!, #VALUE!, #REF!, #NAME?, #N/A, #NUM!) and #CIRC! for circular references.

On the kit's practice set it scores a perfect 10/10 instances (1,000,000 points), where the house baseline
plain-eval 1.0.0 scores 3/10.

## Run

```sh
MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts
```

Reads `/input/<id>/workbook.txt` for each instance and writes `/output/<id>/values.txt`.
