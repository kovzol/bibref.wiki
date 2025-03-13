## a-z format

bibref internally uses Latin characters to store Greek letters. An a-z format text contains Latin characters from `a` till `z`, by using a natural mapping between the two alphabets, based on Greek keyboard layouts. The full conversion table is as follows:

α|β|γ|δ|ε|ζ|η|θ|ι|κ|λ|μ|ν|ξ|ο|π|ρ|σ|τ|υ|φ|χ|ψ|ω
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
a|b|g|d|e|z|h|u|i|k|l|m|n|j|o|p|r|s|t|y|f|x|c|v

The Latin character `q` is not used (but for backward compatibility, it is an alternative notation for `ζ`). In fact, `w` can also be used and it is mapped to the Greek `ς` (which appears at the end of the word), but since this is not definitely distinguished in the old manuscripts, appearance of the sigma letters is unified as `σ`, and it is always converted to an `s`. (So, the letter `ς` has no substantial role in bibref.)

That is, when converting back from a-z to Greek, the following table is used:

a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
α|β|ψ|δ|ε|φ|γ|η|ι|ξ|κ|λ|μ|ν|ο|π|ζ|ρ|σ|τ|θ|ω|ς|χ|υ|ζ

Punctuation and spaces are not present in old manuscripts, and also diacritics missing. These extra pieces of information are simply omitted in the program.

## fragment

A pair of fragments are two passages, one from the Old Testament, and one from the New Testament, with identical or almost identical meanings, but maybe having different textual formulation. Such a pair may be connected via a [statement description](Statements). That is, both fragments are usually short Bible passages that are either verbatim or almost verbatim copies of each other.

In other words, a pair of fragments are the two "legs" of a quoted text or an allusion, one leg from the Old Testament (which is quoted or allused) and one from the New Testament (which refers to the Old Testament text).

In ideal cases, a pair of fragments are identical and equal long, mostly verbatim, or there are just minor differences. In such cases the pair of fragments designate the Old Testament headline and the New Testament [headline](Glossary#headline) alone. Otherwise, if some concepts are not used in the longer text that is considered a complete sentence or a whole unit in any of the legs, or the pair of texts substantially difer in the two testaments, then it may be useful to split that longer text (which is the headline) into smaller fragments.

Defining fragments may require laborous work and good knowledge of the Greek text and language. Automation of identifying fragments may be supported with tokenization.

## headline

Headlines are either Old or New Testament passages that are parts of quotations or allusions as continuous texts in the manuscripts. They are usually the unions of Old or New Testaments [fragments](Glossary#fragment) that are extended to be continuous, if there are multiple fragments present in a longer passage. Headlines are usually parts of verses, or a full verse, or multiple verses consecutively, or continuous parts of consecutive verses.

Usually, a New Testament headline quotes or alluses to one Old Testament headline, or, in some rare cases, to two Old Testament headlines. If there are multiple Old Testament headlines appearing for one New Testament headline, it is called a mosaic quotation or allusion.

## quotation

A quotation is a New Testament passage (a [headline](Glossary#headline)) that quotes one or more Old Testament passages (headlines). It is assumed that there is an introductory text (which is not part of the the headline) which explicitly declares that the passage is a quotation and/or there is an author who is eventually named.

Sometimes it is difficult to decide if a passage is a quotation or rather an allusion. Allusions in the New Testament indirectly point to Old Testament passages, and it is often a subjective decision if it is rather a quotation or an allusion.

The bibref program does not have an internal decision algorithm to judge any of the cases. Instead, it just supports the decision of the researcher by listing, analyzing and visualizing a possible quotation.