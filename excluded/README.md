# Excluded entries

`excluded_wordlist.tsv` lists every row removed from the published headword
lists as a Chinese transliteration, so that anyone can check the filtering
decisions. The reasons are given under [*Why the lists are
filtered*](../README.md#why-the-lists-are-filtered) in the root README.

**1,161 rows**, from 1,023 rejected entries.

| column | meaning |
|---|---|
| `dictionary` | which work and volume the row came from |
| `row_id` | the identifier it had in the published list (`sub_id` for sub-entry rows) |
| `entry` | the written form |
| `type` | `headword`, `subentry`, `variant` or `inflected` |
| `source_page` | the scanned column image |
| `status_v1` | audit status at time of removal |
| `parent_id` | for sub-entry rows, the headword they belonged to |

| dictionary | rows removed |
|---|---:|
| Imla 2009 | 318 |
| 1990s v1 | 52 |
| 1990s v2 | 131 |
| 1990s v3 | 124 |
| 1990s v4 | 85 |
| 1990s v5 | 26 |
| 1990s v6 | 35 |
| 2011 v1 | 251 |
| 2011 v2 | 99 |
| Dialect 2007 | 40 |
| **total** | **1,161** |

A rejection removes rows, not spellings. Where a rejected Chinese
transliteration is spelled exactly like a native Uyghur word that is kept
(پەن *science*, for example), the published lists already hold that spelling
under the kept entry's id, so the rejected entry has no row of its own to
remove. Its sub-entries and variants are still removed and listed here. This is
why a few sub-entry rows have a `parent_id` that does not appear in this file.

## This list is not final

It will grow. The 2009 imla dictionary has no etymology column, so its
transliterations cannot be found systematically, only by comparison with the
2011 dictionary or one at a time during the audit. Its list of 318 removed rows
is therefore the least complete.

Entries can also be restored. A removal is a judgment about whether a form
entered ordinary Uyghur usage, not a permanent verdict. If you can show that one
of these entries belongs in the lists, please open an issue, and it will be
reconsidered.

A row can be restored exactly: `row_id` values are permanent and never reused, so
any row listed here can be put back precisely where it was.
