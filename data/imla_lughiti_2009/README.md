# Hazirqi Zaman Uyghur Edebiy Tilining Imla Lughiti (2009)

**ھازىرقى زامان ئۇيغۇر ئەدەبىي تىلىنىڭ ئىملا لۇغىتى (ئىملا ۋە تەلەپپۇز قائىدىسى)**

Compilers: Mirsultan Osmanof, Tahir Abduweli, Abdughappar Abduraxman, Memet'éli
Abdurehim, Anargül Abdurehim, Enwer Exmet. Shinjang Xelq Neshriyati, Ürümchi,
2009. ISBN 978-7-228-12817-4.

**This is the reference work that defines the current orthographic standard.**
The 2009 and 2011 lists follow it. The 1990s dictionary is older than the
standard and is published in its original spelling, without normalization.

<!-- stats:work -->
| | |
|---|---|
| headwords | 38,047 |
| sub-entries | 43,316 |
| verified against scans | 38,047 |
| excluded as Chinese transliterations | 318 |
<!-- stats:end -->

## Structure

This is an orthography dictionary, not an explanatory one: it gives the correct
spelling, the part of speech and compounds, but no definitions. Sub-entries are
the compounds and multi-word expressions listed under each lemma. The dictionary
records them there and does not give each its own headword.

Verb entries are printed with a stem marker; the citation form adds `-ماق`
or `-مەك`. These appear as `type=verb_stem`.

## Known source errors

Two examples of typesetting errors in the printed edition (all known ones are in
`audit/print_errors.tsv`):

- `مەخپىيلەشتۈرۈلۈش | مەخپىيلەشتۈرۈلۈش` — the first should read
  `مەخپىيلەشتۈرۈلمەك`
- `ئوبراز (ئوبزارى)` — should read `ئوبراز (ئوبرازى)`

## Audit

This dictionary went through a machine-assisted audit; see the OCR audit
benchmark in the root README. A native speaker checked 4,045 machine-proposed
corrections against the scans; 3,072 were accepted and applied.

A native speaker then checked every entry by hand against the scans. That audit
was completed in release 1.4.0, and all entries are `verified`.

## Filtering

**This volume has no etymology column**, so Chinese transliterations cannot be
identified systematically the way they can in the other two dictionaries. The
318 rows removed here were found by looking for forms already rejected in the
2011 dictionary, or one at a time during the audit.

This volume's exclusion list is therefore the least complete of the three, and it
will grow as more are found. See `excluded/excluded_wordlist.tsv`.
