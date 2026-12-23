# Audit data

The raw data behind the OCR audit benchmark in the root README, the record
of the cross-check against an independent digitization of the 2009 dictionary,
and the spellings on which the 2009 and 2011 dictionaries disagree.
Every figure in those sections can be recomputed from these files.

| file | rows | contents |
|---|---:|---|
| `gemini_audit.tsv` | 16,149 | every correction proposed during the audit, with the native speaker's verdict |
| `print_errors.tsv` | 265 | misprints in the printed dictionaries themselves |
| `gheyret_crosscheck.tsv` | 1,357 | the 2009 dictionary compared with an independent digitization, each difference resolved against the scan |
| `gemini_recall.tsv` | 1,628 | 2009 dictionary: every error the model missed, for the recall figures |
| `gemini_recall_2011.tsv` | 693 | 2011 dictionary: every error the model missed, and the verdicts later overturned |
| `spelling_2009_vs_2011.tsv` | 218 | words the 2009 and 2011 dictionaries both print correctly, but spell differently |

`gemini_audit.tsv` and `print_errors.tsv` are generated from the dictionary
workbooks by `export_audit.py` and are not edited by hand.
`gheyret_crosscheck.tsv`, `gemini_recall.tsv`, `gemini_recall_2011.tsv` and
`spelling_2009_vs_2011.tsv` are exported by hand from review workbooks; no script regenerates them.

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

**In 2011 a `reject` can mean "already fixed".** 82 of the 83 rejected
`extra_row` rows, and most of the rejected `missing_headword` rows that are now
in the list, carry a note such as "manually fixed": the finding was right, but
the row had been repaired by hand before it was reviewed. See the root README.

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

## Recall: 2009 dictionary

The root README also gives the model's recall for the 2009 dictionary: of the
real errors on the page, how many it proposed. This needs the full set of
errors, which exists only for a dictionary audited by hand entry by entry:
the 2009 dictionary (v1.4.0) and, below, the 2011 dictionary (v1.5.0).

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

## Recall: 2011 dictionary

**How it was counted.** The same way as for 2009: the 2011 workbooks as the
model's audit left them (all accepted fixes applied, the state of releases
1.1.0 to 1.3.0) were compared with the workbooks after the manual audit,
headword by headword. Only headwords were in the model's scope, so inflected forms and
definitions are not counted.

- *Found:* accepted proposals, minus 29 whose text the manual audit overturned,
  plus rejected proposals whose exact form is now in the list (25 spelling, 50
  skipped headwords, 7 order).
- *Missed:* every other headword corrected after that point, and every row inserted whose text
  existed nowhere among the headwords. A headword the model flagged with a wrong
  fix counts as missed.
- *Left out:* misprints of the book; spacing, hyphen, homonym-number and encoding
  changes; cross-references the OCR had read but put in the definition; inserted
  homonyms of a headword already in the list (22); 94 inserted rows on scan
  columns for which the OCR had produced no rows at all; spelling slips in rows
  added during the audit itself; and hand corrections already in the starting
  workbooks that no proposal covers (147 spelling, 57 headwords, 13
  cross-references), since some were made before the model's pass and they cannot
  be told apart. Rows removed from the list are not scored either.

| class | found | missed | recall |
|---|---:|---:|---:|
| `missing_headword` | 991 | 57 | 94.6% |
| `truncated_arrow_equals` | 251 | 7 | 97.3% |
| `wrong_characters` | 1,602 | 518 | 75.6% |

### `gemini_recall_2011.tsv`

The columns of `gemini_recall.tsv`, with `dictionary` in front, and these
differences:

| column | meaning |
|---|---|
| `outcome` | also `accepted_overturned`: accepted in round 1, but the text is not what the finished list has. `before` and `after` are the model's `excel_text` and `image_text` |
| `found_by` | `comparison_2009` (found by comparing with the 2009 list) or `manual_audit` |

To reproduce the table:

```python
import csv
from collections import Counter

def rows(name):
    return csv.DictReader(open(name, encoding="utf-8"),
                          delimiter="\t", quoting=csv.QUOTE_NONE)

found, missed = Counter(), Counter()
for r in rows("gemini_audit.tsv"):
    if (r["dictionary"].startswith("izahliq_lughet_2011")
            and r["finder"] == "gemini" and r["decision"] == "accept"):
        found[r["issue"]] += 1
for r in rows("gemini_recall_2011.tsv"):
    if r["outcome"] == "missed":
        missed[r["class"]] += 1
    elif r["outcome"] == "found_rejected_round1":
        found[r["class"]] += 1
    else:                                # accepted_overturned
        found[r["class"]] -= 1
for c in ("missing_headword", "truncated_arrow_equals", "wrong_characters"):
    f, m = found[c], missed[c]
    print(c, f, m, f"{100 * f / (f + m):.1f}%")
```

## `print_errors.tsv`

