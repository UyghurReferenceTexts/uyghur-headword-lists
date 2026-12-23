# Changelog

All notable changes to the published lists are recorded here.

Versions follow [semantic versioning](https://semver.org/) applied to data
rather than code:

* **MAJOR** — a breaking change to the schema. A renamed or removed column, a
changed `row_id` scheme, a directory reorganization. Anything that breaks a
script written against the previous release.
* **MINOR** — new material or a completed body of work. A new dictionary added,
an audit round finished, a `status_vN` column appended, a batch of restored
entries.
* **PATCH** — corrections within the existing schema. OCR fixes, status flips
from `unverified` to `verified`, removed duplicates.

`row_id` values are permanent. A corrected entry keeps its id; only its `entry`
or `status_vN` changes. Ids are never reused, so an id that disappears means
that row was deleted, not renumbered.

## [Unreleased]

## [1.5.0] — 2026-12-23

626 entries corrected, 259 headwords added, 59 removed, 29,318 newly verified.

The manual audit of the 2011 explanatory dictionary is finished: a native
speaker has checked every entry of both volumes against the scans. With the
2009 imla list (1.4.0), two of the three works are now fully verified, and
67.5% of all published forms.

Part of the counts below comes from a clean-up of how the lists are built, not
from new readings of the scans:

- Homonym numerals left at the end of some forms are no longer published as
  part of the word.
- A sub-entry printed with a cross-reference (`A ← B`) is now the phrase `A`
  plus a `-v1` row for `B`, as headwords already were. Until now the arrow was
  published inside the phrase.
- Where the 2009 dictionary prints several possessive forms in one pair of
  parentheses, each form now has its own row (`-i1`, `-i2`, `-i3`) instead of one
  row holding all three.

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
- `audit/gemini_recall_2011.tsv` — the errors the model missed in the 2011 dictionary, now that every entry has been checked by hand (693 rows, including the round-1 verdicts that were overturned). The model found 75.6% of the real spelling errors (1,602 of 2,120), 94.6% of the skipped headwords and 97.3% of the cut-off cross-references. Method, exclusions and a reproduction snippet in `audit/README.md`.

### Changed (audit data)
- `audit/print_errors.tsv` — 23 misprints of the 2011 dictionary added (9 in volume 1, 14 in volume 2; 265 rows in all). Three of the new rows concern a word inside a definition, as their notes say.
- `audit/spelling_2009_vs_2011.tsv` — `D02-06710`, `D02-11504`, `D02-14676` and `D02-14899` removed: checked against the scan again, the 2011 dictionary prints them as one word, like the 2009 dictionary. `D02-06543` (لۇڭيەن / لوڭيەن) and `D02-12474` (ئۇچقورۇل / ئۇچقۇرۇل) added, and 20 more pairs that came to light because the 2011 form had been corrected, or its row added, after the first comparison. Four of the 20 are coded `variant`; for the other 16 the note gives the preferred form and the reason. 218 pairs.
- `README.md` — benchmark section: the low accept rates of `extra_row` (2%) and `wrong_order` (0%) in 2011 are now explained. Most of those findings were right but were recorded as `reject` because the row had already been repaired by hand; the earlier conclusion that these classes behave differently in 2011 and the 1990s is withdrawn. The verdicts themselves are unchanged.
- `excluded/excluded_wordlist.tsv` — 1,113 rows (was 1,105). No new entry was rejected; the difference comes from the build changes above and from corrected rows.

## [1.4.1] — 2026-12-05

226 entries corrected, 40 headwords added, 6 removed, 2,274 newly verified.

The manual audit of the 2011 explanatory dictionary has begun. As a first pass,
every 2011 headword was compared with the same word in the fully audited 2009
list, in both volumes. Where they differed, the scan decided: OCR errors in the
2011 list were corrected, and misprints of the 2011 book are listed in
`audit/print_errors.tsv`. Where both books print their own form correctly, both
are kept as printed and the pair is recorded.

### Changed
- `imla_lughiti_2009` — 2 entries corrected, 1 sub-entry removed.
- `izahliq_lughet_2011_v1` — 119 entries corrected, 35 headwords added, 4 removed, 1,527 newly verified.
- `izahliq_lughet_2011_v2` — 105 entries corrected, 5 headwords added, 2 removed, 747 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 1 OCR misspellings corrected by hand (a sub-entry); 2 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 1 entry removed.

### Added

- `audit/spelling_2009_vs_2011.tsv` — 200 words that the 2009 and 2011 dictionaries both print correctly but spell differently (184 found as both matching their scans, 15 that differ only in spacing or a hyphen, such as قاپاقنوچى / قاپاق نوچى, and 1 pending). Not counted as misprints: a form is a misprint only when the book contradicts itself. Most are coded `undecided` for now; see `audit/README.md`.

### Changed (audit data)

- `audit/gheyret_crosscheck.tsv` — `D_01642` and `D_15935` his_wrong → print_error: 2009 prints ئاليومىن, but its own sub-entry has ئاليۇمىن قەغەز. Found through the 2011 comparison. The note on `D_26974` now records the 2011 entry `D02-18856`. Totals: 742 ours_wrong, 313 his_wrong, 164 print_error, 92 his_normalized, 20 variant, 9 era_form, 17 misaligned.
- `audit/print_errors.tsv` — 2009: `D_01642` and `D_15935` added. 2011 v1: `D01-00297` removed (2011 prints ئاچبىقىن correctly; the misprint is 2009's, already listed under `D_00302`), and `D01-00633`, `D01-20616`, `D01-21213` added.

## [1.4.0] — 2026-11-28

136 entries corrected, 20 headwords added, 3 removed, 33,988 newly verified.

The manual audit of the 2009 imla dictionary is complete (November 28, 2026). Every headword and
sub-entry has been checked against the scanned page, and every 2009 entry is
now marked `verified`. This finishes round 1 for the 2009 list; the 1990s and
2011 lists continue. The audit also caught OCR errors that both our extraction
and Gheyret's independent digitization shared, which the 1.3.4 cross-check
could not see.

### Changed
- `imla_lughiti_2009` — 134 entries corrected, 20 headwords added, 3 removed, 19 sub-entries added, 55 sub-entries removed, 33,880 newly verified.
- `izahliq_lughet_1990s_v3` — 1 newly verified.
- `izahliq_lughet_1990s_v5` — 2 newly verified.
- `izahliq_lughet_1990s_v6` — 13 newly verified.
- `izahliq_lughet_2011_v1` — 32 newly verified.
- `izahliq_lughet_2011_v2` — 2 entries corrected, 60 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 40 OCR misspellings corrected by hand (15 headwords, 25 sub-entries); 16 headword rows inserted; 43 sub-entries moved out of a sub-entry cell (mostly into their own headword rows); 15 entries removed; 6 sub-entries added; 1 POS labels changed; 16,648 headwords and 17,255 sub-entries newly verified.

### Added
- `audit/gemini_recall.tsv` — every error the model missed in the 2009 dictionary (1,628 rows), now that every entry has been checked by hand. The README benchmark section gains a recall table: the model found 61.4% of the real spelling errors (2,470 of 4,021), 95.3% of the text in the wrong column and 58.0% of the skipped headwords. Method, exclusions and a reproduction snippet in `audit/README.md`.
- `audit/gheyret_crosscheck.tsv` — the 2009 list cross-checked against Gheyret's independent digitization ([gheyret/imlalughet](https://github.com/gheyret/imlalughet)): 1,357 differences, each resolved against the scan. 743 OCR errors corrected (269 in rows already marked verified), 162 misprints corrected, 320 errors in the other list, 117 genuine variants kept as printed, 15 alignment artefacts. Ten of these resolutions were revised in 1.4.0.

### Changed (audit data)
- `audit/gheyret_crosscheck.tsv` — revised after the full audit. Ten resolutions changed: `D_11468` and `D_19202` his_wrong → his_normalized; `D_23197` print_error → variant (both forms are printed headwords); `D_26974` ours_wrong → era_form; `D_25748` ours_wrong → print_error; `D_20862` and `D_28918` ours_wrong → misaligned; `D_22124`, `D_33321` and `D_18615` his_wrong → ours_wrong. Totals are now 742 ours_wrong, 315 his_wrong, 162 print_error, 92 his_normalized, 20 variant, 9 era_form, 17 misaligned. `published_form` follows the audited list, and a working note published by mistake on `D_29112` was removed.
- `audit/print_errors.tsv` — 2009 dictionary: 14 misprints added (13 found by the manual audit, plus `D_25748` from the revised cross-check); `D_23197` removed. References to internal worksheet rows were removed from the notes.

## [1.3.4] — 2026-10-30

881 entries corrected, 18 headwords added, 23 removed, 178 newly verified.

### Changed
- `imla_lughiti_2009` — 877 entries corrected, 18 headwords added, 23 removed, 1 sub-entries added, 2 sub-entries removed, 108 newly verified.
- `izahliq_lughet_1990s_v1` — 1 newly verified.
- `izahliq_lughet_1990s_v2` — 2 newly verified.
- `izahliq_lughet_1990s_v3` — 2 newly verified.
- `izahliq_lughet_1990s_v4` — 5 newly verified.
- `izahliq_lughet_1990s_v5` — 4 newly verified.
- `izahliq_lughet_1990s_v6` — 1 entries corrected, 7 newly verified.
- `izahliq_lughet_2011_v1` — 1 entries corrected, 18 newly verified.
- `izahliq_lughet_2011_v2` — 2 entries corrected, 31 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 752 OCR misspellings corrected by hand (319 headwords, 433 sub-entries); 157 misprints of the printed book corrected (listed in `audit/print_errors.tsv`); 19 formatting-only changes; 23 headwords and 87 sub-entries newly verified.

## [1.3.3] — 2026-10-25

327 entries corrected, 23 headwords added, 6 removed, 13,004 newly verified.

The manual audit of the 2009 imla dictionary now reaches `D_18079` سۇلۇ (سۇلۇيۇم، سۇلۇيۇڭ، سۇلۇسى) (source column 389_col3.png). In 1.3.2 it had reached `D_10053` تۈرمەللەن _ (source column 219_col2).

### Changed
- `imla_lughiti_2009` — 326 entries corrected, 23 headwords added, 6 removed, 9 sub-entries added, 46 sub-entries removed, 12,989 newly verified.
- `izahliq_lughet_1990s_v4` — 1 entries corrected, 8 newly verified.
- `izahliq_lughet_2011_v1` — 6 newly verified.
- `izahliq_lughet_2011_v2` — 1 newly verified.

### Corrected by hand
* `imla_lughiti_2009` — 260 OCR misspellings corrected by hand (106 headwords, 154 sub-entries); 20 headword rows inserted; 17 sub-entries moved out of a sub-entry cell (mostly into their own headword rows); 30 entries removed; 1 sub-entries added; 3 POS labels changed; 6,917 headwords and 6,158 sub-entries newly verified.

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

The first full headword audit of the six 1990s volumes is now in the published lists. Corrected entries kept their original row ids. Rows inserted during the audit are new ids. Compared with 1.1.0, those volumes gained 1,829 headwords and lost 339, and 1,719 existing entries had their spelling corrected. Sub-entries went from 4,833 to 4,829. The 2009 imla lists are unchanged. In the 2011 lists, three volume-2 headwords were marked verified. Volume 1 corrected `D01-11385` from جاك Ⅰ to جاك, and the duplicate headword `D01-11386` collapsed into it.

Of the published headwords, 25,211 of 131,707 (19.1%) are now verified. The 7,506 newly verified rows in the volume lines below already existed in 1.1.0 and flipped to verified; that figure counts sub-entries as well as headwords. Headwords added by the audit and already marked verified are included in the 25,211, not in the 7,506.

The exclusion list went from 1,101 rows to 1,099 (982 rejected entries, 138 kept). `D90-2-03080` تۇخاۋ-لېيشېن is a new rejection. Three further rows are variant forms of entries that were already rejected. جا and پاڭ, with their sub-entries, were kept and are back in the published lists. `D90-3-08063` (شۇ ← شۇ خانلىقى) no longer has its own row: the written form شۇ is the earlier verified headword `D90-3-08041`, so the duplicate was collapsed rather than deleted.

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

The first audit pass of the 2011 dictionary is now in the published lists. Corrected headwords kept their original row ids. Rows inserted during the audit are new ids. The correction counts below are what the round-1 benchmark recorded as written to the Dictionary sheets (`benchmark 2011` in volume 1, and Part 3 of `benchmark 2011 vol2`).

Across both volumes, 4,195 proposals were checked against the scanned page and 2,815 were accepted. Written to the dictionaries: 1,866 headwords corrected in place, 941 new headword rows inserted, and 2 spurious rows deleted. Another 5 accepted proposals had already been fixed by hand, 1 rejected proposal was hand-fixed differently, and 1 accepted proposal was not applied because the row was no longer on the sheet.

The exclusion list grew from 1,082 rows to 1,101 (986 rejected entries, 133 kept). The 2009 imla list and 1990s volume 2 account for the new rejections outside the 2011 audit. The other 1990s volumes are unchanged from 1.0.0.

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
* `izahliq_lughet_2011_v1` — 2,194 proposals audited, 1,397 accepted. Written to the sheet: 906 headwords corrected in place, 487 new headword rows inserted, 2 spurious rows deleted. Two further proposals had already been fixed by hand, and one rejected proposal was hand-fixed differently.
* `izahliq_lughet_2011_v2` — 2,001 proposals audited, 1,418 accepted. Written to the sheet: 960 headwords corrected in place, 454 new headword rows inserted. Three further proposals had already been fixed by hand, and one accepted proposal was not applied because the row was gone. The last 4 open findings were rejected, so the volume 2 queue is complete and nothing further was written.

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
transliterations (975 entries reviewed and rejected across two rounds, out of
1,108 reviewed), published in full with their row_ids so the decision is
reversible.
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

