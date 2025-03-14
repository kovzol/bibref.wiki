These pieces of information are collected for programmers and researchers.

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

Also, a file `version` is present that contains the bibref version the cache was created with, and the module version of the Bible edition.

## Building bibref

![build](https://github.com/kovzol/bibref/workflows/build/badge.svg)

This part of the documentation is in progress. Please have a look on the corresponding [GitHub action](https://github.com/kovzol/bibref/blob/master/.github/workflows/build.yml).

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

#### Windows version

bibref can be compiled with the [MSYS2 framework](https://www.msys2.org/), in the [MINGW64 environment](https://www.msys2.org/docs/environments/). One needs to install a few dependencies by using the command
```commandline
pacman -Sy base-devel mingw-w64-x86_64-gcc mingw-w64-x86_64-make  mingw-w64-x86_64-cmake mingw-w64-x86_64-pkgconf \
 mingw-w64-x86_64-boost mingw-w64-x86_64-clang mingw-w64-x86_64-qt6-base mingw-w64-x86_64-qt6-tools \
 mingw-w64-x86_64-qt6-translations mingw-w64-x86_64-qt6-svg mingw-w64-x86_64-readline mingw-w64-x86_64-zlib \
 mingw-w64-x86_64-graphviz
```
Get the source of bibref by issuing: `git clone https://github.com/kovzol/bibref.git`.
Now, these are the commands to build the SWORD library:
```commandline
wget https://www.crosswire.org/ftpmirror/pub/sword/source/v1.9/sword-1.9.0.tar.gz
mkdir orig
cd orig
tar xzf ../sword-1.9.0.tar.gz || true
patch -i ../sword-patch-mingw64.diff -p1
cp ../FindRegex.cmake sword-1.9.0/cmake # avoid use /usr/include on Wine/MSYS2
sed -i 's/2.6.0/3.5.0/' sword-1.9.0/CMakeLists.txt # eliminate some warnings and force newer cmake settings
cd sword-1.9.0
mkdir build
cd build
# Install SWORD in /mingw64 (which is usually C:/msys64/mingw64 on normal installations):
CC=clang CXX=clang++ cmake -DCMAKE_INSTALL_PREFIX=/mingw64 -DSWORD_LINK_LIBRARIES="-lcurl" -G "MinGW Makefiles" ..
mingw32-make install
cd ../../..
```
Finally, to build bibref, you need to enter the following commands:
```commandline
mkdir build
cd build
CC=clang CXX=clang++ cmake -G "MinGW Makefiles" ..
mingw32-make install || true
```
To run bibref, you should type `./bibref`.

The Windows version comes with no [readline](https://tiswww.case.edu/php/chet/readline/rltop.html) support.

#### macOS

At the beginning, get the source of bibref by issuing: `git clone https://github.com/kovzol/bibref.git`.

As next, you will need the [Homebrew subsystem](https://brew.sh/) to install some prerequisites. The prerequisites can then be installed by entering `brew install cmake boost bison m4`.

The Homebrew version of the bison and m4 programs must be available in the user's path before the default versions on macOS, so enter:
```commandline
export PATH="$(brew --prefix bison)/bin:$PATH"
export PATH="$(brew --prefix m4)/bin:$PATH"
```
To build the SWORD library, you need the following:
```commandline
curl -O https://www.crosswire.org/ftpmirror/pub/sword/source/v1.9/sword-1.9.0.tar.gz
tar xzf sword-1.9.0.tar.gz
cd sword-1.9.0
./configure
make
sudo make install
cd ..
```
To build bibref, type:
```commandline
mkdir build
cd build
cmake ..
sudo make install
```
To run bibref, enter `./bibref`.

## BRST language

Statements are defined by using the following grammar (given in a simplified format, for the full version, see the source code: [lexer](https://github.com/kovzol/bibref/blob/master/statements/pbrst.l), [parser](https://github.com/kovzol/bibref/blob/master/statements/pbrst.y)), written in [GNU Bison](https://en.wikipedia.org/wiki/GNU_Bison):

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