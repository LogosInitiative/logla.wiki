In [[Simplified Morphology]] the idea of case endings is discussed, the idea being that all brivla word end in common fusional cases.

Given a definition of a morpheme, each slot should also be given a corresponding case, if applicable. For example,

    bil - ill; x1 (beu) is ill/sick/diseased with symptoms x2 (neu) from disease x3 (sau)

So `bilbeu` means a person who is ill, `bilneu` means symptoms, and `bilsau` means disease. We are however, not limited to these slots.

|   |     |       |              |           |                                               |
|---|-----|-------|--------------|-----------|-----------------------------------------------|
|   | beu | Bekti | (object)	 | '-/in'    | Patients, Parts, Properties                   |
|   | cau | Canli | (quantity)   | 'by/for'  | Quantities, Amounts, Values                   |
|   | dio | Dirco | (direction)  | 'to/for'  | Recipients, Beneficiaries, Destinations       |
|   | foa | Folma | (full)	 | 'in/of'   | Wholes, Sets, Collectivities                  |
|   | goa | Groda | (big)        | 'than'    | Greaters in greater/lesser than relations     |
|   | jui | Junti | (young)	 | 'than'    | Lessers in greater/lesser than relations      |
|   | kao | Kakto | (act)        | '-/by'    | Actors, Agents, Doers                         |
|   |     |       |              |           |                                               |
|   |     |       |              |           | Place, Location                               |
|   | neu | Nerbi | (necessary)	 | 'under'   | Conditions, Fields, Circumstances             |
|   | pou | Proju | (produce)	 | '-'       | Products, Outputs, Purposes                   |
|   | sau | Satci | (start)      | 'from'    | Sources, Origins, Reasons, Causes             |
|   |     |       |              |           |                                               |
|   | veu | Vetci | (event)      | 'by/via'  | Events, States, Deeds, Means, Routes, Effects |
|   |     |       |              |           |                                               |

This list is highly general and therefore limited. Instead we can make a very extensive glossary of case endings.

General case endings are also cmavo. But most only have their meaning in the context of being the ending of a word. So for instance `mi` by itself means "I", but as a case-ending on a word it might mean private or personal.

### Agent

|    |                                  |
|----|----------------------------------|
|    | Intentional Agent                | 
|    | Incidental  Agent                | 
|    | Patient                          |
|    | Agent-Patient                    |

|    |                                  |
|----|----------------------------------|
|    | Means                            |
|    | Purpose                          |


|    |                                   |
|----|-----------------------------------|
|    | Nature, Essence  (e.g. childhood) |
|    |                                   |


### Qualitative

|    |                                  |
|----|----------------------------------|
|    | Value of
|    | Greater 
|    | Lesser

### Spacial

|    |                                  |
|----|----------------------------------|
| ma | Place      (e.g. libma, library) |
|    | At                               |
|    | Origin                           |
|    | Destination                      |
|    | Above                            |
|    | Below                            | 
|    | Front, Bow                       |
|    | Behind, Aft                      |
|    | Left, Starboard                  |
|    | Right, Portside                  |
|    | Inside, Within                   |
|    | Outside                          |
|    | Via, Route                       |

### Temporal

|    |                                  |
|----|----------------------------------|
|    | Event                            |
|    | Time of                          |
|    | Starting                         |
|    | Ending                           |
|    | Before                           |
|    | After                            |


----

2015-04-21

**Below is described the originating idea. It has been deprecated for the above due to the *subtlety* issue.**

One of the goals of simplifying the language is to remove allomporphs. Ideally there only needs to be one *rafsi/djifoa* per *gismu*. Without upsetting the most basic patterns of current morphology, this requires the root morpheme be a single syllable. Any auxiliary syllable therefore must play the role of a *modifier* and must not be essential to the core meaning. To do this for Loglan/Lojban, we can take the first syllable (e.g. `CVC` and `CVV`) as the morpheme, and make the ending this auxiliary. The vowel this auxiliary would simple identify the predicate slot, in order `a e i o u`. The consonant of the auxiliary would provide some refinement to the basic concept. For example, if `lib` means book, then `libja` might mean booklet. In this example the `j` is a *diminutive* case. However it might be possible that `j` would not mean the same thing for other words -- it could be contextual and thus vary in meaning in accordance with the particular rafsi/djifoa. This idea is very powerful, in that it allows Logla words to be very productive in practice while also being more concise. Of course, as with anything so powerful there are some issues as well.

