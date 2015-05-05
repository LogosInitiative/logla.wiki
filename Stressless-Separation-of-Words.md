What would it take to eliminating the need for stress to separate words? Consider this string of letters:

    CCVCVCCVCCVCV

How does one separate this into words? Without indication of stress it is ambiguous. It could parse in any of three ways:

    CCV,CVC,CV CCV,CV
    CCV,CV CCV,CCV,CV
    CCV,CVC,CVC,CV CV

I had mistakenly believed that Loglan/Lojban's basic word forms could always be discerned without stress, and  that was the genius of JCB's design. I assumed stress only become a factor when handling complex words such as fe'ivla. I really missed the mark on that. In fact, in retrospect I think I realized this once before but had forgotten. So what was the point of the gismu pattern if stress is the real factor at play? I would seem the only reason is to make lujvo out of gismu and still recognize the component syllables, while the stress moves to the penultimate syllable to distinguish word. Okay, it is still somewhat ingenuous, but not as much as I had first thought.

The only *obvious* way to change this is allow only CVCCV or CCVCV forms, but not both. Since the former offers substantially more possibilities, it is clear choice. Is it too much to ask? Let's look at the math.

The CVCCV form can technically have 17x5x17x17x5, or 122,825 raw possibilities. That is a lot, but it not correct, because in practice the final vowel is never used to distinguish two words. Moreover, to improve intelligibility the middle consonants never (or almost never) distinguish two root words if they differ only on voice or sibilant. So for instance, we can be fairly certain there will not be both a `kislo` and a `kizlo`. I am not exactly sure how to calculate the number precisely, but it should give roughly 17x5x8x17, or 14,450 possible root words. Still quite a good number for a base vocabulary.

