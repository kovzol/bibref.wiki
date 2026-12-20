bibref can visualize correspondences between Old Testament and New Testament passages, by using a diagram, based on the [GraphViz](https://graphviz.org).

## Example 1

The following [statement](Statements) connects the Gospel of Matthew and two Old Testament books, II Samuel and Micah:
```
Statement Matthew-2,6 connects
 StatResGNT Matthew 2:6 (2612-2726, length 115) with
 LXX II_Samuel 5:2+95 5:2-33 (13368-13395, length 28) and
 LXX Micah 5:1 5:1-37 (6563-6669, length 107) based on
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

<img width="581" height="261" alt="image" src="https://github.com/user-attachments/assets/13115ad2-dd11-4a5a-834d-2a904a00e716" />

By using this example, here is an explanation of the figure:

* The New Testament [headline](Glossary#headline) begins at Matthew 2:6+0 (the green box with `12` in the first row). It is preceded by an introduction from verse 2:5 which has length `64` (blue box). Since it contains explicit references that the headline is a quotation ("γαρ γεγραπται", "it has been written") and it was prophecied by the prophet ("δια του προφητου", "through the prophet"), the introductory box contains grey numbers.
* There are 4 fragments in the statement.
  - The first two fragments are connecting the first two green boxes `12` and `38` from the first row, with the green boxes `12` and `34` from the second row. The yellow text colors in the second row indicate that the fragments in Micah are unique in the Old Testament. The first fragments are identical, but the second fragments differ by 38% (shown in red). Since the second fragments differ such significantly, a rather light green color is used for the box `38`.
  - The second two fragments in the first row (`18` and `9`) are connected with the box `28` from II Samuel, they differ only by 7% (shown in red). The last fragment in Matthew is, however, quite similar to the last fragment in Micah, too, and this fact is shown as another connection but with an other difference percentage (38%, also in red).
* White boxes (`24` and `14` from Matthew and `33` and `20` from Micah) are used for letters that do not seem to appear as connected texts. It is normal to have such texts since, quite usually, the author of a New Testament book adds explanations to the quoted text, or the quotation is applied or extended to some extent.
* Box frames are usually grey, except for those that cover the New Testament headline: they have black frames. (This unified coloration is present since December 2026.)

## Example 2

The following statement connects the Hebrew 2:13 and Isaiah 8:17:

```
Statement Hebrews-2,13+11 connects
 StatResGNT Hebrews 2:13+11 2:13 (2405-2465, length 61) with
 LXX Isaiah 8:17+67 8:18-78 (17111-17163, length 53) based on
  introduction 2:13 2:13-64 (2394-2401, length 8) a-z form kaipalin that
   declares a quotation with 'και παλιν' and
  introduction 2:13+31 2:13-33 (2425-2432, length 8) a-z form kaipalin that
   declares a quotation with 'και παλιν' moreover
  fragment 2:13+11 2:13-41 (2405-2424, length 20) a-z form esomaipepoiuvsepaytv
   matches LXX Isaiah 8:17+67 8:17 (17111-17130, length 20) a-z form pepoiuvsesomaiepaytv
    differing by 5.26% and
  fragment 2:13+39 2:13 (2433-2465, length 33) a-z form idoyegvkaitapaidiaamoiedvkenoueos
   matches LXX Isaiah 8:18 8:18-78 (17131-17163, length 33) a-z form idoyegvkaitapaidiaamoiedvkenoueos
    unique in Old Testament
    verbatim
  providing an overall cover of 86.89%.
```

The visualized diagram looks like this picture:

<img width="412" height="151" alt="image" src="https://github.com/user-attachments/assets/c195c876-3c2e-4bba-9b8e-eef81416ebd9" />

By using this example, here is an explanation of the figure:

* There are two shorter texts that introduce the New Testament passage, the first one is before the headline, and the second one is inside the headline. The first blue box contains a gray `8` (because it is outside the headline) and the second one contains a black `8` (because it is inside).
* The white box `3` means that the word "εγω" ("I") does not appear in LXX. The gray text means that this word does not appear in the headline.
* The first pair of fragments consist of `20` letters (but the order of words are a bit different, hence the difference 5%, in red), shown with green boxes.
* The second pair of fragments consist of `33` letters, they are identical letter-by-letter, and the text in the Old Testament is unique (yellow text).

## General considerations

* The simpler a diagram, the clearer the correspondence between two passages.
* If there is no introduction for a headline, it usually means that the headline is not a quotation but rather an allusion.