Since the auxiliary consonant no longer effects the root semantic there are about an order of magnitude fewer possible root words. This sucks with regard to the available word space. On the other hand it means there is less to learn to become a true master of the language. Moreover there is still a fair amount of space. Just in the `CCV` and `CVC` forms there are almost 3,000 possibilities. If need be, as will be explained elsewhere, we could add `CCVC`, `CVCC` and `CCVCC` root forms, in which case all worries of word space subside.

The more difficult issue is the auxiliary consonant's meaning. We can not just allow the meaning to be completely arbitrary because then it would become integral to the meaning of the root, and yet it seems impossible to create a [characteristica universalis](https://en.wikipedia.org/wiki/Characteristica_universalis) to adequately augment any root word whatsoever. One option for the consonant would be plurality, e.g. one, pair, more than one, many organized, many chaotic, many unified, etc. (One can actually get quite detailed in the concept of plurality). Yet I feel augullative plurality might run too far against the spirit of the original Loglan. Of course, some will argue the whole notion of the auxiliary goes against Loglan's spirit, but it occurs to me that these modifiers could actually be quite similar to Loglan's [optional case tags](http://www.loglan.org/Loglan1/chap4.html#sec4.31)!
Which is really quite an awesome bit of synergy. It may just be that the work that others have done on refining the idea of case tags may well be applicable here, such as the idea of *case schemas* correspond directly to the idea of contextual meanings.

There is one glaring oddity however. Case tags and predicate slots largely serve the same purpose, although case tags can often extend beyond what position arguments can provide, nonetheless, using both can cause conflicting interpretation. The slot vowel and the case tag overlap in their application. For example, if `lib` means `x is a book written by y` then `libke` would indicate both an agent (k for kao) and author (e for slot *y*). How can we make any sense of this? But there is a systematic solution.

Given a definition of a morpheme, each slot should also be given a corresponding case, if applicable. For example,

    bil - ill; x1 (beu) is ill/sick/diseased with symptoms x2 (neu) from disease x3 (sau)

When forming a word from the morpheme, if one of the cases is used that occurs with-in the definition, that slot is moved to the front. So, `biln` has the definition:

    biln - symptoms; x1 (neu) are the symptoms of x2 (beu) from disease/illness x3 (sau)

If the morpheme does not have a corresponding slot, then it creates a new meaning, equivalent to adding our own slot using ... construct and placing it at the fore.

    bilk - illness vector; x1 (kao) gives/caused x2 (beu) to have symptoms x3 (neu) from disease x4 (sau)

So `bilbe`, `bilna` and `bilki` all have essentially the same meaning. The only distinction we can draw between them is a subtle difference in reference. In the first case, `bilbe` are symptoms of an *illness*. In the second, `bilna` are simply *symptoms* irrespective of who has them or from what disease they arise. In the last case, `bilki` are symptoms that arose due to a *disease vector*. So they all mean "symptoms", but each makes a particular emphasis drawn from the meaning of the root morpheme `bil`.

Another, perhaps better example, is `libla` vs `libme`. Both mean book. But the later means more specifically, a library book.

We are left to wonder if this is too much subtly and too much wasted semantic space. Or whether this subtly might prove exceptionally useful -- can we imagine a logical language also revered for its poetry?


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

Before I realized the relationship I was searching for my own *characteristica univeralalis* to serve the purpose and came up with a similar list.

* cause/creator of (author of book, parent of child)
* lesser of (booklet, baby)
* greater of (tomb, teenager)
* time/place for (library, school or nursery)
* essential nature (childhood)
* essential aspect (words, youth)
* essential component (paper, childishness?)
* consumer of (reader)

And that is about as far as I got. As much as these seem universal, it also seems impossible to know if they represent the full range of possibilities. And they certainly aren't equally applicable. What's the time/place for a kumquat?

... what if we need more than 17 cases? ...

http://www.loglan.org/Articles/case-tag-theory.html