The CCVCV form must obey initial constant cluster rules, of which there are 48 possibilities. So the math for this is quite simple, 48x5x17, or 4,080 (again, the final vowel doesn't factor in). That is less than a third of the CVCCV form. While still a fair amount, this form could be omitted without substantially undermining the available number of basic words. I suspect words starting with a constant clusters would be missed more for subjective reasons, than for the additional number root words it provides.

So, for Loglan/Lojban, it is doable. Although it might have some constricting effects on fe'ivla, which have a more liberal morphology. That's another aspect that would require consideration. For Logla' however the idea isn't necessarily so applicable. Logla' roots are three letters `CVC` or `CCV`, with some restriction of the final constant of the `CVC` form. The numbers come in at 850 (17x5x10) and 240 (48x5) respectively. That it just over a thousand words. With such a limited number, loosing 240 of them is much more significant. Having only 850 root words is not the end of the world. It's just very tight -- tighter than we may be comfortable accepting. It would mean that the root words would have to be extremely well selected and refined. No room for anything extraneous!

If I have made any miscalculations, there turns out to be another less obvious solution, that doesn't require anything inordinately radical. It require only that some additional restrictions be placed on the root forms and that the `CCV` form be replace with `CCVC`. The changes are as follows:

1. No word can start with `l` or `r`. This includes the small `CV` words (cmavo).
2. No root (rafsi/djifoa) can end in a sibilant.
3. No root can end in an unvoiced constant.
4. Double constants are either germinated or separated by an `I` vowel sound.
5. The voice of voice/unvoiced pairs are controlled by the second consonant.
6. `tc`, `dj`, `ts` and `dz` are removed from the set of permissible initial consonants.

Instead, maybe this but it has 255 less words.

1. No word can start with `l` or `r`. This includes the small `CV` words (cmavo).
2. No root (rafsi/djifoa) can end in `s` or `z`.
3. No root can end in an unvoiced constant.
4. Double constants are either germinated or separated by an `I` vowel sound.
5. The voice of voice/unvoiced pairs are controlled by the second consonant.
6. `ts` and `dz` are removed from the set of permissible initial consonants.
7. `j*` and `c*` are removed from the set of permissible initial consonants.

**NOTE: I hate loosing the `l` because, you know "logla"!**

Note that #3 can be the other way around -- excluding the equivalent voiced constants. That might be better, but it is less concise to state because m, n, l and r voiced and allowed.

For #4, there are other methods to distinguish double consonants, such as aspiration or pharyngealization, but the two cited seem the simplest and more obvious.

These new rules might seem like some pretty tight restrictions, but something rather amazing happens when we adopt them. First the combined set of `CVC` and `CCVC` forms are 600 (15*5*8) and 1,760 (44*5*8), for a total of 2,360 possible roots. That's a much more liberating set of root words with which to work! Moreover, because of the rules we, do not have to worry much about avoiding roots that are too similar. That's a built in feature. But best of all, it allows small words (cmavo) to be `CCV` form! So even though we lose `l` and `r`, and thus a whole ten `CV` words, we gain 220 new possibilities in return!



## Phonosyntatic Options

### Option 1

1. No word can start with `l` or `r`. This includes the small `CV` words (cmavo).
2. No root (rafsi/djifoa) can end in a sibilant (`s z j c`).
3. No root can end in an unvoiced constant.
4. The voice of voice/unvoiced pairs are controlled by the second consonant.
5. `tc`, `dj`, `ts` and `dz` are removed from the set of permissible initial consonants.
6. `Cu` and `Ci` are permissible initial consonant clusters.
7. Double constants are either germinated or separated by an `I` vowel sound.

Note that #4 can be the other way around -- excluding the equivalent voiced constants. That might be better, but it is less concise to state because `m`, `n`, `l` and `r` are voiced and allowed.

For #7, there are other methods to distinguish double consonants, such as aspiration or pharyngealization, but the two cited seem the simplest and more obvious.

The total number of roots allowed by this system is approximately 3,600 (excluding permissible initial triplets).

### Option 2

This option is similar to Option 1. The major distinction is that is allows roots to end in `j` (or `c`). But to do so all `c*` and `j*` initial consonants must be eliminated. In exchange `tc` and `dj` are again allowed.

1. No word can start with `l` or `r`. This includes the small `CV` words (cmavo).
2. No root (rafsi/djifoa) can end in `s` or `z`.
3. No root can end in an unvoiced constant.
4. The voice of voice/unvoiced pairs are controlled by the second consonant.
5. `ts`, `dz`, `j*` and `c*` are removed from the set of permissible initial consonants.
6. `Cu` and `Ci` are permissible initial consonant clusters.
7. Double constants are either germinated or separated by an `I` vowel sound.

The total number of roots this allows is approximately 3,240, about 360 less than Option 1.

### Option 3

This option is a more radical than the first two, both of which try to veer as little as possible from the original Loglan/Lojban rules.

Instead of separating structure words from root words by `CV/CCV` vs `CVC/CCVC` patterns, use a single `CVC/CCVC` pattern for all words and distinguish structure words by use of one or two letters. For example words ending in `l` and/or `r`. There are plenty of structure words ending in `l` or `r` -- 80 for each without initial consonant clusters and 380 more with them.

A cool feature of this is the phonetically the syllables can merge and still be distinguished, e.g. `ket tem` can be pronounced `ketem`. However, to support consonant clusters would require almost all the same rules as option 1 and 2.

----

Where `C` is any constant except `r` or `l`.

    Cu Ci Cr Cl

Where `S` is any unvoiced sibilant, `s` or `c`, and `Z` is any voiced sibilant, `z` or `j`.

    Sm Sn Sp St Sk Sf 
    Zm Zn Zb Zd Zg Zv

To make it abundantly clear, here is a full listing.

    bu bi br bl
    cu ci cr cl cm cn cp ct ck cf
    du di dr dl
    fu fi fr fl
    gu gi gr gl
    ju ji jr jl jm jn jb jd jg jv
    ku ki kr kl
    mu mi mr ml
    nu ni nr nl 
    pu pi pr pl
    su si sr sl sm sn sp st sk sf
    tu ti tr tl
    vu vi vr vl
    xu xi xr xl
    zu zi zr zl zm zn zb zd zg zv

Note that `tc`, `ts`, `dj` and `dz` never occur as initial clusters of ordinary words, but they can for names.
    
We may get rid of `n*` blends, as they are hard to distinguish from `m*`.

Initial triplets are also allowed as long as both pairs are also initial consonant blends, e.g. `sp + pl => spl`.
