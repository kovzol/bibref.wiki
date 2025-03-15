## pbrst-cli

The command line tool `pbrst-cli` is a direct interface to analyze a [statement](Statements) without running the bibref program. Its purpose is to perform the analysis for a single file, or, by calling it from external scripts, to multiple files.

Since `pbrst-cli` is a tool for advanced users, it requires building it from source.

### Building

Before building the tool, you need to install the same prerequisites 

The following commands are required to build `pbrst-cli`:
```commandline
git clone https://github.com/kovzol/bibref.git
cd statements
make
```
A quick summary for the usage of the tool can be run by issuing `./pbrst-cli -h`. It gives the following output:
```
pbrst-cli [options] [input.brst], a command line brst parser
Options:
 -h     this help
 -d     switch debug mode on
 -c     colorize output
 -g     show only graphviz output
 -r     correct raw positions
 -D     correct differings
 -C     correct coverings
 -v     correct versification from KJV to LXX
 -u     show BRST dump
 -U     show only BRST dump
```
The options have the following meaning:

* `-d` adds verbosity to the analysis, including debug messages of the bison/flex parsing step.
* `-c` colorizes some parts of the analysis.
* `-g` omits all information given in the analysis, only the created GraphViz output is shown.


### 