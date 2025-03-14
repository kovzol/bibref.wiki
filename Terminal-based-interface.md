## The web version

In the following we refer to the [Double-tab, no mouse](https://matek.hu/zoltan/bibref/index-jt-dt.html) web interface of bibref.

![Terminal based interface demo](https://github.com/kovzol/bibref/raw/master/jt-demo.png)

Inputs can be typed after the `>` prompt. Keywords like [commands](Commands) and names of Bible editions and books are highlighted during typing. Pressing `TAB` in the middle of typing a keyword will result in either finishing the keyword or showing a list of possible endings for the typed input. As usual in terminal based software, the input must be entered by pressing the `ENTER` key.

The output is usually quickly computed, but for some operations, the computation may take a while. For the time of computation the browser may be unresponsive and ask you to decide if the computation should be terminated.

### Example

We lookup Psalm 117 in the Old Testament and try to find if it has a connection to the New Testament. Note that Psalm 117 is numbered differently than in other Bible editions (here with 116). We refer to [the shortest psalm](https://en.wikipedia.org/wiki/Psalm_117) in the book of Psalms.

```
> lookup LXX Psalms 116:1
αλληλουια αινειτε τον κυριον παντα τα εθνη επαινεσατε αυτον παντες οι λαοι
> lookup LXX Psalms 116:2
οτι εκραταιωθη το ελεος αυτου εφ ημας και η αληθεια του κυριου μενει εις τον αιωνα
> getrefs StatResGNT LXX Psalms 116
LXX Psalms 116:1+36 116:1-18 = StatResGNT Romans 15:11+38 15:11-21 (length=9, pos1=137244, pos2=30321)
LXX Psalms 116:2+34 116:2-22 = StatResGNT Galatians 2:5+34 2:5-26 (length=11, pos1=137305, pos2=2210)
LXX Psalms 116:2+34 116:2-22 = StatResGNT Romans 3:7+4 3:7-75 (length=11, pos1=137305, pos2=5469)
LXX Psalms 116:2+30 116:2-25 = StatResGNT John 14:6+26 14:6-43 (length=12, pos1=137301, pos2=48531)
LXX Psalms 116:2+30 116:2-25 = StatResGNT John 1:17+29 1:17-22 (length=12, pos1=137301, pos2=1008)
LXX Psalms 116:1+46 116:1 = StatResGNT Romans 15:11+51 15:11 (length=17, pos1=137254, pos2=30334)
LXX Psalms 116:2+45 116:2 = StatResGNT I_Peter 1:25+8 1:25-39 (length=22, pos1=137316, pos2=2131)
Finished
```
For a detailed explanation we refer to the commands [lookup](Commands#lookup) and [getrefs](Commands#getrefs).

The outputs (and also the inputs) can be copied to another program by selecting them with the mouse and using the usual way of the operating system to copy and paste them into a different window. The previous inputs, including earlier sessions of the program, can be retrieved by the `↑` key (also, the `↓` can be used to navigate in the input history). Similarly to other terminal based software, the shortcut `Ctrl-R` can search for a text in previous inputs. These features are provided by the [jquery.terminal](https://terminal.jcubic.pl/) library.