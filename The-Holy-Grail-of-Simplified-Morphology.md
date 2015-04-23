The Holy Grail of Loglan/Lojban morphology simplification is to remove the need for allomorphs, the rafsi/djifoa , and reduce the complexity of the rules for forming compounds (lujvo). The problem seems rather insurmountable. 

... explain the problem ...

But after a long and arduous hours of head-to-wall beating, a most crafty solution has arose. Curiously, I have to thank my love of the Arabic language (which I can't speak a lick of, btw) for the solution. You see, in Arabic when using adjectives (tanru) on a noun with a definite article, the article gets repeated. For example, "al-bytu al-kabiir", means "the big house". I always thought that seemed a bit confusing and rather redundant (and really perhaps it is), but that strange bit of grammar proved instrumental in finding the Holy Grail of simplification for Loglan/Lobjan morphology.

How it works is quite simple. Instead of gismu being the root words, rafsi/djifoa become the root words. So instead of `CVCCV` and `CCVCV` being the root forms, `CVC` and `CCV` are the root forms. Creating lujvo out of these is trivial.

    CCV + CCV = CCVCCV
    CCV + CVC = CCVCVC
    CVC + CVC = CVCCVC
    CVC + CCV = CVCCCV

The only violations of permissible consonant cluster rules these can violate...

1) No two rafsi/djifoa can be otherwise identical but differing solely in voice of their final consonant. In other words, `lib` and `lip` can't both be rafsi. Only one or the other is permitted. While a very limiting  restriction, it prevents the most common difficulty of creating compounds.

2) Double consonants are permitted and are pronounced with aspiration. e.g. `lutto` is pronounced *lut<sup>h</sup>o*.

With those out of the way, the rules for creating lujvo are nearly trivial.

The biggest issue these new rules present is the reduction in the root word space. However, this is less of a problem than it might seem on two counts. 1) There are still a few thousand possible roots and the triviality of making two-syllable compounds greatly mitigates the need for more (consider how Chinese works). Also we can further mitigate the loss quite considerably by allowing *initial consonant pairs* on the `CVC` form, i.e. `CCVC`. These are quite plentiful and I would even argue for a slight reduction in their number to ease enunciation. If that isn't enough, even *final constant pairs* can be added, namely, `CVCC` and even `CCVCC`.  Final pairs, which include possibilities such `nk/ng`, `lt/ld` and `st/sd`, are similar to initial pairs in that the same criteria applies -- that the effectively form a single sound and preserve the singular syllable of the root. Because of this criteria, compound formations would be no more complicated with initial and final consonant pairs then they are with the primary forms. The only added complexity is enunciation. 

But what about this Arabic thing? Well, that's the last piece of the puzzle. If we were just to drop `rafsi/djifoa` into sentence as they are we would discover a bit of a problem. Let's look at an example.

    bil vla cu tav

When speaking, how are we to know if `bil vla` is a tanru or the lujvo `bilvla`? It's ambiguous. So the trick is that a rafsi/djfoa has to be transformed into a gismu by adding a cmavo. In this example we will use `fa`, which is probably the most innocuous of cmavo becuase it simply refers to the first predicate slot.

    bil fa vla fa cu tav fa

We could even write these modifying cmavo as suffixes and viola! The sentence looks just like a normal Loglan/Lojban sentence.

    bilfa vlafa cu tavfa

However it's not necessary to do that, and seeing them for the separate words they are can be helpful. For instance the above could be written.

    bil fa vla cu tav

Because both the `cu` and the end of the sentence allow us to make this demarcating cmavo optional.

We are not limited to `fa`, of course. A vast selection of cmavo already exist that can be used, including Loglan's case tags! And we can create more for the purpose should some become obviously wanting.
