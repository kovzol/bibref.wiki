## What is bibref?

[bibref](https://github.com/kovzol/bibref) is a tool that helps discovering internal references in the Bible.
It aims at finding quotations of the [Septuagint](https://en.wikipedia.org/wiki/Septuagint) in the [Greek New Testament](https://en.wikipedia.org/wiki/New_Testament) in a mechanical way.

* A [Quick tutorial](Quick-tutorial) is available.

### Background

The [Bible](https://en.wikipedia.org/wiki/Bible), a book that has been translated into [many languages](https://en.wikipedia.org/wiki/Bible_translations), is maybe the most important book has ever existed. Believers have evidence that it is God's word, written by various people being inspired by God himself.

The Bible has many internal references. Many of them connect the two parts of the Bible: the Old Testament and the New Testament. The books of the Old Testament are usually written in Hebrew, while the books of the New Testament are Greek. A natural question can arise: How can Hebrew texts be cited in the Greek text?

There are several research projects on this, and today it seems to be clear that many authors of the New Testament cited a Greek translation of the Hebrew text, namely the Septuagint, that was widely popular in the first centuries, and still popular in some Christian churches. Many Bible translations, however, mostly use only the Hebrew text as a basis of the Old Testament, because the importance of the Septuagint is not yet widely identified.

### This project

This software project attempts to support finding citations of the Septuagint in the New Testament automatically. The work is based on [The SWORD Project](https://www.crosswire.org/sword/index.jsp).

The bibref package offers several tools that help in comparing the verses of the Septuagint with the verses of the Greek New Testament. The tools consider the texts of full books of the Bible as one unit instead of considering just separated verses. The texts are provided by the SWORD project from the modules [LXX](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=LXX) and [SBLGNT](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=SBLGNT). In the newest versions the module [StatResGNT](https://www.crosswire.org/sword/modules/ModInfo.jsp?modName=StatResGNT) is also supported.

* A detailed [Manual](Manual) is a work in progress.
* See also [Zoltán Kovács's blog](https://matek.hu/zoltan/blog-topics.php?t=b) on steps of the development of bibref.

Some [examples](https://github.com/kovzol/bibref/blob/master/examples) are provided. See also [an incomplete draft (in Hungarian)](https://github.com/kovzol/bibref/blob/master/docs/hu/bibref.pdf) on the purpose of the commands. Also, a work-in-progress database can be found in [docs/common](https://github.com/kovzol/bibref/blob/master/docs/common) which aims at collecting all quotations. (As of January 2025, this database has been obsoleted and the statements in the [statements/SBLGNT](https://github.com/kovzol/bibref/blob/master/statements/SBLGNT) folder are considered official.)