These pieces of information are collected for programmers and researchers.

## SWORD modules

bibref uses the [SWORD library](https://www.crosswire.org/sword/index.jsp) to display passages from Bible editions quickly, and to use them to work with an [internal database](Indexing-the-Bible-editions) later, which is then maintained independently by bibref.

In general, SWORD modules can be stored in a system-wide folder (this is usually maintained by SWORD's own command line tools or via its API), or stored in the user's home folder. bibref has no write access to the system-wide folder, therefore, it tries to create such a folder for the current user on startup. If there is already such a folder (this means: `~/.sword` on macOS, Linux and [Windows/MSYS2](https://msys2.org); and something like `C:\Users\Joe\AppData\Roaming\.sword` on Windows, here `Joe` is the user name for the current user), then bibref leaves it as is and nothing will be installed (or overwritten). Therefore, if you already have a SWORD installation with other software, you need to install all required modules by yourself. (bibref currently has extra support for the modules LXX, SBLGNT and StatResGNT.)

If you do not have any SWORD modules installed in the current user's home folder, then bibref will create that folder.

In many cases, you do not need to have any SWORD modules installed unless you want to use the [lookup](Commands#lookup) command. On the other hand, if the internal database is removed or not found, it must be recreated by bibref when issuing the [addbooks](Commands#addbooks) command (explicitly or implicitly). Recreating a cache always requires that the corresponding SWORD module is present.

If your Windows system has an MSYS2 installation and you start bibref inside it, the program will look for the available SWORD modules in the `~/.sword` folder. To make sure that the Windows version of bibref finds the SWORD modules in a folder like `C:\Users\Joe\AppData\Roaming\.sword`, you need to start the program outside the MSYS2 installation, that is, either by double-clicking on it, or starting it from `cmd.exe` or another terminal that is independent from the MSYS2 system. (In such cases, however, you need to make sure that the required DLLs and some other prerequisites are on the path, that is, they may need to be copied in the same folder. To learn more on this, have a look at the .zip file provided in the [Releases](https://github.com/kovzol/bibref/releases) section.)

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

## Semantic check of statements

During a line-by-line analysis, the following checks are performed:

1. The length matches to the interval given in the parenthesis.
2. The Bible passage is defined correctly, it points to an existing passage.
3. The raw position (given in parenthesis) is defined correctly, it points to an existing passage.
4. The Bible passage and the raw position match.
5. The Bible passage defined in the introduction matches to the given a-z form.
6. The textual expression mentioned in the explanation of the introductory text is present in the introduction.
7. The New Testament passage defined in the fragment matches to the given a-z form.
8. The Old Testament passage defined in the fragment matches to the given a-z form.
9. The Jaccard difference given between two fragments is given correctly.
10. The Old Testament passage is not unique, there are multiple occurrences.
11. The Old Testament passage is unique, this is the only occurence in the given Bible edition.
12. Percentual rate of coverage of the New Testament passage was computed correctly.
13. The New Testament introductory texts and fragments do not overlap.
14. The New Testament headline covers all fragments that are defined later.
15. The Old Testament headline passage has least one fragment from the specified book.
16. The Old Testament headline covers all fragments that are defined later.
17. The Old Testament fragments do not overlap.

Certain checks may be done multiple times (if there are more Old Testament headlines, more introductory texts in the New Testament, or more fragments).

In some cases, bibref recommends minor improvements on the statement:

1. You may want to add the length of the interval as a second parameter in the parenthesis to display a clear correspondence of the parts of the text.
2. The passage in the Old Testament is unique. You may want to mention this fact to highlight this property of the text.
3. The New Testament headline covers a wider text interval than the union of the fragments. If the content is longer than the fragments, then this is not a problem, but you may want to check if the headline should be shortened.
4. The Old Testament headline covers a wider text interval than the union of the fragments. If the content is longer than the fragments, then this is not a problem, but you may want to check if the headline should be shortened.

If the statement has a semantical error, bibref shows one of the following errors:

1. The length, given as the second parameter in parenthesis, describes a different quantity than the first parameter (which is an interval). Auto-resolution will change the length according to the interval length.
2. The Bible passage and the raw position (given in parenthesis) are controversial, they do not define the same text. Auto-resolution will fix the raw position to match the passage.
3. The Bible passage and the raw position (given in parenthesis) do not define the same text, since the Bible passage is defined incorrectly.
4. There is an Old Testament book given among the fragments that was not introduced in the headline, or the given headline interval is too narrow.
5. The Bible passage defined in the introduction does not match to the a-z form defined later, they differ.
6. A textual expression was mentioned in the explanation of an introductory text, but it cannot be found in the introduction.
7. The Bible passage defined in the New Testament fragment does not match to the a-z form defined later, they differ.
8. The Bible passage defined in the Old Testament fragment does not match to the a-z form defined later, they differ.
9. The Jaccard difference given between two fragments is given incorrectly. Auto-resolution will change the number to the correct value.
10. It is stated that the Old Testament passage is unique, but in reality it is not.
11. Percentual rate of coverage of the New Testament passage was computed incorrectly. Auto-resolution will change the number to the correct value.
12. It is not allowed to define passages that overlap. Here, an introductory passage from the New Testament overlaps a fragment interval.
13. It is not allowed to define passages that overlap. Here, two introductory passages from the New Testament overlap each other.
14. The New Testament headline passage must cover all non-introductory fragments.
15. The Old Testament headline passage must contain at least one fragment from the specified book.
16. The Old Testament headline passage must cover all non-introductory fragments.
17. It is not allowed to define passages that overlap. Here, two passages from the Old Testament overlap each other.
18. The Bible passage is defined incorrectly.
19. The raw position (given in parenthesis) is defined incorrectly.
20. The statement contains a non-identifiable character.
21. The statement contains a string that is not closed with an apostrophe or a quotation mark.
22. The statement cannot be fully parsed because it is syntactically incorrect.

These lists above is a copy of the content of the file [qt/descriptions.h](https://github.com/kovzol/bibref/blob/master/qt/descriptions.h). These explanatory texts are shown in the [GUI](GUI) version in the Analyze window as a tooltip for shorter messages that are displayed also in the terminal based versions with a short reference to the message number, beginning with an I (info), W (warning) or E (error).

## Building bibref

![build](https://github.com/kovzol/bibref/workflows/build/badge.svg)

This part of the documentation is in progress. Please have a look on the corresponding [GitHub action](https://github.com/kovzol/bibref/blob/master/.github/workflows/build.yml).

Note: Building bibref from source has the advantage that arbitrary SWORD modules can be used for the [lookup](Commands#lookup) command. On the other hand, the index database (for instance, to support the commands [lookupN](Commands#lookupN)) will always be created only for the modules LXX, SBLGNT and StatResGNT when issuing an [addbooks](Commands#addbooks) command. The packaged versions (provided among the [Releases](https://github.com/kovzol/bibref/releases)) usually include only these modules and the KJV edition.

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

##### Building SWORD via emscripten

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
svn co https://crosswire.org/svn/sword/trunk/ sword
git clone https://github.com/kovzol/crosswire-sword-mirror
cp -a crosswire-sword-mirror/src/utilfuns/zlib sword/src/utilfuns
cd sword
mkdir build
cd build
emcmake cmake -DSWORD_BUILD_UTILS=No -DSWORD_BUILD_EXAMPLES=No -DLIBSWORD_LIBRARY_TYPE=Static -DCMAKE_CXX_FLAGS=-sUSE_ZLIB ..
yes | make sword_static
make install
cd ../..
```
##### Building bibref via emscripten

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
make
sudo make install
```
To run bibref, enter `./bibref`.

### Web version with GUI (Qt)

Before building the web version, you need to build the native Linux version (see above). Then run: `echo quit | ./bibref -a` to create the database cache. (This step is the same as above for the web version without GUI.)

#### Building SWORD via emscripten

Now, you need to install [emscripten](https://emscripten.org), a C/C++ cross-compiler for the web, and activate it:
```commandline
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 3.1.70
./emsdk activate 3.1.70
cd ..
. emsdk/emsdk_env.sh
```
Note that the Emscripten version needs to be the same as recommended in [Qt's WebAssembly reference](https://doc.qt.io/qt-6/wasm.html), here we use version 3.1.70 which is the requirement for Qt 6.9.
Now, you need to download and compile the SWORD library for the web:
```commandline
svn co https://crosswire.org/svn/sword/trunk/ sword
git clone https://github.com/kovzol/crosswire-sword-mirror
cp -a crosswire-sword-mirror/src/utilfuns/zlib sword/src/utilfuns
cd sword
mkdir build
cd build
emcmake cmake -DSWORD_BUILD_UTILS=No -DSWORD_BUILD_EXAMPLES=No -DLIBSWORD_LIBRARY_TYPE=Static -DCMAKE_CXX_FLAGS=-sUSE_ZLIB ..
yes | make sword_static
make install
cd ../..
```
#### Creating the translation files

Enter
```commandline
cd qt
lupdate -tr-function-alias QT_TRANSLATE_NOOP=TR mainwindow.cpp statementwindow.cpp editor.cpp -ts hu.ts
cd ..
```

#### Building bibref via Qt and emscripten

[Install](https://www.qt.io/download-dev) a recent Qt (in the example below, 6.9.0) in the folder `~/Qt` by adding WebAssembly support (multi-threaded). We assume that Linux is used for the process.

Now, you can cross-compile bibref-qt for the web:
```commandline
cd qt
mkdir build-wasm
cd build-wasm
~/Qt/6.9.0/wasm_multithread/bin/qt-cmake -DBIBREF_ADDBOOKS_CACHE_FOLDER=../../bibref-addbooks-cache ..
# Alternatively:
# cmake -DCMAKE_TOOLCHAIN_FILE=~/Qt/6.9.0/wasm_multithread/lib/cmake/Qt6/qt.toolchain.cmake \
#  -DBIBREF_ADDBOOKS_CACHE_FOLDER=../../bibref-addbooks-cache ..
make
make install
```
As a result, you will have all files that needed for the HTML version in the folder `html-output`.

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