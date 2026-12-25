# Uyghur Edebiy Tilining Izahliq Lughiti, vols 1–6 (1990–1999)

**ئۇيغۇر ئەدەبىي تىلىنىڭ ئىزاھلىق لۇغىتى، 1–6 توم**

Compilers: Abliz Yaqup, Ghenizat Gheyurani, Ismail Qadir, Hemdulla Abduraxman,
Perhat Nur, Abliz Emet, Esqer Abduqadir, Abduzahir Tahir, Ablikim Réhimjan,
Zayit Héwil. Milletler Neshriyati, Beijing, 1990–1999.

| volume | year | ISBN |
|---|---|---|
| 1 | 1990 | 7-105-00928-4 |
| 2 | 1991 | 7-105-01431-8 |
| 3 | 1992 | 7-105-01692-2 |
| 4 | 1994 | 7-105-02248-5 |
| 5 | 1996 | 7-105-02578-6 |
| 6 | 1999 | 7-105-03227-8 |

This is the large explanatory dictionary of literary Uyghur, published in six
volumes over a decade.

**Orthography.** These volumes are older than the 2009 orthographic standard and
are published in their original spelling, without normalization. The same word
can therefore be spelled differently here and in the 2009 and 2011 lists.

<!-- stats:work -->
| | |
|---|---|
| headwords | 54,135 |
| sub-entries | 5,223 |
| verified against scans | 54,135 |
| excluded as Chinese transliterations | 453 |
<!-- stats:end -->

Load all six volumes at once:

```python
import pandas as pd, glob
df = pd.concat(pd.read_csv(f, sep="\t", dtype=str)
               for f in sorted(glob.glob("*_headwords.tsv")))
```

## Structure

In the source workbooks, each sub-entry has its own row, which is linked to a
parent headword. The `parent_id` column in `*_subentries.tsv` records that link.

Homonyms are printed with Roman numerals (`ئاتالغۇ I`, `ئاتالغۇ II`). They share
a single line in the headword list, because it is an inventory of written forms,
not of senses.

The dictionary also records some non-standard spellings in order to correct
them, printed as `X (توغرىسى: Y) ← Y`. Both forms appear: the non-standard one
as `type=nonstandard`, the correct one as `type=corrected_form`.

## Missing pages

Up to release 1.5.0, some pages of volumes 1–5 were missing from the scans, and
others were damaged. New scans of these pages have been found. Release 1.6.0 adds
their headwords and sub-entries (381 rows), and no missing page is known in any
volume.

## Audit

All six volumes went through a machine-assisted audit; see the OCR audit
benchmark in the root README. A native speaker checked 7,694 machine-proposed
corrections against the scans; 3,673 were accepted. Applying them corrected the
spelling of 1,719 entries, added 1,829 headwords and removed 339 (see
`CHANGELOG.md`, release 1.2.0).

Every entry of all six volumes was then checked by hand against the scans. That
audit was completed in release 1.6.0, and all entries are `verified`. Misprints in
the book are listed in `audit/print_errors.tsv`, and the errors the model had
missed in `audit/gemini_recall_1990s.tsv`.

## Filtering

Entries tagged `[خەن]` (Chinese origin) in the source dictionary's own etymology
column were reviewed individually, and confirmed transliterations were removed
(453 rows across the six volumes). See the root README and
`excluded/excluded_wordlist.tsv`.
