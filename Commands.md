## Clipboards

For most commands two clipboards can be used. They are numbered with 1 and 2.
These clipboards store the Latin transcription of the Greek texts to work with.
Typically clipboard 1 is used to store a passage from the LXX and clipboard 2
for the SBLGNT. Some commands can work only with one of the clipboards.

## Passages

In all commands below where *passage* is given as a parameter, it can be either one
verse with the classic notation (e.g. `1:2`), or it can be fine tuned by entering
two positions: a *verseStart* and a *verseEnd*. These can be also given
with the classic notation or a modifier can be appended:

* If *verseStart* is appended by a `+M` modifier (where M is a non-negative integer)
  then the first M characters will be removed from the passage.
* If *verseEnd* is appended by a `-M` modifier (where M is a non-negative integer)
  then the last M characters will be removed from the passage.

For example, `Genesis 1:1`, `Genesis 1:1+0 1:1-0`, `Genesis 1:1+0 1:1`, `Genesis 1:1 1:1-0` define the same first verse
of Genesis. On the other hand, `Genesis 1:1+2 1:1-3` defines the first verse of Genesis without the first two and the last three letters.

In all commands the *Bible* parameter can be either `LXX`, `SBLGNT`, `StatResGNT`, except for the command `lookup`.

## The available commands

This list is ordered in logical order, not alphabetically.

### `addbooks`
Load the books of LXX, SBLGNT and StatResGNT (if any of these are available) in a [preindexed format](Indexing). Most commands (see below) require that these books are already loaded in such a format. Therefore, most features in the bibref program cannot be used before using this command. The command line version offers the `-a` option to load the books on the startup.

This command does not require any parameters. Its only possible usage is: `addbooks`.

On the command line platforms, the `addbooks` command creates a database for the readline library to support autocompletion when typing. For example, it is enough to type `St` and press the TAB button to get the keyword `StatResGNT`. On certain command line platforms, pressing the TAB button twice results in showing all possible keywords for autocompletion.

### `textN` *text*
Define a Greek *text* and put its Latin transcription in clipboard N. (N must be either 1 or 2.) Examples: `text1 θεος`, `text2 Ιησου Χριστου`.

### `latintextN` *text*
Put the Latin transcription *text* in clipboard N. Examples: `latintext1 ueos`, `latintext2 ihsoyxristoy`. Note: Do not use any other character in the *text* than the letters [a-y](a--y-format), that is, do not use any spaces, either.

### `findN` *Bible*
Search for the text of clipboard N in the given *Bible*. Example: `find1 LXX`, `find2 StatResGNT`.

This command requires to have the books already loaded via the `addbooks` command first.

### `lengthN`
Compute the length of the text in clipboard N.

This command does not require any parameters. Its only possible usage is either `length1` or `length2`.

### `printN`
Show the Greek text in clipboard N (without punctuation and spaces).

This command does not require any parameters. Its only possible usage is either `print1` or `print2`.

### `lookup` *Bible* *book* *verse*
Search for the given *verse* in the given *book* in the given *Bible*. Here *Bible* can be any edition that is already [installed as a module](https://www.crosswire.org/sword/modules/ModDisp.jsp?modType=Bibles) on the computer. In usual installations of bibref, the possible *Bible* editions are `LXX`, `SBLGNT` and `StatResGNT`. Advanced users may install additional modules via the SWORD library.

Depending on the *Bible* edition, sometimes there may be strange results if the *verse* is given incorrectly. For example, `lookup KJV Matthew 28:21` and `lookup KJV Mark 1:1` both give the text `The beginning of the gospel of Jesus Christ, the Son of God;`, however, this belongs clearly only to Mark 1:1. This issue is related to the SWORD library (and its modules), that is, we do not consider it as an error.

### `lookupN` *Bible* *book* *passage*
Search for the given *passage* in the given *book* in the given *Bible* edition and put its Latin transcription in clipboard N. Example: `lookup2 StatResGNT Mark 1:1`. Here `lookup2 StatResGNT Matthew 28:21` will give an error.

The `lookupN` command requires to have the books already loaded via the `addbooks` command first.

### `search` *Bible* *token1* *token2* ... *tokenN* *maxlength*
Search for the given set of tokens on a maximal length of *maxlength* in the given *Bible* edition. Tokens are usually words or set of words.  Currently, tokenization is done via [Strong's numbers](https://en.wikipedia.org/wiki/Strong%27s_Concordance) and read from the modules given in the SWORD library. Not all modules provide the Strong's numbers, for example, SBLGNT does not have this feature.

Using tokens may help checking the text from a different point of view. Example: `search LXX 2744 1722 2962 6` returns 3 occurrences which means that the tokens [2744](https://biblehub.com/greek/2744.htm) (kauchaomai: to boast, to glory, to exult), [1722](https://biblehub.com/greek/2744.htm) (en: in, on, at, by, with, among) and [2962](https://biblehub.com/greek/2962.htm) (kurios: Lord, master, owner) can be found on 6-long tokenlist only three times: twice in Sirach 39:8 (in the tokenlist 846 846 3809 1319 846 2532 1722 3551 1242 2962 2744) and once in Jeremiah 9:22 (in the tokenlist 3592 3004 2962 3361 2744 3588 4680 1722 3588 4678 846 2532 3361 2744 3588 2478 1722 3588 2479 846 2532 3361 2744 3588 4145 1722 3588 4149 846). In Sirach 39:8 the first occurrence is from 2532 till 2744 and the second one begins with 1722 and ends with the token 134 which is the first token in Sirach 39:9 (both list consists of 6 tokens).

The `search` command requires to have the books already loaded via the `addbooks` command first.

### `raw` *Bible* *book* *start* *length*
Show the raw Latin a-y transcription of a passage in the given *book* in the given *Bible* edition, beginning with the *start* position on *length* characters. Examples: `raw LXX Genesis 1 10` gives the first 10 Greek letters of LXX, and `raw LXX Genesis 150792 10` gives the last 10 Greek letters in the same book.

The `raw` command requires to have the books already loaded via the `addbooks` command first.

### `rawN` *Bible* *book* *start* *length*
Put a passage in the given *book* in the given *Bible* edition, beginning with the *start* position on *length* characters, in clipboard N. Example: `raw1 LXX Genesis 1 10` puts the first 10 Greek letters of LXX in clipboard 1.

The `rawN` command requires to have the books already loaded via the `addbooks` command first.

### `minunique1` *Bible*
Search for minimal unique passages in clipboard 1 in the given *Bible* edition.

Assumed that clipboard 1 contains some text, possibly unique in the *Bible* edition. We are searching for all texts that are subtexts (with terminology of computer science: [substrings](https://en.wikipedia.org/wiki/Substring)) of it, but still unique. This may be mandatory when a text from the Old Testament is to be searched in the New Testament, but it is too long to be present as verbatim text.

Example: Assumed that clipboard 1 contains the first 10 Greek letters of LXX, **enarxhepoi** (**εναρχηεποι** with Greek letters). Now `minunique1 LXX` returns two substrings: **xhepo** and **narxhep** which are also unique. (If clipboard 1 does not contain a unique text from the given *Bible* edition, then no output will be given.)

The `minunique1` command requires to have the books already loaded via the `addbooks` command first. This command cannot be used for clipboard 2.

