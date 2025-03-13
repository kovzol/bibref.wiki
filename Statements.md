A statement in the bibref program is an English language sentence, with a restricted set of words and several rules that are fixed in a grammar. It has some similarities with the [SQL database query language](https://en.wikipedia.org/wiki/SQL).

Statements can claim correspondences between Old Testament and New Testament texts. Here is an example:

```
Statement Matthew-15,4+23 connects
 StatResGNT Matthew 15:4+23 15:4-41 (42563-42587, length 25) with
 LXX Exodus 20:12 20:12-81 (57204-57231, length 28) based on
  introduction 15:4 15:4-66 (42540-42562, length 23) a-z form ogarueoseneteilatolegvn that
   declares a quotation with 'λέγων' also
   identifies the source with 'θεος' moreover
  fragment 15:4+23 15:4-41 (42563-42587, length 25) a-z form timatonpaterakaithnmhtera
   matches LXX Exodus 20:12 20:12-81 (57204-57231, length 28) a-z form timatonpaterasoykaithnmhtera
    differing by 14.81%
  providing an overall cover of 100.00%.
```

As general rules:

* Each statement can have an optional identifier (here `Matthew-15,4+23`).
* Statements connect passages from named Bible editions, here StatResGNT and LXX. The names correspond to SWORD modules that are considered standard, scientifically checked compilations of the manuscripts.
* The New Testament passage is defined with `Matthew 15:4+23 15:4-41` and the exact positions of the letters (and optionally, the length of the passage) are given. This is called the **NT headline**.
* The Old Testament passage (here `Exodus 20:12 20:12-81`) or passages (if there are more) are listed below the New Testament passage. This is called the **OT headline** (or headlines).
* The New Testament passage is usually introduced with some text that precedes the NT headline in most cases.
* The introduction (or, if there are multiple introductions) may declare that the NT headline is a quotation and/or it may point to the source or the author of the OT headline.
* Then, some pairs of fragments are listed (here only one) that show the literal correspondence between the passages. A difference, based on Jaccard distance, is shown after each pair.
* A summary of coverage of the NT headline is shown at the end of the statement.
* Introductory passages and fragments are shown in [a-z notation](Glossary#a-z-format).
* Declaration of a passage that it is a quotation or identification of an author are shown in Greek, put between apostrophes or quotation marks.

## Purpose

Statements collect evidences on correspondences between passages of the Old and New Testament. They can show that the two Testaments have indeed correlation in a verifiable way. This can be done manually or in a machine-driven way.

No statement can give a mathematically correct "proof" on such ideas that the New Testament was inspired by God, or the authors of the New Testament had a deep understanding of the Old Testament, or if they knew many parts of it by heart. However, there is a good chance that it is like that, because the correspondences do not seem to be just random matches. Scientific analysis can only give such suggestions, but this is no evidence in a strict scientific sense.

Statements do not even claim that a New Testament author willingly quoted the Old Testament. In some cases, it is very difficult to decide that a passage is indeed a quotation or just an allusion. Researchers should make such decisions by analyzing the text with other methods than computer based string matching.

## Machine analysis

bibref has built-in algorithms to analyze the given statement:

* The GUI versions provide syntax highlighting in the Statement Editor:
  <img width="898" alt="statement-editor" src="https://github.com/user-attachments/assets/1e02dc9f-f3e6-49f8-ba54-b8c502d400ad" />
* All versions give a line-by-line analysis by checking the consistency of the statement:
  <img width="735" alt="analyze" src="https://github.com/user-attachments/assets/46ddf699-65cd-4edc-8924-7ddc50a3a635" />
