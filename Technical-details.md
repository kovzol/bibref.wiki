## Indexing the Bible editions

After using the `addbooks` command for the first time (it takes a couple of seconds), a folder named `bibref-addbooks-cache` will be created in the current working directory to speed up the next startup of this command. In some versions of bibref, this process has been done in advance, for example, on Windows and on Mac.

In some cases, if there is a new version of a module in the SWORD database, it may be necessary to remove the folder `bibref-addbooks-cache` and have it recreated by the program. This folder has the following structure:
```
.
└── bibref-addbooks-cache
    ├── LXX
    ├── SBLGNT
    └── StatResGNT
```
In the three folders there are files with extensions `.book`, `.tokens` and `.verses`. The first type contains the books of the Bible edition in [a-z](Glossary#a-z-format) format. The second type contains the tokens as integers, separated by space characters. The third type contain the indexes in the following format: each line consists of 5 entries that are separated by space characters (`verse a-z-start a-z-end token-start token-end`) where

* `verse` is a standard passage entry like `1:1`
* `a-z-start` is the position of the first letter of the verse in the `.book` file (started with 0)
* `a-z-end` is the position of the last letter of the verse in the `.book` file
* `token-start` is the position of the first token of the verse in the `.tokens` file (started with 0)
* `token-end` is the position of the last token of the verse in the `.tokens` file

## Building bibref

![build](https://github.com/kovzol/bibref/workflows/build/badge.svg)

### GUI version

We provide some [hints](https://github.com/kovzol/bibref/blob/master/qt/README.md) to help you build the graphical user interface.

### Terminal based versions

#### Debian and Ubuntu Linux

The following commands should be entered on command line:
```commandline
sudo apt install libsword-common libsword-dev libreadline-dev libboost-dev libboost-filesystem-dev \
 git cmake build-essential pkg-config bison flex
git clone https://github.com/kovzol/bibref.git
cd bibref
mkdir build
cd build
cmake ..
make
make install || true
```

Finally enter the command
```commandline
./bibref -c
```
to start the program with a user friendly command line interface (with colors). The option `-h` gives you the full list of the available command line arguments.

#### Web version

Before building the web version, you need to build the native Linux version (see above). Then run: `echo quit | ./bibref -a` to create the database cache.

Now, you need to install [emscripten](https://emscripten.org), a C/C++ cross-compiler for the web, and activate it:
```commandline
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 4.0.3
./emsdk activate 4.0.3
cd ..
. emsdk/emsdk_env.sh
```
In addition, you need to download and compile the SWORD library for the web:
```commandline
git clone https://github.com/kovzol/crosswire-sword-mirror
cd crosswire-sword-mirror
mkdir build
cd build
emcmake cmake -DSWORD_BUILD_UTILS=No -DSWORD_BUILD_EXAMPLES=No -DLIBSWORD_LIBRARY_TYPE=Static ..
make sword_static
make install
cd ../..
```
Then, you need to cross-compile bibref for the web:
```commandline
mkdir build-wasm
cd build-wasm
emcmake cmake .. -DBIBREF_ADDBOOKS_CACHE_FOLDER=../bibref-addbooks-cache
yes | make
make install
```
Now you will have all files that needed for the HTML version in the folder `html-output`.

#### Windows and macOS versions

The documentation is in progress. Please have a look on the corresponding [GitHub action](https://github.com/kovzol/bibref/blob/master/.github/workflows/build.yml).

## BRST language

Statements are defined by using the following grammar (given in a simplified format, for the full version, see the source code), written in [GNU Bison](https://en.wikipedia.org/wiki/GNU_Bison):

```
brst_stmt
    : STATEMENT opt_identifier CONNECTS nt_passage WITH ot_passages BASED ON stmt_basis opt_period;

stmt_basis
    : introductions | introductions MOREOVER fragments | fragments | NO EVIDENCE;

opt_identifier
    : | NAME | AZLITERAL;

nt_passage
    : nt_edition nt_book passage;

nt_edition
    : SBLGNT | STATRESGNT ;

nt_book
    : MATTHEW | MARK | LUKE | JOHN | ACTS | ROMANS | I_CORINTHIANS | II_CORINTHIANS |
        GALATIANS | EPHESIANS | PHILIPPIANS | COLOSSIANS | I_THESSALONIANS | II_THESSALONIANS |
        I_TIMOTHY | II_TIMOTHY | TITUS | PHILEMON | HEBREWS | JAMES | I_PETER | II_PETER |
        I_JOHN | II_JOHN | III_JOHN | JUDE | REVELATION_OF_JOHN ;

ot_passages
    : ot_passage | ot_passage AND ot_passages;

ot_passage
    : ot_edition ot_book passage;

ot_edition
    : LXX;

ot_book
    : GENESIS | EXODUS | LEVITICUS | NUMBERS | DEUTERONOMY | JOSHUA | JUDGES | RUTH |
        I_SAMUEL | II_SAMUEL | I_KINGS | II_KINGS | I_CHRONICLES | II_CHRONICLES |
        EZRA | NEHEMIAH | ESTHER | JOB | PSALMS | PROVERBS | ECCLESIASTES |
        SONG_OF_SOLOMON | ISAIAH | JEREMIAH | LAMENTATIONS | EZEKIEL | DANIEL | HOSEA |
        JOEL | AMOS | OBADIAH | JONAH | MICAH | NAHUM | HABAKKUK | ZEPHANIAH |
        HAGGAI | ZECHARIAH | MALACHI;

passage
    : verse opt_raw_position;

verse
    : VERSE
        | VERSE VERSE
        | VERSESTART VERSE
        | VERSESTART VERSEEND
        | VERSE VERSEEND
        ;

opt_raw_position
    : | RAWPOSITION;

introductions
    : introduction | introduction AND introductions;

introduction
    : INTRODUCTION passage A_Z FORM AZLITERAL opt_introduction_explanations;

opt_introduction_explanations
    : | opt_that introduction_explanations;

opt_that
    : | THAT;

introduction_explanations
    : introduction_explanation | introduction_explanation ALSO introduction_explanations;

introduction_explanation
    : DECLARES A QUOTATION WITH STRING
        | IDENTIFIES THE SOURCE WITH STRING;

fragments
    : fragments_description
        PROVIDING AN OVERALL COVER OF APPROXNUM;

fragments_description
    : fragment | fragment AND fragments_description;

fragment
    : FRAGMENT passage A_Z FORM AZLITERAL
        MATCHES ot_passage A_Z FORM AZLITERAL opt_unique
        difference_description;

difference_description
    : VERBATIM | DIFFERING BY APPROXNUM;

opt_unique
    : | UNIQUE IN OLD TESTAMENT;

opt_period
    : | PERIOD;
```

Currently, only canonical books of the Bible are supported in the language.