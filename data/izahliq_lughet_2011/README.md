# Hazirqi Zaman Uyghur Tilining Izahliq Lughiti (qisqartilmisi), 2011

**ھازىرقى زامان ئۇيغۇر تىلىنىڭ ئىزاھلىق لۇغىتى (قىسقارتىلمىسى)**

Compiled by the Sh.U.A.R. Milletler Til-Yéziq Xizmiti Komitéti.
Chief compilers: Hemdulla Abdurehman Imam, Perhat Nur, Esqer Abduqadir.
Shinjang Xelq Neshriyati, Ürümchi, 2011. ISBN 978-7-228-13933-0.

First edition 1999, chief editors Abliz Yaqup and Ghenizat Gheyurani.

This is the abridged explanatory dictionary, issued in two volumes. It follows
the 2009 orthographic standard.

<!-- stats:work -->
| | |
|---|---|
| headwords | 40,157 |
| verified against scans | 40,157 |
| excluded as Chinese transliterations | 350 |
<!-- stats:end -->

## Structure

This edition has no separate sub-entry rows; compounds are folded into the
definition text, which is not published here. The `*_subentries.tsv` files are
therefore empty; they are kept so that all dictionaries have the same files.

It does have a dedicated inflected-form column, which the other two dictionaries
lack. Those forms appear as `type=inflected` rows linked to their lemma by a
`-i1` suffix on the `row_id`.

## Audit

Both volumes went through a machine-assisted audit; see the OCR audit benchmark
in the root README. A native speaker checked 4,195 machine-proposed corrections
against the scans; 2,815 were accepted. Applying them corrected 1,866 headwords,
restored 941 headwords the OCR had skipped, and removed 2 spurious rows (see
`CHANGELOG.md`, release 1.1.0).

A native speaker then checked every entry of both volumes by hand against the
scans. That audit was completed in release 1.5.0, and all entries are `verified`.
Misprints in the book are listed in `audit/print_errors.tsv`, and the errors the
model had missed in `audit/gemini_recall_2011.tsv`.

## Filtering

Entries tagged `[خەن]` (Chinese origin) in the source dictionary's own etymology
column were reviewed individually, and confirmed transliterations were removed
(350 rows).

Because this edition tags etymology consistently, it also serves as the
reference used to find transliterations in the 2009 imla dictionary, which has
no etymology column of its own. See the root README and
`excluded/excluded_wordlist.tsv`.
