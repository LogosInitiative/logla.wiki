In [[Simplified Morphology]] I discuss the idea of using the final `CV` syllable of a word to act as a fusional case ending such that the vowel indicates the predicate slot, and the constant indicates a case tag. 

One of the goals of simplifying the language is to remove allomporphs. Ideally there only needs to be one *rafsi/djifoa* per *gismu*. Without upsetting the most basic patterns of current morphology, this requires the root morpheme be a single syllable. Any auxiliary syllable therefore must play the role of a *modifier* and must not be essential to the core meaning. To do this for Loglan/Lojban, we can take the first syllable (e.g. `CVC` and `CVV`) as the morpheme, and make the ending this auxiliary. 

By doing this we can keep the word forms essentially as they are, but the last constant provide some refinement to the basic concept. For example, if `lib` means book, then `libja` might mean booklet. In this example the `j` is a *diminutive* modifier. However it might be possible in certain cases that `j` would not mean the same thing -- it could be contextual and thus vary in meaning in accordance with the particular rafsi/djifoa. This idea is very powerful, in that it allows Logla words to be very productive in practice while also being more concise. Of course, as with anything so powerful there some issues as well.

Firstly, since the auxiliary constant no long effects the root semantic there are an order of magnitude fewer possible root words. This sucks with regard to the available word space. On the other hand it means there is less to learn to become a true master of the language. Moreover there is still a fair amount of space. Just in the `CCV` and `CVC` forms there are almost 3,000 possibilities. If need be, as will be explained elsewhere, this new morphology could allow `CCVC`, `CVCC` and `CCVCC` root forms, in which case all worries of word space subside.

The more difficult issue is the auxiliary consonant's meaning. We can not just allow the meaning to be completely arbitrary because then it would become integral to the meaning of the root, and yet it seems impossible to create a [characteristica universalis](https://en.wikipedia.org/wiki/Characteristica_universalis) to adequately augment any root word whatsoever. Another option for the consonant would be plurality, e.g. one, pair, more than one, many organized, many chaotic, many unified, etc. (One can actually get quite detailed in the concept of plurality). Yet I feel augulative plurality might go too far against the spirit of the original Loglan ideals. Of course, some will argue the whole notion of the auxiliary goes against Loglan's ideal, but it occurs to me that my list is actually quite similar to Loglan's [optional case tags](http://www.loglan.org/Loglan1/chap4.html#sec4.31)!
Which is really quite an awesome bit of synergy. It may just be that the work that others have done on refining the idea of case tags may well be applicable here. Moreover the idea of *case schemas* correspond directly my idea of contextual meanings, so even that may prove doable.

There is one glaring oddity however. The slot vowel and the case tag overlap in their application. For example, if `lib` means `x is a book written by y` then `libke` would indicate both an agent (k for kao) and author (e for slot *y*). How can we make any sense of this?


 If we apply the agent first, which is what I expect to be the case, then the `e` applies to a different word that means an "agent of a book", i.e. a book writer, but that word may not have any `e` slot at all or it would simply be a rearrangement of arguments of the original, i.e. `x is a writer of book y`. In that case `libke` is the same as `libla` (where `l` is a nominal case). This redundancy is liable to be extremely common. A use for such redundancy might be in emphasis, but that doesn't seem very assuring. On the other hand, if the `e` is applied fist then we have an "agent of the author of a book". In this particular case that might make sense, i.e. a publisher. But for many others it is likely to be unfruitful. For instance if the third slot were the subject of the book, what would `bokki` mean? Literally "the agent of the subject of a book"? And worse still it makes lexicon entries rather unusual, since such definitions would have to be made clear, but they would not be predicates.

Case tags and predicate slots largely serve the same purpose, although case tags can often extend beyond what position arguments can provide, nonetheless, using both can cause conflicting interpretation. But there is a systematic solution.

Given a definition of a morpheme, each slot should also be given a corresponding case, if applicable. For example,

    bil - ill; x1 (beu) is ill/sick/diseased with symptoms x2 (neu) from disease x3 (sau)

When forming a word from the morpheme, if one of the cases is used that occurs with-in the definition, that slot is moved to the front. So, for instance, `biln` has the definition:

    biln - symptoms; x1 (neu) are the symptoms of x2 (beu) from disease/illness x3 (sau)

If the morpheme does not have a corresponding slot, then it creates a new meaning, equivalent to adding our own slot using ... construct and placing it at the fore.

    bilk - illness vector; x1 (kao) gives/caused x2 (beu) to have symptoms x3 (neu) from disease x4 (sau)

So `blile`, `blina` and `bilki` all have essentially the same meaning. The only distinction we can draw between them is a subtle difference in reference frame. In the first case, `blile` are symptoms of an *illness*. In the second, `blina` are simply *symptoms* irrespective of who has them or from what disease they arise. In the last case, `bilki` are symptoms that arose due to a *disease vector*. So they all mean "symptoms", but each draws out a particular sub-emphasis from within the meaning of the morpheme `bil`.

We are left to wonder if this is too much subtly, and too much wasted semantic space. 


### Case Tag Chart

This is the official list of Loglan's [Optional Case Tags]().

|   |     |       |              |           |                                               |
|---|-----|-------|--------------|-----------|-----------------------------------------------|
| B | beu | Bekti | (object)	 | '-/in'    | Patients, Parts, Properties                   |
| C | cau | Canli | (quantity)   | 'by/for'  | Quantities, Amounts, Values                   |
| D | dio | Dirco | (direction)  | 'to/for'  | Recipients, Beneficiaries, Destinations       |
| F | foa | Folma | (full)	 | 'in/of'   | Wholes, Sets, Collectivities                  |
| G | goa | Groda | (big)        | 'than'    | Greaters in greater/lesser than relations     |
| J | jui | Junti | (young)	 | 'than'    | Lessers in greater/lesser than relations      |
| K | kao | Kakto | (act)        | '-/by'    | Actors, Agents, Doers                         |
| L |     |       |              |           |                                               |
| M |     |       |              |           | Place, Location                               |
| N | neu | Nerbi | (necessary)	 | 'under'   | Conditions, Fields, Circumstances             |
| P | pou | Proju | (produce)	 | '-'       | Products, Outputs, Purposes                   |
| S | sau | Satci | (start)      | 'from'    | Sources, Origins, Reasons, Causes             |
| T |     |       |              |           |                                               |
| V | veu | Vetci | (event)      | 'by/via'  | Events, States, Deeds, Means, Routes, Effects |
| Z |     |       |              |           |                                               |

Before I realized the relationship I was searching for my own *characteristica univeralalis* to serve the purpose and came up with this list.

* cause/creator of (author of book, parent of child)
* lesser of (booklet, baby)
* greater of (tomb, teenager)
* time/place for (library, school or nursery)
* essential nature (childhood)
* essential aspect (words, youth)
* essential component (paper, childishness?)
* consumer of (reader)

And that is about as far as I get. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

http://www.loglan.org/Articles/case-tag-theory.html
