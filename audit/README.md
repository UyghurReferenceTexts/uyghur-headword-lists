# Audit data

The raw data behind the OCR audit benchmark in the root README, and the record
of the cross-check against an independent digitization of the 2009 dictionary.
Every figure in those sections can be recomputed from these files.

| file | rows | contents |
|---|---:|---|
| `gemini_audit.tsv` | 16,149 | every correction proposed during the audit, with the native speaker's verdict |
| `print_errors.tsv` | 238 | misprints in the printed dictionaries themselves |
| `gheyret_crosscheck.tsv` | 1,357 | the 2009 dictionary compared with an independent digitization, each difference resolved against the scan |
| `gemini_recall.tsv` | 1,628 | 2009 dictionary: every error the model missed, for the recall figures |

`gemini_audit.tsv` and `print_errors.tsv` are generated from the dictionary
workbooks by `export_audit.py` and are not edited by hand.
`gheyret_crosscheck.tsv` and `gemini_recall.tsv` are exported by hand from
review workbooks; no script regenerates them.

## How the audit worked

All three dictionaries were audited with `gemini-3.1-pro-preview`. The model
read each scanned page column alongside the rows OCR had produced from it and
proposed corrections. A native speaker then checked every proposal against the
scan and accepted or rejected it. The audit scripts were adjusted for each
dictionary's layout and era, so a few columns exist only for some dictionaries;
they are left empty elsewhere.

## `gemini_audit.tsv`

One row per proposed correction.

| column | meaning |
|---|---|
| `dictionary` | work and volume, e.g. `izahliq_lughet_1990s_v3` |
| `image` | the scanned column image the proposal refers to |
| `row_id` | the entry the proposal concerns |
| `issue` | the model's error class, e.g. `wrong_characters`, `missing_headword` |
| `field` | which part of the entry the proposal changes |
| `excel_text` | the text as OCR produced it |
| `image_text` | the text the model read from the scan, i.e. its proposed correction |
| `explanation` | the model's own explanation, verbatim (English) |
| `confidence` | the model's self-reported confidence |
| `decision` | the native speaker's verdict: `accept` or `reject` |
| `finder` | who proposed it: `gemini`, `script` or `claude` (see below) |
| `attestation_class` | 1990s volumes 1–5 only: whether each form occurs in that volume's definitions |
| `note` | reviewer and script notes made during the audit |
| `applied` | what was done to the list as a result |

**Only `gemini` rows are part of the benchmark.** The other rows were found by
separate checks run alongside the audit: 112 `script` rows in the 2009
dictionary (stray parenthetical text, generated mechanically) and 40 `claude`
rows in the 1990s volumes (mostly possible lost entries). They are kept so the
file is the complete record of what was reviewed.

**Only `accept` and `reject` count.** 63 rows in the 2009 dictionary carry no
verdict or a different note, because the error had already been corrected
before the proposal was reviewed.

To reproduce the benchmark table:

```python
import csv
from collections import Counter

rows = csv.DictReader(open("gemini_audit.tsv", encoding="utf-8"),
                      delimiter="\t", quoting=csv.QUOTE_NONE)
total, accepted = Counter(), Counter()
for r in rows:
    if r["finder"] == "gemini" and r["decision"] in ("accept", "reject"):
        total[r["dictionary"]] += 1
        accepted[r["dictionary"]] += r["decision"] == "accept"
for d in total:
    print(d, total[d], accepted[d], f"{100 * accepted[d] / total[d]:.1f}%")
```

This gives 15,934 proposals and 9,560 accepted (60.0%), as in the root README.

## Recall (2009 dictionary only)

The root README also gives the model's recall for the 2009 dictionary: of the
real errors on the page, how many it proposed. This needs the full set of
errors, which exists only for a dictionary audited by hand entry by entry. So
far that is the 2009 dictionary (v1.4.0).

**How it was counted.** The 2009 workbook as the model's audit left it (the
state before any manual fix, release 1.3.0) was compared with the workbook
after the manual audit, cell by cell.

- *Found:* the model's accepted proposals in that class, plus proposals the
  round-1 review rejected whose exact form is now in the list (31 spelling,
  1 other). The precision figures above are unchanged.
