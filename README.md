# zowek

zowek is a utility that guesses CSV conventions, telling you the field delimiter, the way quotes are escaped and the newline style of any tabular text dump.

## The trouble with assumptions

Depending on regional settings, an identical office suite may split columns with `;` on one laptop and `,` on the next. Picking incorrectly rarely raises an error, so you end up with one giant field per row and nobody notices until much later. Running zowek first settles the matter up front.

## Invocation

```sh
python3 zowek.py invoices.csv
python3 zowek.py --json --rows 800 dumps/*.tsv
```

Unless told otherwise it reads 200 records from the top; that usually suffices, and huge inputs never balloon RAM.

## Fields in the output

- Separator character: one of `,`, `;`, `|` or a tab.
- Quoting mark, plus how literal quotes inside values get protected (repetition or a backslash).
- Newline convention, with a flag if CRLF and LF are both present.
- A header guess for row one.
- A score from 0 to 1 expressing how sure it is.

## The scoring method

A tiny quote-aware parser splits the sample once per possible separator. Whichever choice yields the steadiest number of columns is selected; if two draw level, more columns beats fewer. Multi-line cells, such as postal addresses, stay attached to their row and therefore cannot skew the tally. To judge the header it checks value kinds, since a word perched over thirty integers is almost certainly a column name.

## Known shortcomings

Column-aligned formats without separators are unsupported; expect a score near zero. One-column inputs cannot be resolved by anyone, so the utility admits it rather than making something up. Source files are left untouched. If you want conversion, feed the JSON report to whatever loader you already use.

## Exit codes

Zero means every file was classified with confidence above the threshold, one means at least one file fell below it, and two means a file could not be read at all. The threshold defaults to 0.8 and is set with `--min`.

## Encoding

A byte order mark is honoured when present. Otherwise the sample is decoded as UTF-8 and, failing that, as Windows-1252, and the report names which of the two succeeded so that the loader can be told.

## Interpreting a low score

A weak result usually means a preamble above the real header, such as a title line or an export timestamp, and `--skip 3` steps over it. Trailing summary rows cause the same effect at the other end and are simply outside the sample on long files.

## Using it from a script

With `--json` each file produces one object containing the chosen settings and the runner-up, so a pipeline can refuse anything ambiguous. The runner-up is worth logging. When two delimiters score within a few points of each other, the sample usually contains free text full of punctuation, and a person should look at it once.

## Huge files

Sampling only the top of a file is a trade. If a later section was appended by a different program, the first rows will not reveal it, and `--spread` takes samples from the middle and the end as well. Disagreement between those regions is reported as a warning naming the byte offset where the style appears to change.

## Installation

The tool is a single Python file with no third party imports, so copying it into a repository next to the loader is a perfectly reasonable way to ship it.
