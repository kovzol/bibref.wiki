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

## headline

Headlines are Bible passages that appear in quotations or allusions as continuous texts in the manuscripts. They are usually unions of [fragments](Glossary#fragment) if there are multiple fragments present in a longer passage. Headlines can be parts of the Old Testament or the New Testament. They are usually parts of verses, or a full verse, or multiple verses consecutively, or continuous parts of consecutive verses.

Usually, a New Testament headline quotes are alluses to one or more Old Testament headlines. If there are multiple Old Testament headlines appearing for one New Testament headline, it is called a mosaic quotation (or allusion).

## fragment

Fragments are usually short Bible passages that are present in the New Testament and either verbatim or almost verbatim copies of an Old Testament passage. Also, their counterparts in the Old Testament are called fragments.

In ideal case, one fragment fills the whole headline, but if some words are not used in the headline, or the text is not completely same in the two testaments, then it may be useful to split the headline into fragments.
