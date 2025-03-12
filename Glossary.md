## a-y format

bibref internally uses Latin characters to store Greek letters. An a-y format text contains Latin characters from `a` till `y`, by using a natural mapping between the two alphabets. In some cases, when there is no corresponding letter, a sensible choice is used. The full conversion table is as follows:

α|β|γ|δ|ε|ζ|η|θ|ι|κ|λ|μ|ν|ξ|ο|π|ρ|σ|τ|υ|φ|χ|ψ|ω
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
a|b|g|d|e|q|h|u|i|k|l|m|n|j|o|p|r|s|t|y|f|x|c|v

The Latin character `w` is not used, and `z` is either unused. This mapping is based mostly on Greek keyboard layouts, except for `ζ` which should be `z`, but for programmatical reasons it is useful to save one character if `z` is unused. In fact, `w` was used to be mapped in former versions of bibref, to the Greek `ς` (which appears at the end of the word), but since this is not definitely distinguished in the manuscripts, appearance of the sigma letter is unified now (as `σ`, that is, it is always converted to an `s`).

Punctuation and spaces are not present in old manuscripts, and also diacritics missing. These extra pieces of information are simply omitted in the program.