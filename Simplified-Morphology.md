Any true believer in logical language, will undoubtedly find the rules of morphology of [[Lojban|Lojban Morphology]] and [[Loglan|Loglan Morphology]] a bit disappointing. They are far more complex than anyone could have possibly hoped. Compounding this complexity is the burden of learning multiple allophones for every word, the so called rafsi or djifoa. I have been thinking about ways to simplify the morphology. To accomplish this it is important to better understand the problems with the current morphology.

The source of much of the complexity arises from the rules that allow a stream of phonemes to be unambiguously disassembled into words. In particular the *constant cluster rules* that distinguishe large words from small words. This rule entails that the basic form of any brivla be `CVCCV` or `CCVCV`. The rules allow for additional forms, e.g. `CCVCCV`, but they make no difference here -- the basic forms are enough to demonstrate the issue. When constructing compound words (lujvo, in lojbanic terminology) from these basic words an inefficiency arises. The ending vowel is inconsequential to the meaning of the word, so the root morpheme is `CVCC` or `CCVC`. Gluing two of these together often leads to syllabic disjoints between constant clusters, e.g. `famla` + `stala` = `famlstala`. The constant cluster `mlst` is impermissible because of syllabic break between the `l` and `s`. To correct we can insert a schwa hyphen (`y`) giving us `famlystala`. This is okay, but it is inefficient on two counts: 1) the additional syllable formed with `y` has no semantic value and 2) this pattern leads to many exceptionally long words while shorter permissible words never get used, e.g `famstala`.

The solution to this problem was the *Great Morphological Revolution* that gave rise to rafsi/djifoa, three letter allomorphs for each word. Some words, subjectively judged to be more useful for compounds, enjoy more than one allomorph. For example, `bangu` has both `ban` and `bau`. Because four letter roots must be reduced to these three letter allomorphs, conflicts arise, which leads some words to have very dissimilar rafsi/djifoa, e.g. `cabra` has one allomorph `bra`. While it is helpful that they are usually very similar to the root, one must nonetheless memorize them to know for sure. The benefit, however, is that it becomes possible to glue the allomorphs together with less difficulty and create shorter compound words in doing so. One can see how, at the time, this was indeed revolutionary. Despite that, most of the complexity of the morphology still arises from gluing these rafsi together within the constraints of the constant cluster rules. The main benefit of the revolution was therefore concision, at the expense of making the language harder to learn.

Bob LaChevalier makes an [admirable case](http://www.wiw.org/~jkominek/lojban/9204/msg00045.html) for the rafsi/dijfoa revolution. His argument is admirable, and even somewhat appealing. But in the end it sounds a bit hollow -- more justification than analysis and proof that it is the best answer.

So is there a way to correct both issues -- to remove the multiple allomorphs and largely reduce the difficulty of gluing them together to form compound words? After careful consideration of the possibilities, it turns out there are, at least three in fact.

The first is the most obvious, but also the most radical -- get rid of the constant cluster rules and find another way to separate words. This simplest alternative is to segregate the vowels into two groups, one can be used in words, the other only at the end of words. Quite simple and elegant. Although we would have fewer vowels for constructing words, root morphemes could be almost any pronounceable form. But I suspect this idea would not be too popular because the constant cluster rules are one of the original innovations of Loglan. It just wouldn't seem like a Loglan language without this. Perhaps that is a mistake -- holding on too tightly to our babies, as they say. But let's consider the other two options.

The second option is make the final constant of the root inconsequential to the primary meaning of the word. In other words, the rafsi/djifoa is alwasy the first three letters in a `CCVCV` or `CVCCV` word. The final constant would take on an augmentative role. The most obvious use is for the consonant to take its meaning from Loglan's case tag system. (See [case tags](https://github.com/LogosInitiative/logla/wiki/Case-Endings#case-tag-chart) for the list of tags.)  There are, of course, other ways to give augmentative meaning to the consonant, e.g. plurality, but the case tag system seems the most useful and has precedent.

For instance, if `lib` is the morpheme for book, then `libka` would mean author, because the `k` stands of koa (agent). Likewise, `libja` could mean *booklet*, where `j` stands for joa. A few other entries could be added to the list, parsing the concepts out a bit further. For example, `m` could mean place or location. So `libma` could mean *library* or *bookstore*. 

This is a very powerful idea, that greatly expands the lexicon with little effort. On the downside, it is a bit contrary to the notion of Lojban as an isolating language. Also, it a bit at odds with the idea of using the final vowel as a predicate slot indicator (see Logla issue #3), which I am partial toward, but it is easy enough to reconcile the two. I go into this in more detail in [[Case Endings]]. This second option, despite its significant lexical power, might be considered too *fusional* and thus also departing too much from the original *isolating* design of Loglan.

Our last option is to vary the constant cluster rules just a bit. The idea is to simply put a more restrictive form on all rafsi/djifoa such that they must have a consonant cluster. In other words `CVC` alone would not be permissible. The minimal form would have to be `CCVC` or `CVCC`. The permissible initial consonant clusters would apply, and we would require a list of permissible final consonant clusters as well. The final clusters ensure that the morphemes always form a single syllable. Gismu are then formed from these rafsi, for example, `snole` and `junka`, from the morphemes `snol` and `junk`, respectively. Compounds become much easier to form, `snoljunka` is a permissible word. The `CCV` form is also acceptable, though it can lead to noticeable stops, e.g. `sto.a`. A very cool an unexpected benefit of this approach however is that gismu can start with vowels! `VCC` would be a parsable morpheme.

Of all there options, I am most inclined to choose the third. The first is perhaps arguably the best, but only marginally so, and it would completely change the character of the morphology, leading to it's own set of completely different rules. If someone else wants to run with that idea and create an alternative logla from it, then the more power to them, but as it stands, the availability of the other options makes it unnecessary for us to make such a major change. 

With regards to the second option, its power to form new words so nimbly really lends to it as a good choice. While that does add some additional complexity to the language, they pale in comparison the complexities it removes. Moreover there are some benefits to having, for instance, case tags assigned to predicate slots. Really, the only reason not to choose this option is the fact the the third option is much simpler and closest to the original ideals of Loglan. While Loglan has the case tag system, it has always been an unpolished after thought. Case tags after all have inherit ambiguities. It is sort of like playing pin the tale on the donkey. After all, what exactly is an *agent of a book*? It takes a form of semantic triangulation to deduce the best fit is *author*. Even so, this option is worth very serious consideration. ..., the creator of Ithkuil, once bemoaned Loglan/Lojban for not taking the opportunity to innovate in the area of ... language. This option directly addressed that ... and does so quite well.

I don't think much needs to be said for the third option. It the second is simply too much to swallow, this is the clear answer. It changes the overall character of the morphology only marginally while simplifiying the rules significantly. The only downside is the loss of the `CVC` rafsi/djifoa form, but that is more than made up for by the other advantages and the addition of the `VCC` form.



## Topology

**Ignore this for now**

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

