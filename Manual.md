## Background

The bibref project has been started in 2020 declaring reproducible research as its highest priority. Therefore, freely available Bible texts, free databases and open source tools were considered as the main parts of the project, at the very beginning. An earlier tool, [lxx](https://github.com/kovzol/lxx) has existed already since 2018, based on a different algorithm.

Reproducibility meant that a command line driven approach is a requirement. Hence, bibref is mainly a command based tool. Its first versions were available only via a command line interface. The newest version provides a graphical user interface (GUI), but the command based concept is still important.

* The available [Commands](Commands) are listed on a dedicated page.

Visualization of research results is a second priority of the program. To obtain useful graphs and other data, it is possible to use the GUI or the command line interface as well.

## Graphical user interface

![A bibref version based on the Qt graphical framework](https://github.com/kovzol/bibref/raw/master/bibref-qt.png)

Most users may be interested in the graphical user interface (GUI) which is available on Windows, macOS and Linux. The newest version can be downloaded at the [Releases](https://github.com/kovzol/bibref/releases) page.

* Read more on the [GUI](GUI).

## Terminal based user interface

![A bibref version based on jquery.terminal](https://github.com/kovzol/bibref/raw/master/jt-demo.png)

Researchers may be interested in a terminal based interface, being available on Windows, macOS, Linux and the web. Currently, the web based interface is the simplest variant that can be immediately used online in the following versions:

* [Autocomplete with mouse](https://matek.hu/zoltan/bibref/index-jt.html)
* [Double-tab, no mouse](https://matek.hu/zoltan/bibref/index-jt-dt.html)
* [Simple](https://matek.hu/zoltan/bibref/index-midi.html)
* [Minimalistic](https://matek.hu/zoltan/bibref/index-minimal.html)

The web based version has some limitations in speed and the available memory, that is, complex queries may be slow or impossible to evaluate.

Linux users may install the terminal based version here:

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/bibref)

Windows and macOS users need to [compile bibref](Technical-details#Building-bibref) on their own if they would like to use the terminal natively.

## Authors and copyright

See the [Authors](Authors) page.