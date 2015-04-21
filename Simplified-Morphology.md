I have been thinking about way to simplify the morphology. I have a few goals in mind.

1. Ease learning, word recognition and pronunciation.
2. (In Lojban terms) One rafsi per gismu.
3. Improve consicion of speech.

While, not yet set on any single course of adjustment, these are some of my current thoughts.

## Topology

Phonological constraints...

The letters `r u i` are *approximants*. They act as constants when used alone, but likewise can be used between any constant and vowel. An approximant and vowel together, `AV`, can take the place of `V`. e.g. `suite` (*sweete*).

The letters `s z c j` are *sibliants*. They can begin a consonant cluster with any of the letters, `p t k f` for non-voiced, `b d g v` for voiced, and `m n l` for either. 

    sp st sk sf sm sn sl
    zb zd zg zv zm zn zl
    cp ct ck cf cm cn cl
    jb jd jg jv jm jn jl

These can be used in place of any initial `C`.

A small set of additional constant clusters are allowed, namely, `tc dj tl td`. These can be used in place of any initial `C` too.

A gismu (using the Lojban term) is formed by any two syllables each starting with a constant, where the first syllable contains at least two constants, and the second has only one.


Instead of defining legal words forms based purely on constant and vowel sequences, we can define what is permissible by syllables. A gismu then is simply a two syllable word where the the second syllable is *simple syllable* in the form of `CV` and the first syllable is any sequence of letters starting with a consonant containing a vowel and another consonant and follows the rules of legal letter clusters.


## Discriminator

One of the goals is to remove allomporphs, such that there is only one *rafsi* per *gismu*. To do this the rafsi of any gismu must be its core syllable. Any auxiliary syllable therefore must play the role of a *discriminator* (better word?). In other words it must not be integral to the root semantic, but only a modifier. To do this for loglan/lojban, we can take the first syllable (e.g. `CVC` and `CVV`) to convey the meaning, and the ending (`CV`) to this auxiliary, of which the constant would provide some refinement to the basic concept. For example, if `bok` means book, then bokla might mean booklet, so in this case the `l` is a *diminutive* modality. But `l` might not mean the same thing in all cases. The mode is contextual and thus can vary in meaning in accordance with the particular rafsi. The vowel, on the other hand, simply determines the particular predicate slot. The most common being `a`, the first slot. So, for example, if `bok` means *x is a book written by y* then *bokla* is a booklet and *bokle* is an author of a booklet.

This idea is very powerful, in that it allows logla words to be very productive in practice while also being more concise. Conversely, there three serious issues as well.

1. Since the auxiliary constant no long effects the root semantic there are an order of magnitude fewer possible root gismu.

2. That the auxiliary syllable occurs on the end of the word necessitates that the inflection on this syllable be emphasized more than might ordinarily be required in order to reduce ambiguity in speech. For example, if someone were to say, "the author wrote a booklet about the library" we might get quite the alliteration, "*bokse bokla bokma cu bokfa*". (Completely fictional example, obviously, but it makes the point clear.)
Our example might be a bit of an exaggeration. While there are few synonyms in the language (by design) there are still some. So it need be quite so blatant.

3. The most difficult issue is the consonants meaning. We can not just allow the meaning to be completely arbitrary because it would become integral to the meaning of the root, and yet it seems impossible to create a [characteristica universalis](https://en.wikipedia.org/wiki/Characteristica_universalis) to adequately augment any root word whatsoever. I have made an attempt just to see how far I could get.

* cause/creator of (author of book, parent of child)
* lesser of (booklet, baby)
* greater of (tomb, teenager)
* time/place for (library, school or nursery)
* essential nature (childhood)
* essential aspect (words, youth)
* essential component (paper, childishness?)
* consumer of (reader)

And that is about as far as I get. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

An obvious alternative would be pluralities, e.g. one, pair, more than one, many organized, many chaotic, many unified, etc. (One can actually get quite detailed in the concept of plurality). Yet number is largely orthogonal to the prior set, so unless we limited the discriminator to number, or only allowed the choice distinction between one and many, as in English, it quickly gets too numerous for a single constant to codify.

However, it occurs to me that my list is actually quite similar to Loglan's [optional case tags](http://www.loglan.org/Loglan1/chap4.html#sec4.31)!

|---|-----|-------|--------------|-----------|-----------------------------------------------|
| B | beu | Bekti | (object)	 | '-/in'    | Patients, Parts, Properties                   |
| C | cau | Canli | (quantity)   | 'by/for'  | Quantities, Amounts, Values                   |
| D | dio | Dirco | (direction)  | 'to/for'  | Recipients, Beneficiaries, Destinations       |
| F | foa | Folma | (full)	 | 'in/of'   | Wholes, Sets, Collectivities                  |
| J | jui | Junti | (young)	 | 'than'    | Lessers in greater/lesser than relations      |
| K | kao | Kakto | (act)        | '-/by'    | Actors, Agents, Doers                         |
| N | neu | Nerbi | (necessary)	 | 'under'   | Conditions, Fields, Circumstances             |
| P | pou | Proju | (produce)	 | '-'       | Products, Outputs, Purposes                   |
| G | goa | Groda | (big)        | 'than'    | Greaters in greater/lesser than relations     |
| S | sau | Satci | (start)      | 'from'    | Sources, Origins, Reasons, Causes             |
| V | veu | Vetci | (event)      | 'by/via'  | Events, States, Deeds, Means, Routes, Effects |

## Impermissible Clusters

When combining rafsi to form compounds (*lujvo*), we have two choices for dealing with impermissalbe constant clusters. Either rafsi are only allowed to end in voiced constants (or vice-versa), which can be pronouned without the voice when it causes no indiscernablity. Or we use the special schwa vowel `y` as a hyphen. The former diminishes the number of possible rafsi, but the later adds an extra syllable to all such compounds. Lojban uses the later approach, but I am somewhat inclined to the former as it would improve inteligabilty of speech.

Considered also allowing only `CVC` forms and not `CVV` forms of rafsi.

| gismu   | form    |
|---------|---------|
| salmo   | CVCCV   |
| blalto  | CAVCCV  | 
| pwasbra | CAVCCAV |

