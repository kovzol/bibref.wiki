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

#### Web version, Windows and macOS versions

The documentation is in progress. Please have a look on the corresponding [GitHub action](https://github.com/kovzol/bibref/blob/master/.github/workflows/build.yml).