- *Missed:* every cell corrected after the model's pass that it did not
  propose. Spelling: 1,551 cells (595 headwords, 956 sub-entries). In 125 of
  them the model had flagged the cell with a wrong fix; they count as missed.
  Round 1's corpus screens documented 79 further verbal-noun vowel errors the
  model missed, but they were not recorded row by row and are not in the file;
  counting them gives a spelling recall of 60.2%. Skipped headwords: 21 rows inserted by hand
  whose text existed nowhere in the list. Parenthetical text in the wrong
  column: 24 fragments removed by hand.
- *Left out:* misprints of the printed book (`print_errors.tsv`), spacing and
  formatting changes, entries moved within the list, encoding fixes (invisible
  on the scan, 36 cells in round 1), and about 40 structural fixes that could
  not be assigned to one class.

| class | found | missed | recall |
|---|---:|---:|---:|
| `split_parenthetical` | 482 | 24 | 95.3% |
| `wrong_characters` | 2,470 | 1,551 | 61.4% |
| `missing_headword` | 29 | 21 | 58.0% |

Errors that neither the model nor the manual audit found are not counted, so
true recall can only be lower.

### `gemini_recall.tsv`

One row per error behind the recall table: the misses, and the round-1
rejections that were right. Exported once from the comparison above (v1.4.0).

| column | meaning |
|---|---|
| `row_id` | the entry in the published 2009 list |
| `source_page` | the scanned column image |
| `class` | the model's error class this error belongs to |
| `field` | `Headword` or `Sub-entries` |
| `outcome` | `missed`, or `found_rejected_round1` (proposed by the model, rejected in round 1, but right) |
| `before` | the text after the model's pass (empty for a skipped headword) |
| `after` | the text now in the list (empty for a removed fragment) |
| `found_by` | `crosscheck` (found through `gheyret_crosscheck.tsv`) or `manual_audit` |
| `gemini_flagged` | `yes` if the model had flagged this cell, with a different fix |

To reproduce the recall table:

```python
import csv
from collections import Counter

def rows(name):
    return csv.DictReader(open(name, encoding="utf-8"),
                          delimiter="\t", quoting=csv.QUOTE_NONE)

found, missed = Counter(), Counter()
for r in rows("gemini_audit.tsv"):
    if (r["dictionary"] == "imla_lughiti_2009" and r["finder"] == "gemini"
            and r["decision"] == "accept"):
        found[r["issue"]] += 1
for r in rows("gemini_recall.tsv"):
    if r["outcome"] == "missed":
        missed[r["class"]] += 1
    else:                                # found_rejected_round1
        found[r["class"]] += 1
for c in ("split_parenthetical", "wrong_characters", "missing_headword"):
    f, m = found[c], missed[c]
    print(c, f, m, f"{100 * f / (f + m):.1f}%")
```

## `print_errors.tsv`

Headwords and sub-entries that are misspelled in the printed book itself, not by OCR. Each was
confirmed against the scan during the audit. The published lists use
`correct_form`. 165 rows in the 2009 dictionary are sub-entries; the note
column says so.

| column | meaning |
|---|---|
| `dictionary` | work and volume |
| `row_id` | the entry in the published list |
| `printed_form` | the headword as printed |
| `correct_form` | the corrected form, as published |
| `source_page` | the scanned column image |
| `note` | reviewer's note, where one was made |

These 238 rows are in the 2009 dictionary (190), the 1990s dictionary (43),
2011 volume 1 (1), and 2011 volume 2 (4). The 1990s rows are in volume 1 (23),
volume 3 (4), volume 4 (5), volume 5 (2), and volume 6 (9). 1990s volume 2
has none.

