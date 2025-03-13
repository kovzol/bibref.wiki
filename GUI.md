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
