# Hazirqi Zaman Uyghur Tilining Diyalékt we Shéwiliri Lughiti, 2007

**ھازىرقى زامان ئۇيغۇر تىلىنىڭ دىئالېكت ۋە شېۋىلىرى لۇغىتى**

Compiled by the Sh.U.A.R. Ijtimaiy Penler Akadémiyisi Til Tetqiqat Orni.
Responsible editor: Xeyrinsa Rozi. Milletler Neshriyati, Beijing, March 2007;
second printing November 2013. ISBN 978-7-105-08162-2.

This is a dictionary of the dialects and local varieties of Uyghur. For most
words it names the places where the word was recorded.

**This is not a spelling reference.** The entries record how words are said in
different places, often in a form that differs from the literary language
(`ئا:سىلىق`, `بۇ(ر)نا`). Do not use this list as a standard for spellchecking or
normalization. Use the 2009 and 2011 lists for that.

<!-- stats:work -->
| | |
|---|---|
| headwords | 5,305 |
| verified against scans | 5,305 |
| excluded as Chinese transliterations | 40 |
<!-- stats:end -->

## Structure

There is one file, `diyalekt_lughiti_2007_headwords.tsv`. It has the usual columns and one
more:

| column | meaning |
|---|---|
| `row_id` | permanent identifier, `DIAL-00001` and so on, in the order of the book |
| `entry` | the written form, as printed |
| `type` | `headword`, or `variant` for another form printed with the headword |
| `source_page` | the scanned page image the entry came from |
| `status_v1` | `verified`: checked against the scan |
| `location` | the places the book names for the word, separated by `،` |

- **Homonyms have their own rows.** The other lists give each written form one
  line. Here the same form can appear more than once, because each homonym has its
  own meaning and often its own location. The 5,035 headword rows hold
  4,878 different written forms.
- **Variants** have the id of their headword with `-v1`, `-v2` and so on, and
  the same location.
- **Parentheses and colons are part of the printed form.** Some headwords contain
  a sound or a word in parentheses (`بۇ(ر)نا`, `پوزا (نان)`), and some contain a
  colon (`تا:زا`). They are kept as printed.
- **Locations are given as printed.** 348 headword rows have no location,
  because the book names none for them.
- **Definitions are not published.** Only words and places are listed here.

1,677 of the 4,878 headword forms do not appear in any of the other
lists in this repository, neither as headwords nor as sub-entries.

## Audit

The list is fully verified against the scans. Claude compared every headword
with the page images, and headwords that the extraction had cut short were
searched for separately. Doubtful readings were decided by a native speaker, who
also checked 759 entries by hand and found one error, which has been corrected.
The locations were read from the scans with OCR, and doubtful ones were compared
with the page images.

## Filtering

62 entries were reviewed individually as possible Chinese
transliterations: those the book marks as Chinese (`خەن`), and words that had already been
removed from another list. 38 of them were removed (40 rows), and 24
were kept. See the root README and `excluded/excluded_wordlist.tsv`.