Headwords and sub-entries, and in a few cases words inside a 2011 definition, that are misspelled in the printed book itself, not by OCR. Each was
confirmed against the scan during the audit. The published lists use
`correct_form`. 165 rows in the 2009 dictionary are sub-entries; the note
column says so. Rows whose note begins "error is in definition" concern the
definition text, which is not published.

| column | meaning |
|---|---|
| `dictionary` | work and volume |
| `row_id` | the entry in the published list |
| `printed_form` | the headword as printed |
| `correct_form` | the corrected form, as published |
| `source_page` | the scanned column image |
| `note` | reviewer's note, where one was made |

These 265 rows are in the 2009 dictionary (192), the 1990s dictionary (43),
2011 volume 1 (12), and 2011 volume 2 (18). The 1990s rows are in volume 1 (23),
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

**Revised in v1.4.0 and v1.4.1.** The full manual audit of the 2009 list,
finished in November 2026, re-read every entry against the scan and overturned
ten of the original resolutions. The comparison of the 2011 dictionary with
2009 (v1.4.1) overturned two more. Each of those rows ends its `note` with
"Resolution changed from … in v1.4.0" or "… in v1.4.1"; the list is in
`CHANGELOG.md`. The file changes only when a later audit finds another error
in it.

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
| `his_wrong`      | the scan supports our spelling; Gheyret's list has an error  |     313 |
| `print_error`    | the printed book is wrong; corrected and listed in `print_errors.tsv` |     164 |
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
  wrong way round, and five whose code did not fit the evidence. Comparing
  the 2011 dictionary found two more: a misprint the 2009 book repeats in two
  entries (ئاليومىن for ئاليۇمىن), first taken for an error in Gheyret's list.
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

## `spelling_2009_vs_2011.tsv`

The 2009 imla dictionary and the 2011 explanatory dictionary come from the same
standard, two years apart, yet they sometimes spell the same word differently.
During the audit of the 2011 dictionary, each 2011 headword was compared with
the same word in the fully audited 2009 list. This file lists the pairs where
**both books print their own form exactly as given here**: the difference is
in the books, not in our transcription.

These are not counted as misprints. A form goes to `print_errors.tsv` only when
the book contradicts itself (in its own definitions, sub-entries or other
headwords). Where two books disagree, either may be following a later decision,
a different editor, or an accepted variant, as with colour / color. Both lists
keep their printed form; this file records the disagreement so that no one has
to pick one silently.

| column | meaning |
|---|---|
| `row_id_2011`, `form_2011`, `source_page_2011` | the entry in the 2011 list, as printed |
| `row_id_2009`, `form_2009`, `source_page_2009` | the same word in the 2009 list, as printed |
| `difference` | what changes from the 2009 form to the 2011 form, e.g. `ۇ → و`, `ى dropped`, `two words in 2009, one in 2011` |
| `code` | `undecided`, or `variant` / `era_form` as in `gheyret_crosscheck.tsv` |
| `note` | evidence, where there is any beyond the two prints |

Forms are given without cross-references (`← …`), homonym numbers and the
2009 possessive in parentheses, and with spaces around hyphens.

**Most pairs are still `undecided` (213 of 218).** Deciding *why* two books
differ needs more evidence than the scan: the 2009 spelling rules, the 1990s
dictionary, usage elsewhere. Recording the pair comes first; the code is filled
in as that evidence is checked, and each change is listed in `CHANGELOG.md`.
Where the reviewer already prefers one form, the note names it and gives the
reason. This is an opinion about spelling, not a correction: both lists still
keep what their book prints.

The differences fall into a few recurring kinds (2011 form first): one word or two (قاپاقكاللا /
قاپاق كاللا), an extra ى in a consonant cluster (ئامپلىتۇدا / ئامپىلىتۇدا), و or
ۇ in a loanword (پىليونكا / پىليۇنكا), ى or ې in a loanword (تونىل / تونېل),
final ب or پ in an Arabic-origin word (بىتاب / بىتاپ). Where a kind recurs
across many words it is likely an editorial decision rather than chance, and a
rule for
[uyghur-normalizer](https://github.com/UyghurReferenceTexts/uyghur-normalizer)
rather than a word list.

The 9 `era_form` rows of `gheyret_crosscheck.tsv` are the same kind of
2009-versus-2011 difference, found earlier from the 2009 side.

## This is a snapshot

`row_id` and `image` refer to the lists as they stood at audit time. Rows the
audit later removed, or that were later excluded as Chinese transliterations,
are still listed here. All verdicts are from the first audit round
(`status_v1`). If a later round overturns any, this file will be regenerated
and the change recorded in `CHANGELOG.md`.

The scanned images themselves are not published; filenames are given so that
anyone with access to the printed volumes can find the column in question.

`gemini_recall.tsv` and `gemini_recall_2011.tsv` are fixed at v1.4.0 and v1.5.0.
`gheyret_crosscheck.tsv` is not regenerated by any script. It was revised by
hand in v1.4.0 and v1.4.1 (see above). `spelling_2009_vs_2011.tsv` will be
revised as its codes are decided.
