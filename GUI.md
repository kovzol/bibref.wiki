Since March 2024 bibref comes with a graphical user interface that is based on [Qt](https://qt.io/). It is currently available in English and Hungarian.

## The main application window

![The main application window](https://github.com/kovzol/bibref/blob/master/bibref-qt.png)

The main window consists of four parts (from top to bottom):

* The main menu
* The clipboards
* The output window
* The status row

An explanation of the options of the main menu can be found below.

The two clipboards play an important role in the program. They can contain shorter or longer Greek texts, without punctuation, spaces and diacritics. For simplicity (for non-researchers), the clipboards are displayed also with Latin characters. An automated comparison based on the [Jaccard distance](https://github.com/kovzol/bibref/wiki/Commands#jaccard12) is immediately computed.

The output window shows the output of the commands that can be called from the menu system.

## The main menu

The main menu consists of several menus.

### File menu

* **Add books**: In most cases, this is the first action to be taken in the program, to make it possible to work with most of the commands. See also [addbooks](Commands#addbooks).
* **Quit**: Exit the application. See also [quit](Commands#quit).

### Edit menu

* **Text 1...**: Put a Greek text in clipboard 1. See also [textN](Commands#textN).
* **Text 2...**: Put a Greek text in clipboard 2. See also [textN](Commands#textN).
* **Latin text 1...**: Put a [Latin text](Glossary#a-z-format) in clipboard 1. See also [latintextN](Commands#latintextN).
* **Latin text 2...**: Put a [Latin text](Glossary#a-z-format) in clipboard 2. See also [latintextN](Commands#latintextN).
* **Find 1...**: Search for the text given in clipboard 1 in a Bible edition. See also [findN](Commands#findN).
* **Find 2...**: Search for the text given in clipboard 2 in a Bible edition. See also [findN](Commands#findN).
* **Search...**: Search for a set of tokens on a maximal length in a Bible edition. See also [search](Commands#search).
* **Preferences...**: Set application preferences like the font size used in the application, or debug mode.

### Passage menu

* **Lookup...**: Search for a verse in a book in the given Bible edition. See also [lookup](Commands#lookup).
* **Lookup 1...**: Search for a verse in a book in the given Bible edition and put it in clipboard 1. See also [lookupN](Commands#lookupN).
* **Lookup 2...**: Search for a verse in a book in the given Bible edition and put it in clipboard 2. See also [lookupN](Commands#lookupN).
* **Tokens...*: Search for a tokenized verse in a book in the given Bible edition. See also [tokens](Commands#tokens).

### Quotation menu

* **Min. unique 1...**: Search for minimal unique passages in clipboard 1 in a Bible edition. See also [minunique1](Commands#minunique1).
* **Extend...**: Extend the passage to the longest possible quotation from another Bible edition. See also [extend](Commands#extend).
* **Get refs...**: Search for references on a passage in another Bible edition. See also [getrefs](Commands#getrefs).
* **Statement...**: Start the [Statement Editor](GUI#The-Statement-Editor) in another window.

### Raw menu

* **Raw...**: Show the [a-z transcription](Glossary#a-z-format) of a positioned text in a given book. See also [raw](Commands#raw).
* **Raw 1...**: Put the [a-z transcription](Glossary#a-z-format) of a positioned text in a given book in clipboard 1. See also [rawN](Commands#rawN).
* **Raw 2...**: Put the [a-z transcription](Glossary#a-z-format) of a positioned text in a given book in clipboard 2. See also [rawN](Commands#rawN).

### Help menu

* **About bibref...**: Show a short description of the program. On Linux and Windows, the version number of the GUI is also shown.
* **Quick tutorial...**: Show the [Quick tutorial](Quick-tutorial).
* **Show available Bibles...**: Give a list of the Bible modules that are currently available via the SWORD library. All of these modules can be queried via the [lookup](Commands#lookup) command, but only a few (namely: LXX, SBLGNT and StatResGNT) can be searched via the rest of the commands.
* **Start bibref in a web terminal...**: Open the default web browser and navigate to an online version of bibref. Note that this may take a couple of seconds, depending on your browser and your operating system.
* **About SWORD...**: Show the version of the SWORD library being used by bibref.
* **About Qt...**: Show the version of the Qt framework being used by bibref.

## The Statement Editor