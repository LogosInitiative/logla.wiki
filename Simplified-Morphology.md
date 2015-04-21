Any true believer in logical language, will undoubtedly find the rules of morphology of [[Lojban|Lojban Morphology]] and Loglan a bit disappointing. They are far more complex than anyone could have possibly hoped. Compounding this complexity is the burden of learning multiple allophones of every word, the so called rafsi or djifoa. I have been thinking about ways to simplify the morphology. To accomplish this it is important to better understand the problems with the current morphology.

The source of most of the complexity arises from the rules that allow a stream of phonemes to be unambiguously disassembled into words. In particular the *constant cluster rule* that distinguishes large words from small words. This rule entails that the basic form of any gismu be `CVCCV` or `CCVCV`. The rules allow for additional forms, e.g. `CCVCCV`, but they make no difference here -- the basic forms are enough to demonstrate the issue. When constructing compound words (lujvo) from these basic words an inefficiency arises. The ending vowel is inconsequential the the meaning of the word, so the morpheme is `CVCC` or `CCVC`. Gluing two of these together often leads to syllabic disjoints between constant clusters, e.g. `famla` + `stala` = `famlstala`. The constant cluster `mlst` is impermissible because of syllabic break between the `l` and `s`. To correct Lojban at least allows us to insert a schwa (`y`) giving us `famlystala`. This is okay, but it is inefficient on two counts: 1) the additional syllable has not semantic value in itself and 2) this pattern leads to many exceptionally long words while shorter permissible words will never get used, e.g `famstala`.

The solution to this problem was the *revolution* that gave us rafsi/djifoa, three letter allomorphs for each word. Some words, subjectively judged to be more useful for compounds, enjoy more than one allomorph. For example, `famla` might have `fam` and `fal`. Becomes four letter roots must be reduced to these three letter allomorphs, conflicts arise, which leads some words to have very dissimilar rafsi/djifoa, e.g. `carbo` has one allomorph `bra`. While it is helpful that they are usually very similar to the root, one must nonetheless memorize them to know for sure. The benefit, however, is that it becomes possible to glue the allomorphs together with less difficulty and create shorter compound words in doing so. One can see how, at the time, this was revolutionary. Despite that, most of the complexity of the morphology still arises from  gluing these rafsi together within the constraints of the constant cluster rules. The main benefit of the revolution was therefore concision, at the expense of making the language even harder to learn.

Bob LaChevalier makes an [admirable case](http://www.wiw.org/~jkominek/lojban/9204/msg00045.html) for the dijfoa/rafsi revolution. His argument is admirable. But in the end it sounds a bit hollow --a mere justification rather then a real analysis and proof that it is the best answer.

So is there a way to correct both issues --to remove the multiple allomorphs and largely reduce or difficulty of gluing them together to form compound words? After careful consideration of the possibilities, it turns out there are, at least three in fact.

The first is the most obvious, but also the most radical -- get rid of the constant cluster rules and find another way to separate words. This simplest alternative is segrate the vowels into two groups, one can be used in words, the other only at the end of words. Quite simple and elegant, although it significantly reduces the number of possible root words. I suspect this idea would not be too popular because the constant cluster rules are one of the original innovations of Loglan. It just wouldn't seem like a Loglan language without it. Perhaps that is a mistake --holding on to tightly to our babies, as they say. But let's consider the other two options.

The second option is make the final constant of the root inconsequential to the primary meaning of the word. In other words, the root is the first three letters in a `CCVCV` or `CVCCV` word. The final constant would take on an augmentative meaning. For instance the constant can correspond to to Loglan's case tag system.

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

So, if `lib` is the morpheme for book, then `libka` would mean author, b/c the `k` stands of koa (agent). Likewise, `libja` could mean *booklet*. There are few other entries would could add to this list, parsing the concepts out a bit further. For instance, `m` could mean place or location. So `libma` could mean *library* or *bookstore*. This is a very powerful idea, that greatly expands the lexicon with little effort. On the downside, it is a bit contrary to notion of Lojban as a non-aggulaitve language. Also, it a bit at odds with the idea of using the final vowel as a predicate slot indicator (see issue #3), which I am partial toward. It may be possible to reconcile the two, but I have not yet worked out a solution. I go into this more in the notes below. There are, of course, other ways  to give augmentative meaning to the consonant, e.g. plurality, but the case tag system seems the most useful and has precedent.

As with the first, this second option, despite its lexical power, might be considered too *fusional* and thus departing too much from the original *isolating* design of Loglan.

Our last option is to vary the constant cluster rules just a bit. The idea is to simply put a more restrictive form on all rafsi such that they must have a consonant cluster. In other words `CVC` alone would not be viable. The minimal form would have to be `CCVC` or `CVCC`. The permissible initial clusters would apply, and we would require a list of permissible final consonant clusters as well. The final clusters ensure that the rafsi always form a single syllable. Gismu are then formed from these rafsi, for example, `snole` and `junka`, such that the rafsi are `snol` and `junk`, respectively. Compounds become much easier to form, `snoljunka` is a permissible word. The `CCV` form for rafsi is also acceptable, though it can lead to a noticeable stops, e.g. `sto.a`. A very cool an unexpected benefit of this approach is that gismu can start with vowels! `VCC` would be a parsable rafsi.



## NOTES

One of the goals is to remove allomporphs, such that there is only one *rafsi* per *gismu*. Without upsetting the most basic rules of morphology, to do this the rafsi of any gismu must be its core syllable. Any auxiliary syllable therefore must play the role of a *discriminator* (better word?). In other words it must not be integral to the root semantic, but only a modifier. To do this for loglan/lojban, we can take the first syllable (e.g. `CVC` and `CVV`) to convey the meaning, and the ending to be this auxiliary. There are two ways to handle the auxiliary.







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

