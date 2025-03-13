bibref can visualize correspondences between Old Testament and New Testament passages, by using a diagram, based on the [GraphViz](https://graphviz.org).

## Example 1

For example, the following [statement](Statements) connects the Gospel of Matthew and two Old Testament books, II Samuel and Micah:
```
Statement Matthew-2,6 connects
 StatResGNT Matthew 2:6 (2612-2726, length 115) with
 LXX II_Samuel 5:2+95 5:2-33 (13368-13395, length 28) and
 LXX Micah 5:1 5:1-79 (6563-6627, length 65) based on
  introduction 2:5 2:5 (2548-2611, length 64) a-z form oideeipanaytvenbhuleemthsioydaiasoytvsgargegraptaidiatoyprofhtoy that
   declares a quotation with 'γαρ γεγραπται' also
   identifies the source with 'δια του προφητου' moreover
  fragment 2:6 2:6-103 (2612-2623, length 12) a-z form kaisybhuleem
   matches LXX Micah 5:1 5:1-132 (6563-6574, length 12) a-z form kaisybhuleem
    unique in Old Testament
    verbatim and
  fragment 2:6+36 2:6-41 (2648-2685, length 38) a-z form entoishgemosinioydaejsoygarejeleysetai
   matches LXX Micah 5:1+45 5:1-65 (6608-6641, length 34) a-z form enxiliasinioydaeksoymoiejeleysetai
    unique in Old Testament
    differing by 37.84% and
  fragment 2:6+88 2:6 (2700-2726, length 27) a-z form poimaneitonlaonmoytonisrahl
   matches LXX II_Samuel 5:2+95 5:2-33 (13368-13395, length 28) a-z form poimaneistonlaonmoytonisrahl
    differing by 7.41% and
  fragment 2:6+106 2:6 (2718-2726, length 9) a-z form tonisrahl
   matches LXX Micah 5:1+99 5:1-37 (6662-6669, length 8) a-z form tvisrahl
    differing by 37.50%
  providing an overall cover of 66.96%.
```
The visualized diagram looks like this picture:

<img width="624" alt="image" src="https://github.com/user-attachments/assets/a827ae30-3f45-447f-8f65-f9b1e4c7e380" />

By using this example, here is an explanation of the figure:

* The New Testament headline begins at Matthew 2:6+0 (the green box with `12` in the first row). It is preceded by an introduction from verse 2:5 which has length `64` (blue box). Since it contains explicit references that the headline is a quotation ("γαρ γεγραπται", "it has been written") and it was prophecied by the prophet ("δια του προφητου", "through the prophet"), the introductory box contains grey numbers.
* There are 4 fragments in the statement.
  - The first two fragments are connecting the first two green boxes `12` and `38` from the first row, with the green boxes `12` and `34` from the second row. The yellow text colors in the second row indicate that the fragments in Micah are unique in the Old Testament. The first fragments are identical, but the second fragments differ by 38% (shown in red). Since the second fragments differ such significantly, a rather light green color is used for the box `38`.
  - The second two fragments in the first row (`18` and `9`) are connected with the box `28` from II Samuel, they differ only by 7% (shown in red). The last fragment in Matthew is, however, quite similar to the last fragment in Micah, too, and this fact is shown as another connection but with an other difference percentage (38%, also in red).
* White boxes (`24` and `14` from Matthew and `33` and `20` from Micah) are used for letters that do not seem to appear as connected texts. It is normal to have such texts since, quite usually, the author of a New Testament book adds explanations to the quoted text, or the quotation is applied or extended to some extent.

== General considerations

* The simpler a diagram, the clearer the correspondence between two passages.
* If there is no introduction for a headline, it usually means that the headline is not a quotation but rather an allusion.