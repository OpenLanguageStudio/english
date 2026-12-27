# Word lists

`a1.txt` to `b2.txt` are the words a learner at each level is expected to know, one per line. The engine's check `OL-A26` counts the words of a page's tracks against the list for the page's level and the levels below it.

## Source

The CEFR-J Wordlist Version 1.5 (A1 to B2). Compiled by Yukio Tono, Tokyo University of Foreign Studies, http://www.cefr-j.org/download.html (read from https://github.com/openlanguageprofiles/olp-en-cefrj). Its copyright belongs to Tono Laboratory, TUFS; it may be used for research and commercial purposes at no charge if it is cited. That citation is this file's attribution.

Each headword is on the level CEFR-J gives it (the lowest, where a word has several). The engine does not reduce words to a dictionary form, so every inflected form is listed too: noun plurals, verb forms, comparatives and superlatives, generated with [lemminflect](https://github.com/bjascob/LemmInflect) (MIT licence, Brian Jascob). Contractions (*don't*, *it's*) are on A1. Words of a multi-word headword are listed on its level. British and American spellings are both listed.

A1 also lists the letters of the alphabet (the course spells words aloud), the numbers to a hundred and the names, places, nationalities and days its tracks use, kept in `names.txt` (a source file for the build; the engine reads the level files only).

## Size

| Level | Words listed on the level |
|---|---|
| A1 | 3598 |
| A2 | 3954 |
| B1 | 6826 |
| B2 | 7684 |

## Rebuild

`lexctl wordlist build --language en --out wordlists` (Lex's tools).
