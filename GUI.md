Since March 2024 bibref comes with a graphical user interface that is based on [Qt](https://qt.io/). It is currently available in English, German and Hungarian.

There are multiple platforms provided, available on the project's [Releases](https://github.com/kovzol/bibref/releases) page:

* Microsoft Windows,
* macOS,
* Linux (via flatpak or [Flathub](https://flathub.org/apps/io.github.kovzol.bibref)),
* [offline web application](https://matek.hu/zoltan/bibref-qt/) (since April 2025).

These versions work almost identically, except that the offline web application restricts file operations inside the browser's local storage, and it does not provide some decorations in the menus.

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

The status row gives some immediate feedback by the program on certain user interactions.

## The main menu

The main menu consists of several menus.

### File menu

* **Add books**: In most cases, this is the first action to be taken in the program, to make it possible to work with most of the commands. See also [addbooks](Commands#addbooks).
* **Quit**: Exit the application. See also [quit](Commands#quit). (This option is not present in the offline web application. Instead, the application can be stopped by closing the window or tab in the browser.)

### Edit menu

* **Text 1...**: Put a Greek text in clipboard 1. See also [textN](Commands#textN).
* **Text 2...**: Put a Greek text in clipboard 2. See also [textN](Commands#textN).
* **Latin text 1...**: Put a [Latin text](Glossary#a-z-format) in clipboard 1. See also [latintextN](Commands#latintextN).
* **Latin text 2...**: Put a [Latin text](Glossary#a-z-format) in clipboard 2. See also [latintextN](Commands#latintextN).
* **Nearest 12**: Search for a subtext of clipboard 1 that is the closest possible text to the one in clipboard 2. See also [nearest12](Commands#nearest12).
* **Find 1...**: Search for the text given in clipboard 1 in a Bible edition. See also [findN](Commands#findN).
* **Find 2...**: Search for the text given in clipboard 2 in a Bible edition. See also [findN](Commands#findN).
* **Search...**: Search for a set of tokens on a maximal length in a Bible edition. See also [search](Commands#search).
* **Preferences...**: Set application preferences like the language, the font size used in the application, debug mode in statement analysis, show diagrams as HTML/SVG, using a Koine Greek font when possible, show Greek tooltips in the visual diagrams, or limit the shown amount of characters in the clipboards. Preferences are saved in a dedicated folder as described in the [Qt documentation](https://doc.qt.io/qt-6/qsettings.html#locations-where-application-settings-are-stored).

### Passage menu

* **Lookup...**: Search for a verse in a book in the given Bible edition. See also [lookup](Commands#lookup).
* **Lookup 1...**: Search for a verse in a book in the given Bible edition and put it in clipboard 1. See also [lookupN](Commands#lookupN).
* **Lookup 2...**: Search for a verse in a book in the given Bible edition and put it in clipboard 2. See also [lookupN](Commands#lookupN).
* **Tokens...**: Search for a tokenized verse in a book in the given Bible edition. See also [tokens](Commands#tokens).

### Quotation menu

* **Min. unique 1...**: Search for minimal unique passages in clipboard 1 in a Bible edition. See also [minunique1](Commands#minunique1).
* **Extend...**: Extend the passage to the longest possible [quotation](Glossary#quotation) from another Bible edition. See also [extend](Commands#extend).
* **Get refs...**: Search for references on a passage in another Bible edition. See also [getrefs](Commands#getrefs).
* **Statement...**: Start the [Statement Editor](GUI#The-Statement-Editor) in another window.

### Raw menu

* **Raw...**: Show the [a-z transcription](Glossary#a-z-format) of a positioned text in a given book. See also [raw](Commands#raw).
* **Raw 1...**: Put the a-z transcription of a positioned text in a given book in clipboard 1. See also [rawN](Commands#rawN).
* **Raw 2...**: Put the a-z transcription of a positioned text in a given book in clipboard 2. See also [rawN](Commands#rawN).

### Help menu

* **About bibref...**: Show a short description of the program. On Linux and Windows, the version number of the GUI is also shown.
* **Quick tutorial...**: Show the [Quick tutorial](Quick-tutorial).
* **Wiki...**: Show some help on a new page in the default web browser.
* **Show available Bibles...**: Give a list of the Bible modules that are currently available via the SWORD library. All of these modules can be queried via the [lookup](Commands#lookup) command, but only a few (namely: LXX, SBLGNT and StatResGNT) can be searched via the rest of the commands.
* **Start bibref in a web terminal...**: Open the default web browser and navigate to an online version of bibref. Note that this may take a couple of seconds, depending on your browser and your operating system.
* **About SWORD...**: Show the version of the SWORD library being used by bibref.
* **About Qt...**: Show the version of the Qt framework being used by bibref.
* **Technical information...**: Show additional information on the underlying libraries being used in bibref.

## The Statement Editor

<img width="880" alt="image" src="https://github.com/user-attachments/assets/f0ca457b-d97d-4abc-84db-538177f47fd7" />

The Statement Editor window consists of three parts (from top to bottom):

* The statement menu
* The editor area
* The status row

An explanation of the options of the statement menu can be found below.

The editor area shows the currently edited statement with syntax highlighting. Basic text editing features are supported with simple text search (by pressing `Ctrl-F`, `F3` or `Shift-F3` on most operating systems, or their counterparts, accordingly).

The status row shows the current row and column position of the cursor (Row and Col).

## The statement menu

### File menu

* **New**: The editor area is cleared. Note that the text in the area cannot be recovered.
* **Open...**: Open a statement from file. Currently, two folders are provided: the SBLGNT and StatResGNT folders. They contain statements in correspondence with the given Bible edition and the LXX module.
* **Save As...**: Save the edited statement to a file.

### Prove menu

* **Parse**: Parse the statement in the editor area, open a popup dialog window, and give a short summary of the number successful checks of the line-by-line analysis, and also give the number of warnings and errors.

<img width="652" height="259" alt="image" src="https://github.com/user-attachments/assets/98acfed6-4b0f-4e00-8b58-29630158e745" />

  If there are no errors, the following options are shown:

  - **Visualize**: Show a [visual diagram](Statement-diagrams) of the statement in a separate window:

  <img width="460" height="305" alt="image" src="https://github.com/user-attachments/assets/a6351c98-eaee-453f-a7d1-448fbe41e923" />

  - **Export graph**: Open a new page in the default web browser and use an [online GraphViz service](https://dreampuf.github.io/GraphvizOnline/?engine=dot#digraph%20%7B%0A%20nodesep%3D0.1%3B%0A%20node%20%5Bshape%3Dbox%2Ccolor%3D%22%23c0c0c0%22%2Cstyle%3Dfilled%2Cheight%3D0.4%2Cwidth%3D0.4%2Cfontsize%3D14%5D%3B%0A%20subgraph%20cluster_OT1%20%7B%0A%20%20tooltip%3D%22%20%22%3B%20style%3Dfilled%3B%20color%3Dtransparent%3B%20fillcolor%3D%22%23ffff80%3Awhite%22%3B%0A%20%20edge%20%5Barrowhead%3Dnone%2Cminlen%3D0%2Ctooltip%3D%22%20%22%5D%3B%0A%20%20otlabel1%20%5Blabel%3D%22Psalms%20101%3A26%22%2Ccolor%3Dtransparent%2Ctooltip%3D%22%20%22%5D%3B%0A%20%20i5%20%5Blabel%3D209%2Cfillcolor%3D%22%23008000%22%2Cfontcolor%3Dgold%2Ctooltip%3D%22katarxassykyriethnghneuemelivsaskaiergatvnxeirvnsoyeisinoioyranoiaytoiapoloyntaisydediameneiskaipantesvsimationpalaivuhsontaikaivseiperibolaionallajeisaytoyskaiallaghsontaisydeoaytoseikaitaethsoyoykekleicoysin%22%5D%3B%0A%20%20i5%3B%0A%20%20otlabel1-%3Ei5%20%5Bstyle%3Dinvis%5D%3B%0A%20%7D%0A%20subgraph%20cluster_NT%20%7B%0A%20%20tooltip%3D%22%20%22%3B%20style%3Dfilled%3B%20color%3Dtransparent%3B%20fillcolor%3D%22%2380ffff%3Awhite%22%3B%0A%20%20edge%20%5Barrowhead%3Dnone%2Cminlen%3D0%2Ctooltip%3D%22%20%22%5D%3B%0A%20%20ntlabel%20%5Blabel%3D%22Hebrews%201%3A10%2B3%22%2Ccolor%3Dtransparent%2Ctooltip%3D%22%20%22%5D%3B%0A%20%20nt0%20%5Blabel%3D11%2Cfontcolor%3D%22%23eeeeee%22%2Cfillcolor%3D%22%239999ff%22%2Ctooltip%3D%22ueoslalhsas%22%5D%3B%0A%20%20nt1%20%5Blabel%3D842%2Cfontcolor%3D%22%23aaaaaa%22%2Cfillcolor%3Dwhite%2Ctooltip%3D%22%20%22%5D%3B%0A%20%20nt2%20%5Blabel%3D3%2Cfontcolor%3D%22%23eeeeee%22%2Cfillcolor%3D%22%239999ff%22%2Ctooltip%3D%22kai%22%5D%3B%0A%20%20nt3%20%5Blabel%3D217%2Ctooltip%3D%22sykatarxaskyriethnghneuemelivsaskaiergatvnxeirvnsoyeisinoioyranoiaytoiapoloyntaisydediameneiskaipantesvsimationpalaivuhsontaikaivseiperibolaionelijeisaytoysvsimationkaiallaghsontaisydeoaytoseikaitaethsoyoykekleicoysin%22%2Ccolor%3Dblack%2Cfillcolor%3D%22%23008700%22%2Cfontcolor%3Dwhite%5D%3B%0A%20%20nt0-%3Ent1-%3Ent2-%3Ent3%3B%0A%20%20ntlabel-%3Ent0%20%5Bstyle%3Dinvis%5D%3B%0A%20%7D%0A%20nt3-%3Ei5%20%5Barrowhead%3Dvee%2Ctooltip%3D%22%20%22%2Cheadlabel%3D%226%25%22%2Cfontcolor%3Dred%2Clabeldistance%3D3%2Cfontsize%3D12%2Cheadtooltip%3D%22%20%22%2Cconstraint%3D0%2Ccolor%3D%22%23008000%22%5D%3B%0A%20ntlabel-%3Eotlabel1%20%5Bstyle%3Dinvis%5D%3B%0A%7D%0A) to show the exported [GraphViz](https://graphviz.org) code and its graphical output. Note that this export gives more details about the sentence (unless HTML/SVG diagrams are enabled), because the diagram in the **Visualize** window cannot show the contents of the displayed fragments (only their lengths are shown).

  - **Show Details...**: Extend the dialog window and show a quick overview of the line-by-line analysis by providing its full output.
    <img width="652" height="374" alt="image" src="https://github.com/user-attachments/assets/49d9ea9b-17fc-4409-b154-ed8c110fc62b" />

    The analysis can be hidden by choosing **Hide Details...**.
  - **Back to Editor**: Close the popup dialog window.

* **Analyse**: Open a window that shows a detailed view of the line-by-line analysis of the statement:
  
  ![image](https://github.com/user-attachments/assets/a2f4d3da-f33c-4393-b7be-98c80da60411)

  The view shows the information in columns. When a message is hovered with the mouse, a detailed description will be shown. When clicking on the `>` button, the cursor will be moved to the corresponding character in the Statement Editor and the full row before it will be selected.

### Help menu

* **Wiki...**: Show some help on a new page in the default web browser.