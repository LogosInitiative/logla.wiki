I have been thinking about way to simplify the morphology. I have a few goals in mind.

1. Ease learning, word recognition and pronunciation.
2. (In Lojban terms) One rafsi per gismu.
3. Improve consicion of speech.

While, not yet set on any single course of adjustment, these are some of my current thoughts.

## Phonosyntatics

The letters `r u i` are *approximants*. They act as constants when used alone, but likewise can be used between any constant and vowel. An approximant and vowel together, `AV`, can take the place of `V`. e.g. `suite` (*sweete*).

The letters `s z c j` are *sibliants*. They can begin a consonant cluster with any of the letters, `p t k f` for non-voiced, `b d g v` for voiced, and `m n l` for either. 

    sp st sk sf sm sn sl
    zb zd zg zv zm zn zl
    cp ct ck cf cm cn cl
    jb jd jg jv jm jn jl

These can be used in place of any initial `C`.

A small set of additional constant clusters are allowed, namely, `tc dj tl td`. These can be used in place of any initial `C` too.

A gismu (using the Lojban term) is formed by any two syllables each starting with a constant, where the first syllable contains at least two constants, and the second has only one.

## Discriminator

One of the goals is to remove allomporphs, such that there is only one *rafsi* per *gismu*. To do this the rafsi of any gismu must be its core syllable. Any auxilary syllable therefore must play the role of a *discriminator* (better word?). In other words it must not be intrical to the root semantic, but only a modifier. To do this for loglan/lojban, we can take the first syllable `(CVC|CVV)` to convey the meaning, and the ending `(CV)` to this auxillary, of which the constant would provide some refinement to the basic concept. For example, if `lib` means book, then banla might be blooklet, so in this case the `l` is a *dimunitave* modality. But `l` might not mean the same thing in all cases. The mode is contextual and thus vary in meaning in accordance with the particular rafsi. The vowel, on the other hand, simply determines the particular perdicate slot meant. The most common selector being `a`, the first slot. So, for example, if `bok` means *x is a book written by y* then *bokla* is a booklet and *bokle* is an author of a booklet.

This idea is very powerful, in that it allows logla words to be more productive in practice while being more concise. Unfortunately it has two serious downsides as well.

1. Since the auxillary constant no long effects the root semantic there are an order of magnitude fewer possible root gismu.

2. That the auxillary syllable occurs on the end of the word necessitates that the inflection on this syllable be emphaized more than might ordinarily be required in order to reduce ambiguity in speech. For example, if someone were to say, "the author wrote a booklet about the library" we might get quite an alliteration, "*bokse bokla bokma cu bokfa*".

On the first point, we might compensate for this partially by allowing rafsi to carry their secondary constant over into lujvo as long as it still forms a single syllable. This is often possible with the `CCV` form, but rarely with `CVC`.

On the second point, our example might be a bit of an exageration. While there are few synonyms in the language (by design) there are still some. So it need not be so blatent. Also, another way to address this may be a meta-language structure. Let's call it *distributive blocking*. Our example could become something like, *bok xe se la ma iicu fa xu*. So that `xe ... xu` creates a clause in which "bok" is prefixed to all pseudo words within it expect those prefixed by "ii". Of course this is very rough portrail of the idea, and how to do it exactly would have to be worked out, but the basic idea is nonetheless viable, although I grant you, perhaps a bit odd since `se`, `la` and `ma` suddenly don't have any of their normal meanings within such a clause.

## Impermissable Clusters

When combining rafsi to form compunds (*lujvo*), we have two choices for dealing with impermissalbe constant clusters. Either rafsi are only allowed to end in voiced constants (or vice-versa), which can be pronouned without the voice when it causes no indecernability. Or we use the special schwa vowel `y` as a hyphen. The former diminishes the number of possible rafsi, but the later adds an extra syllable to all such compounds. Lojban uses the later approach, but I am somewhat inclined to the former as it would improve inteligabilty of speech.

Considered also allowing only `CVC` forms and not `CVV` forms of rafsi.

| gismu   | form    |
|---------|---------|
| salmo   | CVCCV   |
| blalto  | CAVCCV  | 
| pwasbra | CAVCCAV |

