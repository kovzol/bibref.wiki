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
In the three folders there are files with extensions `.book`, `.tokens` and `.verses`. The first type contains the books of the Bible edition in [a-y](Glossary#a-y-format) format. The second type contains the tokens as integers, separated by space characters. The third type contain the indexes in the following format: each line consists of 5 entries that are separated by space characters (`verse a-y-start a-y-end token-start token-end`) where

* `verse` is a standard passage entry like `1:1`
* `a-y-start` is the position of the first letter of the verse in the `.book` file (started with 0)
* `a-y-end` is the position of the last letter of the verse in the `.book` file
* `token-start` is the position of the first token of the verse in the `.tokens` file (started with 0)
* `token-end` is the position of the last token of the verse in the `.tokens` file