Notes that name anatilim refer to the Chinese–Uyghur dictionary [xhacker/chinese-uyghur](https://github.com/xhacker/chinese-uyghur).

Most of the 2009 rows were found through the cross-check described below.

## `gheyret_crosscheck.tsv`

The 2009 imla dictionary has also been digitized independently by Gheyret
([gheyret/imlalughet](https://github.com/gheyret/imlalughet), MIT). Our list
was compared with his entry by entry: 1,357 of the 80,864 entries in the
dictionary (534 headwords, 823 sub-entries; 1.7%) are spelled differently.
Every difference was checked against the scan, and the scan decided.
His list served as a pointer to places worth checking, not as a source: no
spelling was taken from it without the scan confirming it. His spellings
appear here only as comparison values.

The comparison was made on 2026-10-25 and applied on 2026-10-29 (v1.3.4).
`row_id`, `source_page` and `status_v1_at_check` describe the list as it stood
then; `published_form` is the spelling in the current list.

**Revised once, in v1.4.0.** The full manual audit of the 2009 list, finished
in November 2026, re-read every entry against the scan and overturned ten of
the original resolutions. Each of those rows ends its `note` with "Resolution
changed from … in v1.4.0"; the list is in `CHANGELOG.md`. The file will change
again only if a later audit round finds another error in it.

| column               | meaning                                                      |
| -------------------- | ------------------------------------------------------------ |
| `row_id`             | the entry in the published 2009 list                         |
| `form`               | `headword` or `sub-entry`                                    |
| `status_v1_at_check` | the entry's `status_v1` when the comparison was made         |
| `source_page`        | the scanned column image                                     |
| `extracted`          | our spelling before the check                                |
| `gheyret`            | the spelling in Gheyret's list, as he has it                 |
| `resolution`         | what the scan showed (codes below)                           |
| `published_form`     | the spelling the published list carries after the check      |
| `note`               | evidence: the scan reading, and the same word in the 2009, 2011 or 1990s lists (`D_…`, `D01-…`/`D02-…`, `D90-…` ids; `h` headword, `s` sub-entry, `d` in a definition) |

| code             | meaning                                                      | entries |
| ---------------- | ------------------------------------------------------------ | ------: |
| `ours_wrong`     | OCR misread the page; corrected (in two rows both spellings were wrong: `note` says so, `published_form` has the scan form) |     742 |
| `his_wrong`      | the scan supports our spelling; Gheyret's list has an error  |     315 |
| `print_error`    | the printed book is wrong; corrected and listed in `print_errors.tsv` |     162 |
| `his_normalized` | Gheyret follows a spelling rule or another dictionary; the print is kept |      92 |
| `variant`        | both spellings are headwords in the 2011 or 1990s dictionary |      20 |
| `era_form`       | a deliberate older spelling; 2011 differs ("2011 form: …" in `note`) |       9 |
| `misaligned`     | the comparison paired two different entries; nothing to fix  |      17 |

**What the comparison shows.**

- Each list caught errors in the other. 55% of the differences were our OCR
  errors and 23% were errors in Gheyret's list. Two independent digitizations
  checked against the scan beat either one alone.
- `verified` means checked against the scan, not error-free. 269 of the 742
  OCR errors were in rows already marked `verified`.
- The comparison finds only places where the two lists disagree. An error both
  digitizations share is invisible to it. The full manual audit of the 2009
  list (v1.4.0) covered those too.
- A comparison is only as good as its review. The manual audit found ten
  resolutions here that were wrong: two pairing errors, three rows coded the
  wrong way round, and five whose code did not fit the evidence.
- 121 differences (0.15% of all entries) are real spelling disagreements, not
  errors. They are documented rather than forced into one form: the print is
  kept, and the other form is in `note` so that
  [uyghur-normalizer](https://github.com/UyghurReferenceTexts/uyghur-normalizer)
  can map it.

**This is not unique to Uyghur.** Every written language with a history of
spelling reform has the same categories:

| language     | two accepted spellings | kind                                                      | closest code     |
| ------------ | ---------------------- | --------------------------------------------------------- | ---------------- |
| English      | colour / color         | regional standard (Webster's dictionaries, 1806 and 1828) | `variant`        |
| English (UK) | judgement / judgment   | both accepted in one country                              | `variant`        |
| English      | connexion / connection | older spelling, now dropped                               | `era_form`       |
| German       | daß / dass             | 1996 reform; the old form was correct before              | `era_form`       |
| French       | événement / évènement  | the 1990 revision allowed the second                      | `his_normalized` |
| Dutch        | pannekoek / pannenkoek | 1995 reform                                               | `era_form`       |

## This is a snapshot

`row_id` and `image` refer to the lists as they stood at audit time. Rows the
audit later removed, or that were later excluded as Chinese transliterations,
are still listed here. All verdicts are from the first audit round
(`status_v1`). If a later round overturns any, this file will be regenerated
and the change recorded in `CHANGELOG.md`.

The scanned images themselves are not published; filenames are given so that
anyone with access to the printed volumes can find the column in question.

`gheyret_crosscheck.tsv` is not regenerated by any script. It was revised by
hand once, in v1.4.0 (see above).
