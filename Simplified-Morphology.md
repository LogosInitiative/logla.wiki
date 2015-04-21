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

When combining rafsi to form compounds (*lujvo*), we have two choices for dealing with impermissalbe constant clusters. Either rafsi are only allowed to end in voiced constants (or vice-versa), which can be pronouned without the voice when it causes no indiscernible. Or we use the special schwa vowel `y` as a hyphen. The former diminishes the number of possible rafsi, but the later adds an extra syllable to all such compounds. Lojban uses the later approach, but I am somewhat inclined to the former as it would improve intelligibility of speech. Both could be used.


## No Allomorphs

One of the goals is to remove allomporphs, such that there is only one *rafsi* per *gismu*. To do this the rafsi of any gismu must be its core syllable. Any auxiliary syllable therefore must play the role of a *discriminator* (better word?). In other words it must not be integral to the root semantic, but only a modifier. To do this for loglan/lojban, we can take the first syllable (e.g. `CVC` and `CVV`) to convey the meaning, and the ending to this auxiliary. There are two ways to handle the auxiliary.

In either of the two ways, the final vowel would determine the particular predicate slot. The most common being `a`, the first slot. So, for example, if the rafsi `bok` means *x is a book written by y* then *bokla* is a booklet and *bokle* is an author of a booklet.

The first way is to simply put a more restrictive form on all rafsi, such that they must have a consonant cluster. In other words `CVC` alone would not be viable. It would have to `CCVC` or `CVCC`. We would also require a list of permissible end constant clusters. The purpose of this list is to ensure that the rafsi always forms a single syllable. So for example, we could have gismu like `snole` and `junka`, such that the rafsi are `snol` and `junk`, respectively. The `CCV` form is acceptable too, although now it can lead to a noticeable stop, e.g. `sto.a`.

The other options is to keep the word forms essentially as they are, but have the last constant provide some refinement to the basic concept. For example, if `bok` means book, then `bokla` might mean booklet. In this example the `l` is *diminutive*. However it might be possible that `l` would not mean the same thing in all cases -- it could be contextual and thus vary in meaning in accordance with the particular rafsi. This idea is very powerful, in that it allows logla words to be very productive in practice while also being more concise.  Of course, as with anything so powerful there some issues as well.

1. Since the auxiliary constant no long effects the root semantic there are an order of magnitude fewer possible root gismu.

2. That the auxiliary syllable occurs on the end of the word necessitates that the inflection on this syllable be emphasized more than might ordinarily be required in order to reduce ambiguity in speech. For example, if someone were to say, "the author wrote a booklet about the library" we might get quite the alliteration, "*bokse bokla bokma cu bokfa*". (Completely fictional example, obviously, but it makes the point clear.)
Our example might be a bit of an exaggeration. While there are few synonyms in the language (by design) there are still some. So it would rarely be quite so ridiculous.

3. The most difficult issue is the consonants meaning. We can not just allow the meaning to be completely arbitrary because then it would become integral to the meaning of the root, and yet it seems impossible to create a [characteristica universalis](https://en.wikipedia.org/wiki/Characteristica_universalis) to adequately augment any root word whatsoever. I have made an attempt just to see how far I could get.

* cause/creator of (author of book, parent of child)
* lesser of (booklet, baby)
* greater of (tomb, teenager)
* time/place for (library, school or nursery)
* essential nature (childhood)
* essential aspect (words, youth)
* essential component (paper, childishness?)
* consumer of (reader)

And that is about as far as I get. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

An alternative meaning for the consonant would be plurality, e.g. one, pair, more than one, many organized, many chaotic, many unified, etc. (One can actually get quite detailed in the concept of plurality). Yet number is largely orthogonal to the prior set, so unless we limited the consonants use to number, or only allowed the choice distinction between one and many, as in English, it quickly gets too numerous for a single constant to codify. And I feel augulative plurality goes too far against the spirit of the original Loglan ideals.

Of course, some will argue the whole notion of the auxiliary goes against Loglan's ideal, but it occurs to me that my list is actually quite similar to Loglan's [optional case tags](http://www.loglan.org/Loglan1/chap4.html#sec4.31)!

|   |     |       |              |           |                                               |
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

Which is really quite an awesome bit of synergy. It may just be that the work that others have done on refining the idea of case tags may well be applicable here -- assuming of course that it turns out that there are in fact a small tidy finite set of tags that work exceedingly well. Moreover the idea of *case schema* corresponds directly my idea of contextual meanings, so even that may prove doable.

There is one glaring oddity however. The slot vowel and the case tag overlap in their application. For example, if `bok` is the rafsi for `x is a book written by y` then `bokke` would indicate both an agent (k for kao) and author (e for slot *y*). How can we make any sense of both? If we apply the agent first, which is what I expected to be the case, then the `e` applies to a different word that means an "agent of a book", i.e. a book writer, but that word may not have any `e` slot at all or it would simply be a rearrangement of arguments of the original, i.e. `x is a writer of book y`. In that case `bokke` is the same as `bokna` (where `n` is a nominal case). This redundancy is liable to be extremely common. A use for such redundancy might be in emphasis, but that doesn't seem very assuring. On the other hand, if the `e` is applied fist then we have an "agent of the author of a book". In this particular case that might make sense, i.e. a publisher. But for many others it is likely to be unfruitful. For instance if the third slot were the subject of the book, what would `bokki` mean? Literally "the agent of the subject of a book"? And worse still it makes lexicon entries rather unusual, since such definitions would have to be made clear, but they would not be predicates.
