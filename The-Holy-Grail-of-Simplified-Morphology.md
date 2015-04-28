The Holy Grail of Loglan/Lojban morphology simplification is to remove the need for allomorphs, the rafsi/djifoa , and reduce the complexity of the rules for forming compounds (lujvo). The problem seems rather insurmountable. 

... explain the problem ...

But after a long and arduous hours of head-to-wall beating, a most crafty solution has arose. Curiously, I have to thank my love of the Arabic language (which I can't speak a lick of, btw) for the solution. You see, in Arabic when using adjectives (tanru) on a noun with a definite article, the article gets repeated. For example, "al-bytu al-kabiir", means "the big house". I always thought that seemed a bit confusing and rather redundant (and really perhaps it is), but that strange bit of grammar proved instrumental in finding the Holy Grail of simplification for Loglan/Lobjan morphology.

How it works is quite simple. Instead of gismu being the root words, rafsi/djifoa become the root words. So instead of `CVCCV` and `CCVCV` being the root forms, `CVC` and `CCV` are the root forms. Creating lujvo out of these is trivial.

    CCV + CCV = CCVCCV
    CCV + CVC = CCVCVC
    CVC + CVC = CVCCVC
    CVC + CCV = CVCCCV

The are only four rules that these compositions can violate, as listed in Chapter 3, Section 6 of the CLL. But all four can be eliminated with these additional provisions:

1. No two rafsi/djifoa can be otherwise identical but differing solely in voice of their final consonant. In other words, `lib` and `lip` cannot both be rafsi -- only one or the other is permitted. This restriction prevents the most common difficulty of creating compounds by opening up the morphology to previously impermissible clusters, such as `ds`. Instead the second constant in the pair dictates the voice and no ambiguity occurs, e.g. with `tz`. While this restriction is quite limiting, the effects are minimal because, it turns out, most Lojban gismu were already designed to avoid this clash.

2. Double consonants are permitted and are pronounced with an emphasis to ensure they are clearly recognized in the stream of speech. So far the options are:

  1. As in Italian, use gemination which is simply the lengthening the sound to be noticeably longer.
  2. As in Japanese, a slight pause is inserted between the two consonants. Sometimes this pause ends up sounding a bit like another letter, e.g. matto sounds like matsto.
  3. Aspiration/Pharyngealization. For example, `lutto` is pronounced *lut<sup>h</sup>o* or *lut<sup>x</sup>o*.
  4. Some combination or mixture of the above.

3. A clear distinction must be drawn between the clusters, `sc cs zj jz xk kx`. Some of the same rules as used above may work.

With those worked out, the rules for creating lujvo become effectively trivial.

The most significant issue these new rules present is the reduction in the root word space, as we have lost the third consonant from the old forms. This leaves us with only 800 (16x5x10) CVC and 240 (48x5) CCV possibilities. 1,040 roots, even with numerous gestalt combinations this number is pushing the boundaries.
Of course, the new triviality of making two-syllable compounds might mitigate this to some degree at least (consider how Chinese works). Moreover, one could argue that a *logical* language would have a small well thought out set or roots to combine with a well thought our small set of modifiers to produce a strong corpus of most the words anyone would need. Combining CVC|CCV + CV (1,040 x 80) provides for 83,200 possibilities. However, the vast majority will not form gestalt meanings. I suspect we will be lucky to reach even 10,000. While I have no doubt that with great effort and enough time the gestalt level can reach such a potential, it is questionable if it quite enough.

I have developed a possible solution to this limitation, but it entails a somewhat unorthodox adjustment to the phonology. If we allow *initial consonant pairs* in the form of `CCVC` this would give us an additional 2,400 roots (48 x 5 x 10). This is ten times the number just `CCV` provides. We can drop that form as a small cost. In exchange there will be no ambiguity in compounds, e.g. `CCVCCVC` can only be `CCVC CVC`. However, rules of stress will have to change to distinguish structure words, e.g. `CV CCVC,CV` could be construed as `CVC,CVC,CV` if the structure word isn't always stressed. This is the opposite of current rules. But (as if the wasn't enough already), I have never been found of the necessity of stress as the only means of word separation, and I am considering an interesting alternative of rounding a vowel that proceeds a consonant cluster. So `CV CCVC CV` would be `CV: CCVC,CV`. (And this just might make it possible to have `CCV` cmavo.)

But what about this Arabic thing? Well, that's the last piece of the puzzle. If we were just to drop `rafsi/djifoa` into sentence as they are we would discover a bit of a problem. Let's look at an example.

    bil vla cu tav

When speaking, how are we to know if `bil vla` is a tanru or the lujvo `bilvla`? It's ambiguous. So the trick is that a rafsi/djfoa has to be transformed into a gismu by adding a cmavo. In this example we will use `fa`, which is probably the most innocuous of cmavo becuase it simply refers to the first predicate slot. (To be clear it refers to slot of sumti it suffixes, not the selbri.)

    bil fa vla fa cu tav fa

We could even write these modifying cmavo as suffixes and viola! The sentence looks just like a normal Loglan/Lojban sentence.

    bilfa vlafa cu tavfa

However it's not necessary to do that, and seeing them for the separate words they are can be helpful. For instance the above could be written.

    bil fa vla cu tav

Because both the `cu` and the end of the sentence (could) allow us to make the demarcating cmavo optional.

We are not limited to `fa`, of course. A vast selection of cmavo already exist that can be used, including Loglan's case tags. And we can create more for the purpose should some become obviously wanting.


-----
## NOTES

We will us this Lojban sentence as for our example.

    mi cu klama la baston. la atlantas. le dargu le karce
    I go to Boston from Alanta via the road using the car

These are the definitions of Lojban words with added case tags. The tags are no where near exact, but thye suffice for the demonstration.

    klama - x1 (kao) goes to x2 (dio) from x3 (sau) via x4 (veu) using mode of transportation x5 (beu).
    dargu - x1 (beu) is a road or highway to x2 (dio) from x3 (sau) via x4 (veu)
    karce - x1 (beu) is a car or other vehicle for carrying x2 (pou) propelled by x3 (neu).
    barda - x1 (dio) is big in property or dimension x2 (beu) as compared to x3 (jui).

Now to fit the Logla' morphology lets reduce the words to the rafsi `kla`, `kar` and `bar` respectively.

    mi kla-cu dio la baston. sau la atlantas. veu le dar-beu kao le kar-beu bar-dio

Note sure how to handle `cu`. The predicate (selbri) needs a tag, but what should it be? Does it make sense for verbs to have direct and indirect articles? `mi le kla-cu` -- "the run" vs "a run"?

Another question is the placement of the case tag. Would it be more useful if it were after the article? `le veu dar-beu` instead of `veu le dar-beu`? Or would that cause issues? (Remember in Logla' the tanru modifiers come after not before the head term.)
