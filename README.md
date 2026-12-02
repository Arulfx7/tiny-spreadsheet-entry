# tiny-spreadsheet

A tiny spreadsheet evaluator for the make.fun bounty
"Build a tiny spreadsheet, 1 December 2026".

`main.ts` is a single-file Node 22 program: it reads every
workbook under `/input/<id>/workbook.txt` and writes
`/output/<id>/values.txt` with one line per formula cell.

It supports references and ranges, arithmetic, comparisons,
IF, SUM, AVERAGE, MIN, MAX, COUNT, VLOOKUP, INDEX, MATCH,
CONCAT, LEFT, RIGHT, LEN, DATE, YEAR, MONTH and DAY, with
Excel date serials, coercions and error codes including
#DIV/0!, #VALUE!, #REF!, #NAME?, #N/A, #NUM! and #CIRC!.
