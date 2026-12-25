# Changelog

All notable changes to the published lists are recorded here.

Version numbers follow [semantic versioning](https://semver.org/), applied to
data instead of code:

* **MAJOR** — a breaking change to the schema: a renamed or removed column, a
changed `row_id` scheme, a reorganized directory, or anything else that breaks a
script written for the previous release.
* **MINOR** — new material or a completed body of work: a new dictionary, a
finished audit round, a new `status_vN` column, or a batch of restored entries.
* **PATCH** — corrections within the existing schema: OCR fixes, entries that
change from `unverified` to `verified`, and removed duplicates.

`row_id` values are permanent. A corrected entry keeps its id; only its `entry`
or `status_vN` changes. Ids are never reused. If an id disappears, its row was deleted
or merged with another row that has the same written form; it was not renumbered.

## [Unreleased]

## [1.8.0] — 2026-12-25

9,945 OCR error pairs, 38 entries corrected, 6 duplicate rows removed.

### Added
- `audit/ocr_error_pairs.tsv` — 9,945 OCR errors from the 2009, 2011 and 1990s dictionaries, each with the form the OCR read and the form the book prints. 5,507 were found by the model and accepted by a native speaker; 4,438 were found later, by hand or in further checks against the scans. The columns are described in `audit/README.md`.
- `audit/print_errors.tsv` — 8 more misprints, found while the pairs were checked: five in the 1990s dictionary (D90-1-04037, D90-4-03383, D90-4-05641, D90-5-08967, D90-6-03533) and three sub-entries of the 2009 dictionary (D_00958, D_01642, D_24922). 313 rows in all.

### Changed
- `izahliq_lughet_2011_v1` — 32 entries had a stretching line (`ـ`) where the book prints a hyphen: `ئاغا ـ ئىنى` is now `ئاغا - ئىنى`. With their variants, 33 rows changed.
- `izahliq_lughet_1990s` — 5 rows corrected:
  - D90-1-04911 `بالا ـ قازا` → `بالا-قازا`, and its inflected form
  - D90-2-01499 `تەسبى تارتماق` → `تەسۋى تارتماق`
  - D90-4-05641-v1 `سىلتسىي` → `سىلىتسىي` (misprint in the book)
  - D90-5-08967-v1 `سىتىمۇلىن` → `ستىمۇلىن` (misprint in the book)
- `excluded/excluded_wordlist.tsv` — D90-1-09742-v1 `كوادرات` → `كۋادرات`.
- `audit/gheyret_crosscheck.tsv` — the sub-entry ئاليۇمىن قەغەز (D_01642) changed from `ours_wrong` to `print_error`: the book has the same misprint there as in its headword.
- The README files, `CITATION.cff` and `.zenodo.json` now say that all four lists are fully verified, and how each one was checked.

### Removed
- 6 rows whose corrected form was already in the same list: five variants in `izahliq_lughet_2011_v1` (D01-00988-v1, D01-01174-v1, D01-08069-v1, D01-18175-v1, D01-18594-v1) and one in `izahliq_lughet_1990s_v6` (D90-6-06497-v1, `ئېبرېي تىلى`, a misreading of `ئىبرېي تىلى`).

## [1.7.0] — 2026-12-25

A fourth dictionary: 5,035 dialect headwords with their locations.

### Added
- `data/diyalekt_lughiti_2007/` — the headword list of *Hazirqi zaman Uyghur tilining diyalékt we shéwiliri lughiti* (2007): 5,035 headwords and 270 variants. 1,677 of its headword forms are in none of the other lists. A new column, `location`, gives the places the book names for each word. Homonyms have their own rows in this list. It records regional forms and is not a spelling reference.
- `excluded/excluded_wordlist.tsv` — 40 rows from 38 rejected entries of the dialect dictionary; 1,161 rows in all.

### Changed
- The README files, `CITATION.cff` and `.zenodo.json` now describe four dictionaries.

The lists of the other three dictionaries have not changed.

## [1.6.0] — 2026-12-25

924 entries corrected, 442 headwords added, 80 removed, 47,026 newly verified.

The manual audit of the six 1990s volumes is finished, and with it the whole
first audit round. A native speaker has now checked every entry of all three
dictionaries against the scans, and every published form is marked `verified`.

The changes have several sources:

- **Checked against the scans.** Every bold headword and sub-entry in the scans
  was compared with the list. Misread words were corrected, and skipped entries
  were added.
- **Missing and damaged pages.** Volumes 1–5 had pages that were missing from the
  scans or damaged. New scans of these pages have been found, and 381 rows from
  them have been added. No missing page is known any more.
- **Hyphens.** Hyphenated words in the 1990s volumes are now written without
  spaces around the hyphen (`ئاپاق-چاپاق`, not `ئاپاق - چاپاق`). This explains
  a large share of the corrected entries, mostly in volume 1.
- **Restored ids.** In 1.5.0, 23 sub-entries of the 1990s volumes lost their
  original ids, because the same phrase also appeared after an arrow in another
  entry and that copy was kept. The original ids are back, for example
  `D90-1-00805` instead of `D90-1-00803-v1`.

### Changed
- `izahliq_lughet_1990s_v1` — 243 entries corrected, 73 headwords added, 22 removed, 23 sub-entries added, 7 sub-entries removed, 8,116 newly verified.
- `izahliq_lughet_1990s_v2` — 117 entries corrected, 128 headwords added, 11 removed, 18 sub-entries added, 8 sub-entries removed, 7,481 newly verified.
- `izahliq_lughet_1990s_v3` — 148 entries corrected, 79 headwords added, 10 removed, 16 sub-entries added, 5 sub-entries removed, 7,435 newly verified.
- `izahliq_lughet_1990s_v4` — 144 entries corrected, 116 headwords added, 15 removed, 102 sub-entries added, 4 sub-entries removed, 8,448 newly verified.
- `izahliq_lughet_1990s_v5` — 131 entries corrected, 38 headwords added, 14 removed, 57 sub-entries added, 3 sub-entries removed, 8,201 newly verified.
- `izahliq_lughet_1990s_v6` — 141 entries corrected, 8 headwords added, 8 removed, 31 sub-entries added, 2 sub-entries removed, 7,345 newly verified.

### Corrected by hand
These figures count rows in the source workbooks, headwords and sub-entries
together.

- `izahliq_lughet_1990s_v1` — 86 misspellings corrected; 160 changes of spacing, hyphens or other formatting; 85 rows added, 68 of them from new page scans; 7 rows removed.
- `izahliq_lughet_1990s_v2` — 93 misspellings corrected; 30 formatting changes; 127 rows added, 67 of them from new page scans; 7 rows removed.
- `izahliq_lughet_1990s_v3` — 108 misspellings corrected; 54 formatting changes; 79 rows added, 22 of them from new page scans; 3 rows removed.
- `izahliq_lughet_1990s_v4` — 146 misspellings corrected; 18 formatting changes; 207 rows added, 179 of them from new page scans; 4 rows removed.
- `izahliq_lughet_1990s_v5` — 83 misspellings corrected; 70 formatting changes; 85 rows added, 45 of them from new page scans; 6 rows removed.
- `izahliq_lughet_1990s_v6` — 113 misspellings corrected; 31 formatting changes; 29 rows added; 6 rows removed.

### Added
- `audit/gemini_recall_1990s.tsv` — the errors that the model missed in the 1990s volumes, and the round-1 verdicts that were overturned (877 rows). The model found 77.8% of the real spelling errors (1,857 of 2,387), 86.7% of the skipped headwords and all of the cut-off cross-references. The method and the exclusions are described in `audit/README.md`.

### Changed (audit data and documentation)
- `audit/print_errors.tsv` — 40 misprints of the 1990s dictionary added; 305 rows in all.
- `excluded/excluded_wordlist.tsv` — 1,121 rows (was 1,113). Three entries from the new pages were rejected (`D90-1-10143` بوتۇڭ, `D90-1-10154` بوجاڭ and `D90-5-10048` مەنپەر); the same words had already been rejected in the 2009 and 2011 dictionaries. The other new rows belong to entries that had been rejected earlier.
- The text of all README files and of this changelog has been revised to make it clearer and to correct language mistakes. One statement in the benchmark section was wrong and has been corrected: not every wrong proposal was labelled "high" by the model; 12 of them were labelled "medium" or "low".
- `README.md` — a Hugging Face badge has been added, and the note about missing pages has been updated.

## [1.5.0] — 2026-12-23

626 entries corrected, 259 headwords added, 59 removed, 29,318 newly verified.

The manual audit of the 2011 explanatory dictionary is finished: a native
speaker has checked every entry of both volumes against the scans. Together with
the 2009 imla list (1.4.0), two of the three dictionaries are now fully verified.
That is 67.5% of all published forms.

Some of the changes counted below do not come from new readings of the scans, but
from three improvements in how the lists are built:

- Some forms still ended in a homonym numeral (I, II, III). These numerals are no
  longer published as part of the word.
- A sub-entry printed with a cross-reference (`A ← B`) is now published as two
  rows: the phrase `A`, and a `-v1` row for `B`. Headwords were already published
  this way. Until now, the arrow was published as part of the phrase.
- The 2009 dictionary sometimes prints several possessive forms in one pair of
  parentheses. Each form now has its own row (`-i1`, `-i2`, `-i3`); before, one row
  held all of them.

### Changed
- `imla_lughiti_2009` — 43 entries corrected, 85 headwords added, 1 removed.
- `izahliq_lughet_1990s_v1` — 35 entries corrected, 28 sub-entries added, 4 sub-entries removed, 2 newly verified.
- `izahliq_lughet_1990s_v2` — 31 entries corrected, 27 sub-entries added, 7 sub-entries removed, 3 newly verified.
- `izahliq_lughet_1990s_v3` — 40 entries corrected, 4 removed, 35 sub-entries added, 4 sub-entries removed, 1 newly verified.
- `izahliq_lughet_1990s_v4` — 71 entries corrected, 6 removed, 59 sub-entries added, 4 sub-entries removed, 6 newly verified.
- `izahliq_lughet_1990s_v5` — 54 entries corrected, 8 removed, 30 sub-entries added, 3 sub-entries removed.
- `izahliq_lughet_1990s_v6` — 24 entries corrected, 1 removed, 20 sub-entries added, 1 sub-entry removed.
- `izahliq_lughet_2011_v1` — 183 entries corrected, 101 headwords added, 27 removed, 14,476 newly verified.
- `izahliq_lughet_2011_v2` — 145 entries corrected, 73 headwords added, 12 removed, 14,830 newly verified.

### Corrected by hand
* `izahliq_lughet_2011_v1` — 227 OCR misspellings corrected by hand (224 headwords, 3 inflected forms); 2 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 74 headword rows inserted; 7 entries removed; 15,299 entries newly verified.
* `izahliq_lughet_2011_v2` — 154 OCR misspellings corrected by hand (all headwords); 55 headword rows inserted; 1 entry removed; 15,209 entries newly verified.

### Added
- `audit/gemini_recall_2011.tsv` — the errors that the model missed in the 2011 dictionary, and the round-1 verdicts that were overturned (693 rows). They could be counted because every entry has now been checked by hand. The model found 75.6% of the real spelling errors (1,602 of 2,120), 94.6% of the skipped headwords and 97.3% of the cut-off cross-references. The method, the exclusions and the code to reproduce the figures are in `audit/README.md`.

### Changed (audit data)
- `audit/print_errors.tsv` — 23 misprints in the 2011 dictionary were added (9 in volume 1, 14 in volume 2), which makes 265 rows in all. Three of the new rows concern a word inside a definition, as their notes say.
- `audit/spelling_2009_vs_2011.tsv` — now 218 pairs. Four pairs were removed (`D02-06710`, `D02-11504`, `D02-14676` and `D02-14899`): a second look at the scan showed that the 2011 dictionary prints them as one word, just as the 2009 dictionary does. Two pairs were added: `D02-06543` (لۇڭيەن / لوڭيەن) and `D02-12474` (ئۇچقورۇل / ئۇچقۇرۇل). Another 20 pairs were added because their 2011 form was corrected, or their row was added, after the first comparison. Four of these 20 are coded `variant`; for the other 16, the note gives the preferred form and the reason.
- `README.md` — the benchmark section now explains why so few `extra_row` (2%) and `wrong_order` (0%) findings were accepted in 2011. Most of these findings were right, but they were recorded as `reject` because the row had already been repaired by hand. The earlier conclusion that these two classes behave differently in 2011 and in the 1990s was therefore wrong and has been withdrawn. The verdicts themselves are unchanged.
- `excluded/excluded_wordlist.tsv` — 1,113 rows (was 1,105). No new entry was rejected. The difference comes from the three improvements described above and from corrected rows.

## [1.4.1] — 2026-12-05

226 entries corrected, 40 headwords added, 6 removed, 2,274 newly verified.

The manual audit of the 2011 explanatory dictionary has begun. In a first pass,
every headword of both volumes was compared with the same word in the fully
audited 2009 list. Where they differed, the scan decided: OCR errors in the
2011 list were corrected, and misprints in the 2011 book are listed in
`audit/print_errors.tsv`. Where both books print their own form correctly, both
are kept as printed and the pair is recorded.

### Changed
- `imla_lughiti_2009` — 2 entries corrected, 1 sub-entry removed.
- `izahliq_lughet_2011_v1` — 119 entries corrected, 35 headwords added, 4 removed, 1,527 newly verified.
- `izahliq_lughet_2011_v2` — 105 entries corrected, 5 headwords added, 2 removed, 747 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 1 OCR misspelling corrected by hand (a sub-entry); 2 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 1 entry removed.

### Added

- `audit/spelling_2009_vs_2011.tsv` — 200 words that the 2009 and 2011 dictionaries both print correctly but spell differently (in 184 pairs both forms match their scans, 15 pairs differ only in spacing or a hyphen, such as قاپاقنوچى / قاپاق نوچى, and 1 pair is pending). They are not counted as misprints, because a form is a misprint only when the book contradicts itself. Most are coded `undecided` for now; see `audit/README.md`.

### Changed (audit data)

- `audit/gheyret_crosscheck.tsv` — `D_01642` and `D_15935` changed from his_wrong to print_error: the 2009 dictionary prints ئاليومىن, but its own sub-entry has ئاليۇمىن قەغەز. This was found through the comparison with 2011. The note on `D_26974` now records the 2011 entry `D02-18856`. Totals: 742 ours_wrong, 313 his_wrong, 164 print_error, 92 his_normalized, 20 variant, 9 era_form, 17 misaligned.
- `audit/print_errors.tsv` — 2009: `D_01642` and `D_15935` added. 2011 v1: `D01-00297` removed (2011 prints ئاچبىقىن correctly; the misprint is 2009's, already listed under `D_00302`), and `D01-00633`, `D01-20616`, `D01-21213` added.

## [1.4.0] — 2026-11-28

136 entries corrected, 20 headwords added, 3 removed, 33,988 newly verified.

The manual audit of the 2009 imla dictionary was completed on November 28, 2026.
Every headword and sub-entry has been checked against the scanned page, and every
2009 entry is now marked `verified`. This finishes round 1 for the 2009 list; work
on the 1990s and 2011 lists continues. The audit also found OCR errors that our
extraction and Gheyret's independent digitization had in common. The cross-check
in 1.3.4 could not find these.

### Changed
- `imla_lughiti_2009` — 134 entries corrected, 20 headwords added, 3 removed, 19 sub-entries added, 55 sub-entries removed, 33,880 newly verified.
- `izahliq_lughet_1990s_v3` — 1 newly verified.
- `izahliq_lughet_1990s_v5` — 2 newly verified.
- `izahliq_lughet_1990s_v6` — 13 newly verified.
- `izahliq_lughet_2011_v1` — 32 newly verified.
- `izahliq_lughet_2011_v2` — 2 entries corrected, 60 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 40 OCR misspellings corrected by hand (15 headwords, 25 sub-entries); 16 headword rows inserted; 43 sub-entries moved out of a sub-entry cell (mostly into their own headword rows); 15 entries removed; 6 sub-entries added; 1 part-of-speech label changed; 16,648 headwords and 17,255 sub-entries newly verified.

### Added
- `audit/gemini_recall.tsv` — every error that the model missed in the 2009 dictionary (1,628 rows). They could be counted because every entry has now been checked by hand. The benchmark section of the README has a new recall table: the model found 61.4% of the real spelling errors (2,470 of 4,021), 95.3% of the text in the wrong column and 58.0% of the skipped headwords. The method, the exclusions and the code to reproduce the figures are in `audit/README.md`.
- `audit/gheyret_crosscheck.tsv` — the 2009 list cross-checked against Gheyret's independent digitization ([gheyret/imlalughet](https://github.com/gheyret/imlalughet)): 1,357 differences, each resolved against the scan. 743 OCR errors corrected (269 in rows already marked verified), 162 misprints corrected, 320 errors in the other list, 117 genuine variants kept as printed, and 15 cases where the comparison had paired two different entries. Ten of these resolutions were revised in 1.4.0.

### Changed (audit data)
- `audit/gheyret_crosscheck.tsv` — revised after the full audit. Ten resolutions changed: `D_11468` and `D_19202` his_wrong → his_normalized; `D_23197` print_error → variant (both forms are printed headwords); `D_26974` ours_wrong → era_form; `D_25748` ours_wrong → print_error; `D_20862` and `D_28918` ours_wrong → misaligned; `D_22124`, `D_33321` and `D_18615` his_wrong → ours_wrong. Totals are now 742 ours_wrong, 315 his_wrong, 162 print_error, 92 his_normalized, 20 variant, 9 era_form, 17 misaligned. `published_form` follows the audited list, and a working note published by mistake on `D_29112` was removed.
- `audit/print_errors.tsv` — 2009 dictionary: 14 misprints added (13 found by the manual audit, plus `D_25748` from the revised cross-check); `D_23197` removed. References to internal worksheet rows were removed from the notes.

## [1.3.4] — 2026-10-30

881 entries corrected, 18 headwords added, 23 removed, 178 newly verified.

### Changed
- `imla_lughiti_2009` — 877 entries corrected, 18 headwords added, 23 removed, 1 sub-entry added, 2 sub-entries removed, 108 newly verified.
- `izahliq_lughet_1990s_v1` — 1 newly verified.
- `izahliq_lughet_1990s_v2` — 2 newly verified.
- `izahliq_lughet_1990s_v3` — 2 newly verified.
- `izahliq_lughet_1990s_v4` — 5 newly verified.
- `izahliq_lughet_1990s_v5` — 4 newly verified.
- `izahliq_lughet_1990s_v6` — 1 entry corrected, 7 newly verified.
- `izahliq_lughet_2011_v1` — 1 entry corrected, 18 newly verified.
- `izahliq_lughet_2011_v2` — 2 entries corrected, 31 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 752 OCR misspellings corrected by hand (319 headwords, 433 sub-entries); 157 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 19 formatting-only changes; 23 headwords and 87 sub-entries newly verified.

## [1.3.3] — 2026-10-25

327 entries corrected, 23 headwords added, 6 removed, 13,004 newly verified.

The manual audit of the 2009 imla dictionary now reaches `D_18079` سۇلۇ (سۇلۇيۇم، سۇلۇيۇڭ، سۇلۇسى) (source column 389_col3.png). In 1.3.2 it had reached `D_10053` تۈرمەللەن _ (source column 219_col2).

### Changed
- `imla_lughiti_2009` — 326 entries corrected, 23 headwords added, 6 removed, 9 sub-entries added, 46 sub-entries removed, 12,989 newly verified.
- `izahliq_lughet_1990s_v4` — 1 entry corrected, 8 newly verified.
- `izahliq_lughet_2011_v1` — 6 newly verified.
- `izahliq_lughet_2011_v2` — 1 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 260 OCR misspellings corrected by hand (106 headwords, 154 sub-entries); 20 headword rows inserted; 17 sub-entries moved out of a sub-entry cell (mostly into their own headword rows); 30 entries removed; 1 sub-entry added; 3 part-of-speech labels changed; 6,917 headwords and 6,158 sub-entries newly verified.

## [1.3.2] — 2026-10-20

175 entries corrected, 11 headwords added, 10 removed, 8,636 newly verified.

The manual audit of the 2009 imla dictionary now reaches `D_10053` تۈرمەللەن _ (source column 219_col2). In 1.3.1 it had reached `D_05539` پارتاڭچى (source column 119_col3).

### Changed
- `imla_lughiti_2009` — 168 entries corrected, 10 headwords added, 2 removed, 8 sub-entries added, 15 sub-entries removed, 8,369 newly verified.
- `izahliq_lughet_1990s_v1` — 1 removed, 16 newly verified.
- `izahliq_lughet_1990s_v2` — 1 entry corrected, 1 removed, 1 newly verified.
- `izahliq_lughet_1990s_v3` — 2 entries corrected, 4 removed, 60 newly verified.
- `izahliq_lughet_1990s_v4` — 1 entry corrected, 1 removed, 23 newly verified.
- `izahliq_lughet_1990s_v5` — 1 headword added, 1 removed, 80 newly verified.
- `izahliq_lughet_1990s_v6` — 11 newly verified.
- `izahliq_lughet_2011_v1` — 2 entries corrected, 57 newly verified.
- `izahliq_lughet_2011_v2` — 1 entry corrected, 19 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 160 OCR misspellings corrected by hand (43 headwords, 117 sub-entries); 7 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 5 headword rows inserted; 16 sub-entries moved out of a sub-entry cell (mostly into their own headword rows); 1 entry removed; 6 sub-entries added; 4,040 headwords and 4,347 sub-entries newly verified.

## [1.3.1] — 2026-10-16

499 entries corrected, 26 headwords added, 15 removed, 7,178 newly verified.

### Changed
- `imla_lughiti_2009` — 473 entries corrected, 26 headwords added, 13 removed, 10 sub-entries added, 24 sub-entries removed, 7,159 newly verified.
- `izahliq_lughet_1990s_v1` — 19 newly verified.
- `izahliq_lughet_2011_v2` — 26 entries corrected, 2 removed.

## [1.3.0] — 2026-10-13

### Added

* `audit/gemini_audit.tsv` — the full record behind the OCR audit benchmark:
every correction proposed during the audits of all three dictionaries (16,149
rows), with the native speaker's verdict, the model's explanation and
confidence, and who proposed it. Filtering to Gemini's accepted and rejected
proposals reproduces the benchmark figures in the README (15,934 proposals,
9,560 accepted).
* `audit/print_errors.tsv` — 48 misprints in the printed books (3 in the 2009
dictionary, 42 in the 1990s volumes 1 and 3–6, and 3 in 2011 volume 2), each
with the printed form, the corrected form used in the lists, and the scanned
column.
* `export_audit.py`, which generates both files from the dictionary workbooks.

## [1.2.0] — 2026-10-12

The published lists now include the results of the first full headword audit of the six 1990s volumes. Corrected entries kept their original row ids, and rows inserted during the audit have new ids. Compared with 1.1.0, those volumes gained 1,829 headwords and lost 339, and 1,719 existing entries had their spelling corrected. Sub-entries went from 4,833 to 4,829. The 2009 imla lists are unchanged. In the 2011 lists, three volume-2 headwords were marked verified. Volume 1 corrected `D01-11385` from جاك Ⅰ to جاك, and the duplicate headword `D01-11386` collapsed into it.

Of the published headwords, 25,211 of 131,707 (19.1%) are now verified. The 7,506 newly verified rows in the volume lines below already existed in 1.1.0 and are now marked verified; that figure counts sub-entries as well as headwords. Headwords added by the audit and already marked verified are included in the 25,211, not in the 7,506.

The exclusion list went from 1,101 rows to 1,099 (982 rejected entries, 138 kept). `D90-2-03080` تۇخاۋ-لېيشېن is a new rejection. Three further rows are variant forms of entries that were already rejected. جا and پاڭ, with their sub-entries, were kept and are back in the published lists. `D90-3-08063` (شۇ ← شۇ خانلىقى) no longer has its own row: the written form شۇ already has a row, the verified headword `D90-3-08041`, so the two were merged into one line.

### Added

* OCR audit benchmark for the 1990s dictionary: 7,694 machine-proposed
corrections verified by a native speaker across all six volumes (3,673
accepted, 47.7%). The README benchmark section now covers all three
dictionaries, with a per-volume summary, the four edit patterns behind most
false corrections, and a side-by-side comparison of vowel substitutions in the
1990s and 2011 dictionaries.

### Changed

* `izahliq_lughet_1990s_v1` — 232 entries corrected, 301 headwords added, 51 removed, 13 sub-entries added, 4 sub-entries removed, 1,294 newly verified.
* `izahliq_lughet_1990s_v2` — 273 entries corrected, 322 headwords added, 47 removed, 3 sub-entries added, 4 sub-entries removed, 1,158 newly verified.
* `izahliq_lughet_1990s_v3` — 292 entries corrected, 309 headwords added, 58 removed, 1 sub-entry removed, 1,405 newly verified.
* `izahliq_lughet_1990s_v4` — 370 entries corrected, 326 headwords added, 96 removed, 3 sub-entries removed, 1,325 newly verified.
* `izahliq_lughet_1990s_v5` — 255 entries corrected, 305 headwords added, 47 removed, 8 sub-entries removed, 1,233 newly verified.
* `izahliq_lughet_1990s_v6` — 297 entries corrected, 266 headwords added, 40 removed, 1 sub-entry added, 1 sub-entry removed, 1,088 newly verified.
* `izahliq_lughet_2011_v1` — 1 entry corrected, 1 removed.
* `izahliq_lughet_2011_v2` — 3 headwords newly verified.

## [1.1.0] — 2026-09-25

The published lists now include the results of the first audit pass of the 2011 dictionary. Corrected headwords kept their original row ids, and rows inserted during the audit have new ids. The correction counts below are the changes that the round-1 benchmark recorded as written to the source workbooks.

Across both volumes, 4,195 proposals were checked against the scanned page and 2,815 were accepted. These changes were made in the dictionaries: 1,866 headwords corrected in place, 941 new headword rows inserted, and 2 spurious rows deleted. Another 5 accepted proposals had already been fixed by hand, 1 entry whose proposal was rejected was corrected by hand in another way, and 1 accepted proposal was not applied because the row was no longer on the sheet.

The exclusion list grew from 1,082 rows to 1,101 (986 rejected entries, 133 kept). The new rejections outside the 2011 audit are in the 2009 imla list and 1990s volume 2. The other 1990s volumes are unchanged from 1.0.0.

In the 2009 imla list, 4,045 headwords and 8,074 sub-entries were marked verified. Of the published headwords, 16,561 of 130,218 (12.7%) are now verified.

### Added

* OCR audit benchmark for the 2011 dictionary: 4,195 machine-proposed
corrections verified by a native speaker across both volumes (2,815 accepted,
67.1%), with accept rates by error type, a vol 1 / vol 2 replication check,
and a direction-by-direction analysis of vowel substitutions. The README
benchmark section now covers both the 2009 and 2011 dictionaries.

### Changed

* `imla_lughiti_2009` — 4 headwords and 2 sub-entries removed as Chinese transliterations; 4,045 headwords and 8,074 sub-entries newly verified.
* `izahliq_lughet_1990s_v2` — 4 headwords and 2 sub-entries removed as Chinese transliterations.
* `izahliq_lughet_2011_v1` — 2,194 proposals audited, 1,397 accepted. Written to the sheet: 906 headwords corrected in place, 487 new headword rows inserted, 2 spurious rows deleted. Two further proposals had already been fixed by hand, and one entry whose proposal was rejected was corrected by hand in another way.
* `izahliq_lughet_2011_v2` — 2,001 proposals audited, 1,418 accepted. Written to the sheet: 960 headwords corrected in place, 454 new headword rows inserted. Three further proposals had already been fixed by hand, and one accepted proposal was not applied because its row no longer existed. The last 4 open findings were rejected, so the review of volume 2 is complete.

## [1.0.0] — 2026-09-14

First public release.

### Added

* 129,124 written forms and 48,249 sub-entry phrases from three dictionaries:

  * `imla_lughiti_2009` — 37,917 headwords, 43,414 sub-entries
  * `izahliq_lughet_1990s` — 52,313 headwords, 4,835 sub-entries (6 volumes)
  * `izahliq_lughet_2011` — 38,894 headwords (2 volumes)
* `status_v1` column recording the first audit round. 7,075 forms (5.5%)
verified against the original scans at time of release.
* `excluded/excluded_wordlist.tsv` — 1,082 rows removed as Chinese
transliterations (975 entries rejected, out of 1,108 reviewed in two rounds),
published in full with their row ids so that the decision can be reversed.
* OCR audit benchmark for the 2009 dictionary: 4,045 machine-proposed
corrections verified by a native speaker, with accept rates by error type.

### Known issues

* 94.5% of entries are `unverified` and carry a residual OCR error rate.
* Several source volumes were scanned from copies with missing pages; see the
table in `README.md`.
* Printing errors present in the source dictionaries are reproduced unless the
intended form is unambiguous.
* The exclusion list is incomplete for the 2009 imla dictionary, which has no
etymology column; entries there are found by cross-reference and during the
audit, so `excluded/` will grow in future releases.
