# Gold reader check: math-finemath and sci-finepdfs (Team 1, Data A)

On the gold sets of math-finemath and sci-finepdfs, cleaner v1.5 changes or drops more gold documents than the harm
test allows ([#1609](https://github.com/theschoolofai/era-v5-lab/pull/1609)). TSAI has not waived these failures. It
asked for a second reader's check, the same check that [#1449](https://github.com/theschoolofai/era-v5-lab/pull/1449)
records for en-nemotroncc. These sheets are that check, one for each pack.

| Sheet | Pack | Documents | Rows |
|---|---|---|---|
| [`math-finemath_reading_sheet.csv`](math-finemath_reading_sheet.csv) | `math-finemath` | 2 of its 86 gold documents | 2 |
| [`sci-finepdfs_reading_sheet.csv`](sci-finepdfs_reading_sheet.csv) | `sci-finepdfs` | 5 of its 202 gold documents | 12 |

Each row is one change. A fixed document has one row for each changed line. A dropped document has one row with its
whole text. Every change that the cleaner makes to these 7 documents is a row, and nothing else in them changes.

## How to read a row

- `before` is the text around the change, with the change between `⟦` and `⟧`. `after` is the same place after the
  cleaner. For a dropped document, `before` is the whole document and `after` is empty.
- `⏎` is a line break.
- `rule` is the cleaner rule that makes the change. `v15_action` is what cleaner v1.5 does to the whole document:
  `fix` (kept, with the change) or `drop`.
- The text of row 3 of the sci-finepdfs sheet is in Finnish: it is the document's abstract.

## The rules

| Rule | Action | What the rule targets |
|---|---|---|
| `DA-A8-001` | fix | Words run together, because a line break or space was lost, as in `ProblemsThe`. It puts a space back before a capitalised word that opens a sentence or heading. |
| `DA-C9-003` | drop | A page made from a template for one value. |
| `DA-A7-001` | fix | A word split at a line-end hyphen: the hyphen was kept and the line break became a space. |
| `DA-C7-004` | fix | Missing figures: a Markdown image link to a file that isn't there. It replaces the link with its caption. |
| `DA-C7-005` | drop | A near-empty document: only a title or a header is left, and the body is gone. It drops documents under 250 characters. |

## What to fill in

| Column | Write |
|---|---|
| `defect` | `yes` if the `before` text has the defect the rule targets, `no` if it doesn't, `unsure` if you can't tell |
| `label` | For a fix: `right` if the `after` text is what the writer meant, `harm` if the rule damaged it, `unsure` if you can't tell. For a drop: `right` if the whole document should go, `harm` if it should stay, `unsure` if you can't tell |
| `note` | optional: why, if you wrote `no`, `harm` or `unsure` |

Please edit only `defect`, `label` and `note`, and keep every other column and row as it is.

## Before you start

- You can take one sheet or both.
- If you labelled the gold set of a pack, please leave that pack's sheet to another reader.
- Please fill in your sheet before you open other readers' sheets on the issue.

## Send it back

Attach each filled CSV in a comment on [issue #2](https://github.com/aneeshads/era-v5-lab/issues/2) of this fork, with
the date you read it. Please don't post it in the lab repo or a chat channel. The text comes from the public FineMath and FinePDFs datasets. This branch is for the reader
only and is not part of the lab repo.
