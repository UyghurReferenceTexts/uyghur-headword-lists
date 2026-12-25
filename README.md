# Uyghur Headword Lists

Open, machine-readable headword lists extracted from four printed Uyghur
dictionaries, released as plain TSV under CC BY 4.0.

<!-- stats:headline -->
**137,643 written forms** and **48,539 sub-entry phrases**, each traceable to
the scanned column it came from.
<!-- stats:end -->

[![DOI](https://zenodo.org/badge/1369704181.svg)](https://doi.org/10.5281/zenodo.22747775)
[![SWH](https://archive.softwareheritage.org/badge/origin/https://github.com/UyghurReferenceTexts/uyghur-headword-lists/)](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/UyghurReferenceTexts/uyghur-headword-lists)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-dataset-FFD21E?logo=huggingface)](https://huggingface.co/datasets/UyghurReferenceTexts/uyghur-headword-lists)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--4633--0408-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0004-4633-0408)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

<p align="center">
  <img src="docs/images/bashsoz_reqemleshturush.png"
       alt="Workflow diagram, in Uyghur: three printed dictionaries are OCR'd into spreadsheets, a model flags likely errors against the scans, a native speaker checks each flag, and the corrected lists are published on GitHub."
       width="100%">
</p>

*How the lists are digitized.* The first three dictionaries (2009 imla; 1990s, six
volumes; 2011, two volumes) were converted to spreadsheets with Tesseract and
`gemini-3.1-flash-lite`. Then `gemini-3.1-pro-preview` compared each spreadsheet
with the scanned pages and flagged likely errors. A native speaker checked every
flag against the scan, and the headword lists were built and published here.
After that, every entry was checked by hand against the scan. This work is now
finished for all three dictionaries: the 2009 imla list in v1.4.0, both volumes
of the 2011 list in v1.5.0, and all six volumes of the 1990s list in v1.6.0.
The 2007 dialect dictionary was added in v1.7.0.

All four dictionaries are now fully verified against the scans. In the 2009, 2011
and 1990s lists, a native speaker checked every entry. In the 2007 dialect list,
Claude compared every headword with the page images. A native speaker decided the
doubtful readings and checked 759 entries by hand, finding one error, which was
corrected.

\* **Human-in-the-Loop Verified:** The `status_v1` column shows, for every entry, whether it has been verified against the original scan. *Audit rounds* explains what this means for each dictionary.

---

## Why this exists

The Uyghur language is targeted for systematic eradication within its homeland of East Turkistan (شەرقىي تۈركىستان), which remains under brutal Chinese occupation. Since 2017, Beijing has weaponized the education system across occupied East Turkistan (on which China imposed the colonial name "Xinjiang," literally "new territory") to obliterate Uyghur-language instruction and violently enforce Mandarin. Uyghurs and other Turkic peoples are routinely herded into concentration camps masquerading as "re-education" centers, where they endure psychological abuse and are forbidden from speaking their mother tongue. While the UN has formally concluded these atrocities may constitute crimes against humanity, multiple international parliaments have rightfully called this campaign exactly what it is: an ongoing genocide. What researchers clinically call "Sinicization" is, in reality, a ruthless colonial project designed to strip an entire nation of its voice, culture, and existence.

Amidst this systematic erasure, the practical urgency of this project is clear. The foundational reference works defining standard written Uyghur are now endangered physical artifacts—held in rapidly shrinking numbers and written in a script that modern digital infrastructure largely fails to support. A dictionary that exists only on paper can be easily confiscated, censored, or destroyed. A dictionary transformed into an open, versioned, and globally mirrored dataset with a permanent DOI is indestructible.

This repository provides the concrete technical foundation for that preservation: it extracts the headword inventories of four major Uyghur dictionaries and transforms them into a robust, machine-readable format. It ensures this linguistic data becomes something a machine can process, a researcher can securely cite, and a spellchecker can use to keep the language alive on modern devices.

## Why the lists are filtered

The 2011, 2007 and 1990s source dictionaries were compiled under the very same state apparatus whose assimilationist policies this project counters. One visible legacy of that state control is a layer of Chinese transliterations artificially inserted as Uyghur headwords, tagged as `خەن` in the original dictionaries. Standardizing a state-mandated loanword in a reference dictionary is a deliberate tactic to make it appear settled, ordinary, and official. Uyghur linguists have a specific term for the endpoint of this process: *تولۇق ئاسسىمىلياتسىيە* (total assimilation).

To counteract this, 1,185 entries were reviewed individually. We removed 1,023 of them from the final lists because they are forced transliterations that never took root in natural Uyghur usage. Counting their variant and sub-entry forms, that is 1,161 TSV rows. The remaining 162 were kept, either because the original tag was an OCR error on a native Uyghur word or because the loanword has become a genuine part of the living language.

This is a deliberate editorial intervention, and nothing is deleted silently. Every removed entry is documented in [`excluded/excluded_wordlist.tsv`](excluded/excluded_wordlist.tsv) alongside its original `row_id`, source dictionary, and scanned page, allowing anyone who disagrees with this assessment to trace or reverse the decision. Crucially, this curation was performed word-by-word by a native Uyghur speaker rather than by automated pattern matching. This human review ensures precision; for example, several rejected Chinese transliterations share spellings with legitimate Uyghur homographs (such as جازا *punishment*, پەن *science*, and باشى *his head*), which remain fully intact and protected within the dataset.

**This list will grow, and entries may be restored.** The 2009 imla dictionary has no etymology column at all, so its transliterations cannot be identified systematically; they were found by comparison with the 2011 dictionary, or one at a time during the audit. Expect further removals as more are found. A removal is also a judgment, not a final verdict: if you can show that a form did enter ordinary Uyghur usage, please open an issue, and it can be restored.

---

## What's in the data

Each dictionary directory holds a `_headwords.tsv` and, where the source has
them, a `_subentries.tsv`.

**Orthography differs by source.** The 2009 imla dictionary and the 2011
explanatory dictionary follow the 2009 orthographic standard. The six 1990s
volumes are older than the standard and are published in their original
spelling, without normalization, so the same word can appear in two spellings
across works. Even the 2009 and 2011 dictionaries sometimes disagree; both are
published as printed, and the pairs are listed in
[`audit/spelling_2009_vs_2011.tsv`](audit/README.md). The 2007 dialect dictionary
records regional forms as they are said, so it is not a spelling reference. Choose the directory you
need if you want only one standard. Hyphens differ too: in the 1990s lists they
have no spaces around them (`ئاپاق-چاپاق`), while in many entries of the 2009
and 2011 lists they do (`A - B`). To bring the 1990s spellings, or other Uyghur
text, into the 2009 standard, use
[uyghur-normalizer](https://github.com/UyghurReferenceTexts/uyghur-normalizer).

### `*_headwords.tsv`

| column        | meaning                                                      |
| ------------- | ------------------------------------------------------------ |
| `row_id`      | permanent identifier; the suffixes `-i1`, `-v1` and `-c1` mark forms derived from a parent row |
| `entry`       | the written form                                             |
| `type`        | `headword`, `verb_stem`, `variant`, `inflected`, `nonstandard`, `corrected_form` |
| `source_page` | the scanned column image the entry came from                 |
| `status_v1`   | `verified`, `unverified`, or blank — see *Audit rounds*      |
| `location`    | only in the 2007 dialect list: the places where the book records the word |

### `*_subentries.tsv`

| column        | meaning                             |
| ------------- | ----------------------------------- |
| `sub_id`      | permanent identifier                |
| `parent_id`   | the `row_id` this phrase belongs to |
| `phrase`      | the compound or multi-word entry    |
| `source_page` | the scanned column image            |
| `status_v1`   | as above                            |

### Entry types

- `headword` — a lemma as printed.
- `verb_stem` — a verb printed with a stem marker; its citation form adds `-ماق`/`-مەك`.
- `inflected` — a possessive or other inflected form the dictionary prints in
  parentheses after the lemma (`ئاكسىيە (ئاكسىيەسى)` yields both).
- `variant` — an equivalent or cross-reference target (`X = Y`, `X ← Y`).
- `nonstandard` — a spelling that the dictionary records only to correct it.
- `corrected_form` — the standard spelling a `nonstandard` entry points to.

Where the book prints several forms in one pair of parentheses
(`ئىلتىجايىم، ئىلتىجايىڭ، ئىلتىجاسى`), each form has its own row: `-i1`, `-i2`,
`-i3`. A sub-entry printed with a cross-reference (`A ← B`) gives the phrase
itself and a `-v1` row for the form it points to.

Each distinct written form has one line. Homonyms printed as `ئاپپاق I` and
`ئاپپاق II` share a single line, because the list is an inventory of spellings,
not of senses. The 2007 dialect list is the exception: each homonym keeps its own
line there, because each one has its own location.

---

## Coverage

<!-- stats:coverage -->
| work | headwords | sub-entries | verified | excluded |
|---|---|---|---|---|
| [Imla Lughiti 2009](data/imla_lughiti_2009/) | 38,047 | 43,316 | 38,047 | 318 |
| [Izahliq Lughet 1990s](data/izahliq_lughet_1990s/) (6 vols) | 54,134 | 5,223 | 54,134 | 453 |
| [Izahliq Lughet 2011](data/izahliq_lughet_2011/) (2 vols) | 40,157 | 0 | 40,157 | 350 |
| [Diyalékt Lughiti 2007](data/diyalekt_lughiti_2007/) | 5,305 | 0 | 5,305 | 40 |
| **total** | **137,643** | **48,539** | **137,643** | **1,161** |
<!-- stats:end -->

Counts are **after** the exclusions described above; the *excluded* column shows
how many rows were removed from each work. The *verified* column counts
headwords only. The "newly verified" figures in the changelog count headwords
and sub-entries together, so they are larger than the change in this column.

Load a whole multi-volume work with a glob:

```python
import pandas as pd, glob
df = pd.concat(pd.read_csv(f, sep="\t", dtype=str)
               for f in glob.glob("data/izahliq_lughet_1990s/*_headwords.tsv"))
```

---

## This dataset is being corrected continuously

**These files change. That is the point, not a defect.**

The lists were produced by OCR from scans of the printed books. A native
speaker then checked them against the scans, entry by entry. That first round is
now complete for the 2009 (v1.4.0), 2011 (v1.5.0) and 1990s (v1.6.0)
dictionaries. The 2007 dialect dictionary was checked in a different way, described in
its [README](data/diyalekt_lughiti_2007/README.md). One careful pass does not find every error, so corrections will
continue, and the counts above will still change a little as errors are fixed,
duplicates are merged and skipped entries are restored.

Use a release tag or a DOI if you need reproducible results. Follow `main` if you
want the most recent corrections.

### Audit rounds

`status_v1` records the first full audit pass:

- `verified` — this entry was compared with the scan and confirmed. In the 2009,
  2011 and 1990s lists, a native speaker checked every entry. In the 2007 dialect
  list, Claude compared every headword with the page images, and a native speaker
  decided the doubtful readings and checked 759 entries by hand.
- `unverified` — not yet checked. The entry is OCR output that has passed only
  automated checks. Since v1.6.0 no entry has this status.
- *blank* — the entry was added after round 1 had already covered that page.

<!-- stats:verified -->
Currently **137,643 of 137,643 forms (100.0%) are verified**.
<!-- stats:end -->

When round 2 begins, a `status_v2` column will be added and round 1 will not be
overwritten, so the file keeps the history of what was checked and when. **The
current status of an entry is its last non-empty `status_vN` column.**

### Cross-check against an independent digitization

The 2009 list was compared with Gheyret's independent digitization of the same
dictionary ([gheyret/imlalughet](https://github.com/gheyret/imlalughet)). Of
80,864 entries, 1,357 (1.7%) differed; each was resolved against the scan. 741
were our OCR errors (now corrected), 313 were errors in the other list, 165 were
misprints in the book itself (corrected; see
[`audit/print_errors.tsv`](audit/print_errors.tsv)), 121 are genuine spelling
variants kept as printed, and 17 were cases where the comparison had paired two
different entries. Of our 741 errors, 268 were in rows already marked
`verified`. A single human pass misses things, which is why a second,
independent source is valuable. An error that both digitizations share cannot
show up in such a comparison, but the full manual audit of the 2009 list
(v1.4.0) covered those too. That audit and the comparison with the 2011
dictionary (v1.4.1) also corrected twelve of the cross-check's own resolutions,
and one more was corrected in v1.8.0.
Details are in [`audit/README.md`](audit/README.md).

### Known limitations

**Missing pages: resolved in v1.6.0.** Up to v1.5.0, the scans of the 1990s
volumes 1–5 lacked some pages, and others were damaged. New scans of these pages
have been found, and their headwords and sub-entries are now in the lists. No
missing page is known in any volume.

**Printing errors in the sources.** The printed dictionaries contain their own
typesetting mistakes. Two examples from the 2009 imla dictionary:

- `مەخپىيلەشتۈرۈلۈش | مەخپىيلەشتۈرۈلۈش` — the first should read
  `مەخپىيلەشتۈرۈلمەك`
- `ئوبراز (ئوبزارى)` — should read `ئوبراز (ئوبرازى)`

These are errors in the source, not in the extraction. Where the intended form
is clear, the lists use it, and
[`audit/print_errors.tsv`](audit/print_errors.tsv) gives both the printed and
the corrected form. Where it is not clear, the printed form is kept. Most of the
2009 misprints were found through the cross-check above.

**Remaining errors.** A human has checked every entry of the 2009, 2011 and 1990s
dictionaries against the scan, but only once, so some errors certainly remain. The audit found
three kinds of problem: characters misread by OCR, headwords the OCR skipped
entirely, and plausible-looking entries that are not in the printed dictionary at
all. All three are corrected as they are found, which is why the totals above are
a snapshot and not a fixed figure. If you find an error, please open an issue.

---

## What machines got wrong: an OCR audit benchmark

The 2009, 2011 and 1990s dictionaries were audited with assistance from `gemini-3.1-pro-preview`,
which read each scanned column alongside the rows that OCR had produced from it.
A native speaker then checked every proposed correction against the scan. The
result is worth publishing on its own, because it measures something that is
usually only guessed: **how far a frontier model can be trusted with a
low-resource script.**

| dictionary                    | proposals verified | accepted  | precision |
| ----------------------------- | ------------------ | --------- | --------- |
| Imla Lughiti 2009             | 4,045              | 3,072     | 75.9%     |
| Izahliq Lughet 2011 (2 vols)  | 4,195              | 2,815     | 67.1%     |
| Izahliq Lughet 1990s (6 vols) | 7,694              | 3,673     | 47.7%     |
| **total**                     | **15,934**         | **9,560** | **60.0%** |

The full verdicts are in [`audit/`](audit/).

**Two proposals in five were wrong, and the model never said so.**
Self-reported confidence carried no information: 99.9% of the 2009 findings,
4,194 of 4,195 in 2011 and 7,688 of 7,694 in the 1990s were labelled "high",
including almost every one that was wrong. No confidence threshold separates
right from wrong.

### Imla Lughiti 2009

| issue type                                       | verified | accept rate |
| ------------------------------------------------ | -------- | ----------- |
| `split_parenthetical` — text in the wrong column | 482      | 100%        |
| `truncated_equals` — cross-reference cut off     | 71       | 100%        |
| `other`                                          | 32       | 97%         |
| `merged_entries`                                 | 20       | 95%         |
| `wrong_characters` — spelling                    | 3,042    | 80%         |
| `missing_headword` — entry allegedly skipped     | 395      | 7%          |
| `wrong_order`                                    | 1        | 0%          |

**Reliable on layout, unreliable on language.** Where the task was about
position (*this text is in the wrong column*, *this cross-reference is cut
off*), all 553 of the model's findings were right. Where it required knowing
what a Uyghur word should look like, accuracy fell to 80%. Where it required
understanding how a Uyghur dictionary is organized, accuracy collapsed to 7%:
the model repeatedly reported compounds as "missing headwords" when they were
already present as sub-entries of the preceding lemma, which is simply how this
dictionary lists compounds.

### Imla Lughiti 2009: what the model missed

Precision says how often a proposal was right. It cannot say how many errors
the model overlooked. The 2009 list has now been checked by hand, entry by
entry (v1.4.0), so for this dictionary the misses can be counted: every OCR
error corrected after the model's pass is one it did not catch. The model had
read every column of the book.

| error class                                     | model found | found later by hand | recall |
| ----------------------------------------------- | ----------- | ------------------- | ------ |
| `split_parenthetical` — text in the wrong column | 482         | 24                  | 95.3%  |
| `wrong_characters` — spelling                    | 2,470       | 1,551               | 61.4%  |
| `missing_headword` — entry skipped by OCR        | 29          | 21                  | 58.0%  |

**It found six spelling errors in ten.** After the model's pass, the list still
held 1,551 spelling errors: 716 were found through the cross-check with an
independent digitization and 835 in the manual audit. Automatic checks in round
1 had already found 79 more, but they were not recorded row by row; if they are
counted, recall falls to 60.2%. Recall was higher in headwords (68.0%) than in
sub-entries (55.8%). Taken together with the precision above, the model was
wrong in one spelling proposal out of five *and* left four spelling errors in
ten untouched.

**Seeing an error is not fixing it.** In 125 of the misses the model flagged
the right cell but proposed the wrong spelling. In the other direction, 32
proposals that the round-1 review rejected turned out to be right; they count
as found here, and the precision table above is left as published.

**Layout beats language again.** The model caught almost every piece of text
in the wrong column, and missed four spelling errors in ten.

These figures are upper bounds on recall, because an error that neither the
model nor the manual audit found is not counted. Misprints in the printed book,
formatting changes, moved entries and encoding errors (invisible on the scan)
are left out; about 40 further structural fixes could not be assigned to one
class. Every miss is listed in [`audit/gemini_recall.tsv`](audit/), so the table
can be recomputed.

### Izahliq Lughet 2011

The two volumes were audited independently.

| issue type                                     | vol 1     | vol 2     | combined          |
| ---------------------------------------------- | --------- | --------- | ----------------- |
| `truncated_arrow_equals` — cross-reference cut | 139/139   | 112/112   | 251/251 (100%)    |
| `missing_headword` — entry skipped by OCR      | 487/544   | 454/479   | 941/1,023 (92%)   |
| `wrong_characters` — spelling                  | 760/1,324 | 846/1,308 | 1,606/2,632 (61%) |
| `inflection_error`                             | 8/127     | 5/60      | 13/187 (7%)       |
| `extra_row` — entry allegedly spurious         | 2/47      | 0/38      | 2/85 (2%)         |
| `wrong_order`                                  | 0/11      | 0/3       | 0/14 (0%)         |
| `other`, `merged_entries`                      | 1/2       | 1/1       | 2/3               |

The overall accept rate of volume 2 is higher mainly because more of its
findings are of the `missing_headword` type, which the model handles well. Type
by type, the two volumes agree.

**Some rejected findings were right.** A finding was marked `reject` when there
was nothing left to change, which includes errors already repaired by hand
before the finding was reviewed. This hardly matters for spelling, but it
distorts the structural classes. Of the 83 rejected `extra_row` findings, 82
carry the note "manually fixed", and 65 of those rows are no longer in the list,
so the model was right in at least 67 of 85 cases (79%), not 2%. In the same way
50 rejected `missing_headword` findings name entries that are now in the list
(991 of 1,023, 97%), and 12 of the 14 `wrong_order` findings were fixed by hand.
The table is left as the verdicts were recorded.

### Izahliq Lughet 2011: what the model missed

Both volumes have been checked by hand, entry by entry (v1.5.0), so the misses
can be counted here too, as for the 2009 dictionary.

| error class                                    | model found | found by hand only | recall | vol 1 | vol 2 |
| ---------------------------------------------- | ----------- | ------------------ | ------ | ----- | ----- |
| `missing_headword` — entry skipped by OCR      | 991         | 57                 | 94.6%  | 94.9% | 94.2% |
| `truncated_arrow_equals` — cross-reference cut | 251         | 7                  | 97.3%  | 95.2% | 100%  |
| `wrong_characters` — spelling                  | 1,602       | 518                | 75.6%  | 72.5% | 78.6% |

**It found three spelling errors in four**, against six in ten in the 2009
dictionary, and again did better on structure than on spelling. Of the 518
spelling errors it missed, 192 were found when the 2011 headwords were compared
with the 2009 list and 326 in the manual audit. In 30 of them the model had
flagged the headword but proposed the wrong spelling. The most common miss is a
dropped ى: 118 of the 518 lack that one letter and nothing else.

**29 accepted corrections did not survive the manual audit.** For some the
printed spelling had been right all along; others needed a further fix. They
are not counted as found. In the other direction, 25 rejected spelling
proposals turned out to be right, and these are counted as found.

Like the 2009 figures, these are upper bounds, and the starting point is again
the workbooks as they stood before the manual audit. Left out are 147 spelling
errors, 57 skipped headwords and 13 cut cross-references that had already been
corrected by hand at that point without a proposal from the model, some of them
before its pass. Counting them all as misses gives a spelling recall of 70.7%.
Eleven scan columns that the OCR had skipped entirely are also left out. Every
counted case is in [`audit/gemini_recall_2011.tsv`](audit/).

### Izahliq Lughet 1990s

The six volumes were audited one after another with the same workflow:

| volume    | proposals | accepted  | precision | `wrong_characters` precision |
| --------- | --------- | --------- | --------- | ---------------------------- |
| vol 1     | 1,111     | 574       | 51.7%     | 34.8%                        |
| vol 2     | 1,274     | 621       | 48.7%     | 32.2%                        |
| vol 3     | 1,533     | 642       | 41.9%     | 26.3%                        |
| vol 4     | 1,395     | 724       | 51.9%     | 37.5%                        |
| vol 5     | 1,244     | 552       | 44.4%     | 27.5%                        |
| vol 6     | 1,137     | 560       | 49.3%     | 34.9%                        |
| **total** | **7,694** | **3,673** | **47.7%** | **32.0%**                    |

| issue type                                     | verified | accept rate |
| ---------------------------------------------- | -------- | ----------- |
| `missing_headword` — entry skipped by OCR      | 1,467    | 98%         |
| `extra_row` — entry allegedly spurious         | 153      | 90%         |
| `truncated_arrow_equals` — cross-reference cut | 282      | 86%         |
| `wrong_order`                                  | 15       | 80%         |
| `wrong_characters` — spelling                  | 5,770    | 32%         |
| `other`, `inflection_error`                    | 7        | 1/7         |

The model handled structure well, but its spelling results were the worst of the
three dictionaries. Four edit patterns account for most of the wrong proposals:

| proposal whose only change is…  | proposals | correct |
| ------------------------------- | --------- | ------- |
| deleting one ى                  | 1,256     | 7%      |
| ۇ → و                           | 447       | 4%      |
| ۇ or ۈ → ۆ                      | 502       | 2%      |
| ې → ى                           | 282       | 5%      |
| **all four**                    | **2,487** | **5%**  |

These four patterns are 43% of all `wrong_characters` proposals but hold only
123 of the 1,846 real fixes (7%). Set them aside and the rest of the category is
right 52% of the time. The pattern was stable across all six volumes: proposals
to delete a ى were right between 4% and 10% of the time in every one.

**The model reads with a language prior, not the pixels.** In volumes 1–5
each spelling proposal was checked against the volume's own definitions. When
the scanned form occurs in the definitions and the model's form does not, the
model was right 8% of the time (164 of 1,996). In the opposite case, when only
the model's form occurs in the definitions, it was right 84% of the time (287 of
343). Whether the proposed word exists elsewhere in the same book is a
better guide to a proposal than anything the model says about it.

The 1990s volumes are older than the 2009 spelling standard, and some of these
patterns (a second-syllable ى that the old spelling keeps, ۇ in Russian
loanwords) may show the model "modernizing" older spellings: depending on the
volume, 48–76% of the rejected spelling proposals involve a letter on which the
two standards can differ. That cannot be the whole story, though, because the ۇ
→ و bias is just as strong in the 2011 dictionary, which follows the 2009
standard.

### Izahliq Lughet 1990s: what the model missed

All six volumes have now been checked by hand, entry by entry (v1.6.0), so the
misses can be counted for the last of the three dictionaries.

| error class                                    | model found | found by hand only | recall |
| ---------------------------------------------- | ----------- | ------------------ | ------ |
| `missing_headword` — entry skipped by OCR      | 1,437       | 220                | 86.7%  |
| `truncated_arrow_equals` — cross-reference cut | 243         | 0                  | 100%   |
| `wrong_characters` — spelling                  | 1,857       | 530                | 77.8%  |

| recall by volume   | vol 1 | vol 2 | vol 3 | vol 4 | vol 5 | vol 6 |
| ------------------ | ----- | ----- | ----- | ----- | ----- | ----- |
| `missing_headword` | 93.0% | 81.5% | 82.3% | 90.8% | 86.1% | 89.2% |
| `wrong_characters` | 79.5% | 78.0% | 76.7% | 76.1% | 78.7% | 78.6% |

**Low precision, but not low recall.** In the 1990s volumes only one spelling
proposal in three was right, yet the model still found more than three spelling
errors in four, about as many as in the 2011 dictionary. It proposed far too
much, and most of the real errors were somewhere in the pile. The rate is almost
the same in all six volumes. As in 2011, the most common miss is a dropped ى: 138
of the 530 lack that one letter and nothing else. In 82 of the 530 the model had
flagged the headword but proposed the wrong spelling.

**56 accepted corrections did not survive the manual audit** and are not counted
as found. In the other direction, 67 rejected spelling proposals turned out to be
right and are counted as found.

These figures are upper bounds too, and they have one more limit: errors that
were already repaired by hand before the manual audit began, without a proposal
from the model, are not counted. Pages that were scanned only later (see *Known
limitations*) are left out, because the model never saw them. Every counted case
is in [`audit/gemini_recall_1990s.tsv`](audit/).

### Vowels: the same failure in two books

Proposals whose only change was a single vowel letter (ا ە ى و ۇ ۆ ۈ ې) were
right 36.6% of the time in 2011 (774 proposals) and 15.9% in the 1990s volumes
(1,826). Split by direction, the same vowel pair behaves completely differently,
and the direction of the bias is the same in both books:

| OCR read → model proposed | 2011         | 1990s        |
| ------------------------- | ------------ | ------------ |
| ۇ → و                     | 7/116 (6%)   | 18/447 (4%)  |
| و → ۇ                     | 39/43 (91%)  | 26/50 (52%)  |
| ۈ → ۆ                     | 1/71 (1%)    | 3/216 (1%)   |
| ۆ → ۈ                     | 10/11        | 4/7          |
| ۇ → ۆ                     | 7/84 (8%)    | 6/286 (2%)   |
| ى → ا                     | 30/31 (97%)  | 35/41 (85%)  |
| ە → ى                     | 36/44 (82%)  | 33/35 (94%)  |
| ى → ە                     | 23/45 (51%)  | 39/113 (35%) |
| ې → ى                     | 8/45 (18%)   | 13/282 (5%)  |
| ى → ې                     | 4/24 (17%)   | 14/52 (27%)  |

When the model proposes to replace ۇ or ۈ with another rounded vowel, the OCR
was right more than 90% of the time in both books, so the proposal is evidence
*against* the change. The model is not reading the difference between the
rounded vowels off the page; it substitutes what is frequent in its training
data. The effect holds across two dictionaries and eight independently audited
volumes, which makes it a property of the model rather than of any one book —
and a cheap discriminator for future models: the ۇ/و and ۈ/ۆ proposals separate
a model that reads Uyghur script from one that predicts it.

### Across the three audited dictionaries

- **Structural checks are strong, but not uniform.** Cut-off cross-references
  were 322 of 322 correct in 2009 and 2011, and 86% in the 1990s volumes.
  Skipped headwords were 92% correct in 2011 and 98% in the 1990s.
- **The same class can behave differently in another book.** `missing_headword`
  was 7% in 2009 and 92–98% elsewhere. What changes is whether the error
  actually occurs in that extraction and how the dictionary is laid out: the
  2009 dictionary nests compounds under the preceding lemma, and the model
  reported them as skipped entries. (`extra_row` and `wrong_order` seem to
  change too, from 2% and 0% in 2011 to 90% and 80% in the 1990s, but that is
  mostly a result of how the 2011 verdicts were recorded; see above.) How well a
  class did in one book does not predict how it will do in the next.
- **Spelling accuracy is lowest in the pre-2009 book.** `wrong_characters`
  precision was 80% in the 2009 imla dictionary, 61% in 2011 and 32% in the
  1990s. The 1990s result fits the model pulling older spellings toward modern
  ones; the gap between 2009 and 2011, both in the current standard, is not
  explained by that and remains open.
- **The model repeats its own mistakes.** Once it adopts a false pattern, it
  applies it mechanically. In 2009, one run of 28 consecutive findings carried
  the identical explanation, and every one was wrong. The warning sign is three
  or more consecutive findings with exactly the same explanation. In 2011 the
  same behavior appeared as whole word families respelled at once (9 entries
  with دىڭگۇك, 6 with زاسۈي, 4 with پەرمۇدە); every proposal was rejected.

**A triage rule that works.** Review structural findings first. Treat any
single-vowel "correction" toward a more familiar form, and any proposal whose
result does not occur elsewhere in the same book, as probably wrong until the
scan shows otherwise. And do not treat a page as checked because the model has
read it: it left four spelling errors in ten in the 2009 dictionary, and between
one in five and one in four in the 2011 and 1990s dictionaries.

All figures are from the first audit round (`status_v1`). The 1990s vowel and
edit-pattern counts include only proposals whose sole change is the one shown. If
verdicts are overturned in round 2, the figures will be calculated again.

**The full data is published.** Every proposal, with the model's explanation,
its confidence and the native speaker's verdict, is in
[`audit/gemini_audit.tsv`](audit/), so every figure in this section can be
recomputed.

### OCR error pairs

[`audit/ocr_error_pairs.tsv`](audit/README.md) lists 9,945 OCR errors from these three
dictionaries: what the OCR read, and what the book prints. It contains the
errors that the model found and a native speaker accepted, and the errors found
later by hand or in further checks against the scans.

| dictionary | found by the model | found later | pairs |
| --- | ---: | ---: | ---: |
| Imla Lughiti 2009 | 2,258 | 2,464 | 4,722 |
| Izahliq Lughet 1990s (6 vols) | 1,654 | 1,215 | 2,869 |
| Izahliq Lughet 2011 (2 vols) | 1,595 | 759 | 2,354 |
| **total** | **5,507** | **4,438** | **9,945** |

Each pair gives the whole form, the damaged word and, for misread letters, the
letters themselves, with the kind of error, the `row_id` and the scan image. The
most common errors are easy to see:

| OCR read | in the book | times |
| --- | --- | ---: |
| ∅ | ى | 1,358 |
| ە | ى | 851 |
| ۈ | ۇ | 457 |
| ى | ∅ | 436 |
| ا | ى | 361 |
| گ | ك | 326 |
| و | ۇ | 313 |
| ۇ | ۈ | 276 |
| ى | ە | 222 |
| ز | ن | 167 |

`∅` means that nothing is there: the OCR left a letter out, or added one. The
pairs can be used to train or test OCR correction for Uyghur, or to make
realistic errors for training data. The columns, and what was left out, are
described in [`audit/README.md`](audit/README.md).

**This is why the dataset exists.** A model cannot check Uyghur spelling without
something to check it against. It needs ground truth, and for Uyghur that ground
truth has existed only on paper. These lists provide it, also for the models that
will be asked to help correct the next dictionary.

---

## Related

- **[uyghur-normalizer](https://github.com/UyghurReferenceTexts/uyghur-normalizer)**
  — orthographic normalization to the 2009 standard.
- **[gheyret/imlalughet](https://github.com/gheyret/imlalughet)** — an
  independent digitization of the 2009 imla dictionary. The 2009 lists here
  were cross-checked against it, and every difference was resolved against the
  scan, whichever list was wrong ([`audit/gheyret_crosscheck.tsv`](audit/)).

## Sources

Full bibliographic records are in each dictionary's directory README.
They are listed here only as bibliographic acknowledgment, which does not imply
that their authors, editors or publishers endorse this project.

1. **ھازىرقى زامان ئۇيغۇر ئەدەبىي تىلىنىڭ ئىملا لۇغىتى** — Mirsultan Osmanof et al.
   Shinjang Xelq Neshriyati, Ürümchi, 2009. ISBN 978-7-228-12817-4.
   *Defines the orthographic standard that the 2009 and 2011 lists follow.*
2. **ئۇيغۇر ئەدەبىي تىلىنىڭ ئىزاھلىق لۇغىتى، 1–6 توم** — Abliz Yaqup,
   Ghenizat Gheyurani et al. Milletler Neshriyati, Beijing, 1990–1999.
3. **ھازىرقى زامان ئۇيغۇر تىلىنىڭ ئىزاھلىق لۇغىتى (قىسقارتىلمىسى)** —
   Sh.U.A.R. Milletler Til-Yéziq Xizmiti Komitéti. Shinjang Xelq Neshriyati,
   Ürümchi, 2011. ISBN 978-7-228-13933-0.
4. **ھازىرقى زامان ئۇيغۇر تىلىنىڭ دىئالېكت ۋە شېۋىلىرى لۇغىتى** — Sh.U.A.R.
   Ijtimaiy Penler Akadémiyisi Til Tetqiqat Orni. Milletler Neshriyati, Beijing,
   2007. ISBN 978-7-105-08162-2. *Records dialect words and their locations.*

## License

[CC BY 4.0](LICENSE). You may share and adapt these lists, including
commercially, with attribution.

The license covers **this extraction** — the structural data, the
identifiers, the audit status, the organization of the lists. It does not and
cannot license the underlying dictionaries. Definitions, examples, and
explanatory text are deliberately excluded from this repository; only headwords,
sub-entry phrases and, for the dialect list, locations are published, as a factual inventory of what words the
dictionaries record.

## Citation

See [CITATION.cff](CITATION.cff). Zenodo mints two DOIs: a **concept DOI** that
always resolves to the newest version, and a **version DOI** for each release.
The badge above points to the concept DOI, so that readers find the current data,
but please **cite the version DOI**, because it identifies the exact snapshot you
used. The difference matters, because this dataset is corrected continuously.
