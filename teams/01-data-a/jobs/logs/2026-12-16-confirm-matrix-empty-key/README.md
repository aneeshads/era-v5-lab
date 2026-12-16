# T01: `confirm_matrix.py` tells a run made before the empty-key rule from one made after it (16 Dec 2026)

#2195 (the fix for #2158) makes an empty H1 key match nothing in every H1 path. At its head `d190c6b6`, step 6 of
`dedup/confirm_matrix.py` checked the new rule on every overlap run, by one of two routes:
- **With `--docs`:** "no H1 pair holds an empty document". A run made before the rule has its empty documents in one H1
  group, so TSAI's 38-pack run (21 such pairs) failed: 21 of 22 checks, exit 1. Main passes it: 22 of 22, exit 0.
- **Without `--docs`:** "no H1 group has the size of the empty documents". TSAI's run failed the same way. A run made
  after the rule failed as well whenever a real exact group had as many members as there are empty documents, and that
  real group was taken out of the review matrix as if it were the empty documents.

What changed (on `d190c6b6`):
- `dedup/confirm_matrix.py`, step 6: the overlap tools write `empty_key_documents` in the summary from #2195 on.
  - **A run without that field** (made before the rule): main's check, with the same name and detail. It finds the
    group of empty documents by its size and rebuilds the matrix without it, for review.
  - **A run with the field:** that count must equal `empty_documents`, and with `--docs` no H1 pair may hold a document
    with no shingles. No group is taken out.
  - `confirmation.json` records which kind of run it was (`empty_document_group.run`).
- `dedup/tests/test_confirm_matrix.py`:
  - tests 6 and 7 are back as on main;
  - `make_run` can write `empty_key_documents`;
  - #2195's test of a run made after the rule now has that field;
  - its test that a real group of that size fails without `--docs` is replaced by one that the group is kept;
  - 3 more tests are new.

  Of the 17 tests, 5 fail against `d190c6b6` ([`new_tests_on_pr_head.txt`](new_tests_on_pr_head.txt)) and 5 against
  main ([`new_tests_on_main.txt`](new_tests_on_main.txt)).
- `dedup/overlap.py`, `dedup/h1_sha256.py`: `empty_key_documents` is read from the `Counter` and from `by_hash`, which
  each file already builds, instead of a pass over every document. The value is the same.
- `dedup/dedup.py` (the EMPTY DOCUMENTS note), `dedup/README_dedup.md` ("Empty documents") and
  `dedup/matrix_confirmation.md` (step 6, tests 13 to 17 and their result): text only. Before, they said every empty
  document shares one H1 key, so `overlap.py` reports them as exact copies.

## Input

TSAI's 38-pack overlap run, as returned on 10 Nov 2026 (`out/overlap_tsai`, not committed): 1,416,236 documents, 7 of
them empty, 2,711 qualifying pairs (H1 98, H2 2,613).

| File | sha256 |
|---|---|
| `overlap_summary.json` | `a1dec3f4e07153f02979ad92dc017c8c2a3df6458d9f8064817915b0d0b30cb0` |
| `overlap_matches.csv` | `a3ecfba78e450e60488b5f82d2b562e4fc1cef08012ad100469ae2efb4e18c1b` |
| `overlap_docs.parquet` | `15ed5627f10fe220623275331eeb0701186f57c4c694a1496f736f0593d67c9c` |

## Speed

One laptop, CPU (macOS arm64, Python 3.12.10, pytest 9.1.1, pyarrow 23.0.1). Nothing runs on a GPU; CUDA sync check:
TODO on CUDA.

`confirm_matrix.py` on TSAI's run, in a copy of main, of `d190c6b6` and of this branch, one after the other (wall time
from `/usr/bin/time -p`):

| Route | main `8efea321` | `d190c6b6` | this branch |
|---|---|---|---|
| without `--docs` | 22 of 22, exit 0, 0.24 s | 21 of 22, exit 1, 0.23 s | 22 of 22, exit 0, 0.23 s |
| with `--docs` | 22 of 22, exit 0, 0.83 s | 21 of 22, exit 1, 0.81 s | 22 of 22, exit 0, 0.82 s |

On both routes this branch prints the same 22 check lines as main. It writes the same four matrix files, byte for
byte, and the same `confirmation.json` apart from the new `run` field ([`compare.txt`](compare.txt)).

No Python loops over rows, documents, tokens or pairs: yes. The grep audit of the added lines has 5 hits
([`grep_audit.txt`](grep_audit.txt)):
- `cand`: main's line, over the H1 groups, with `and not after_rule` added.
- `is_h1`: reads the rule column of the matches, one value per match row, into a NumPy mask. It replaces the per-pair
  set lookups and the `.tolist()` of `d190c6b6`.
- One hit is the word "for" in the `dedup.py` note.
- `h1`: `d190c6b6`'s comprehension over distinct hashes, with its `Counter` kept in a name.
- One hit is in a test.

## Tests

```
python3 -B -m pytest teams/01-data-a/dedup/tests -q -p no:cacheprovider
```
609 passed in 134.67 s, in a checkout of this branch ([`tests.txt`](tests.txt)). In a copy that held only the Team 1 and
Team 2 folders, `test_h3_flores_check.py` skips one test, since it needs G9's files: this branch gives 608 passed, 1
skipped, and `d190c6b6` gives 604 passed, 1 skipped.
`test_confirm_matrix.py` alone: 17 passed ([`tests_confirm_matrix.txt`](tests_confirm_matrix.txt)).

## Files

| File | What it is |
|---|---|
| `tests.txt` | the dedup tests on this branch |
| `tests_confirm_matrix.txt` | `test_confirm_matrix.py` on this branch, test by test |
| `new_tests_on_pr_head.txt`, `new_tests_on_main.txt` | this branch's `test_confirm_matrix.py` against `confirm_matrix.py` of `d190c6b6` and of main |
| `run_main_*.log`, `run_pr_head_*.log`, `run_branch_*.log` | the six runs above (`nodocs`, `docs`), with the command on the first line |
| `compare.txt` | main's and this branch's outputs on TSAI's run, compared |
| `grep_audit.txt` | the grep audit of the added lines |

## Not done

- No overlap run made after the empty-key rule on real data. Those cases are tested on made-up runs only.
