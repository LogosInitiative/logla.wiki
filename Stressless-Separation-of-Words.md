What would it take to eliminating the need for stress to separate words? Consider this string of letters:

    CCVCVCCVCCVCV

How does one separate this into words? Without indication of stress it is ambiguous. It could parse in wither of three ways:

    CCV,CVC,CV CCV,CV
    CCV,CV CCV,CCV,CV
    CCV,CVC,CVC,CV CV

I had mistakenly believed that Loglan/Lojban's basic word forms could always be discerned without stress. And I thought that was the genius of JCB's design. I thought stress only become a factor later in the history of the language when more complex forms were allowed, such as fe'ivla. I really missed the mark on that. In fact, in retrospect I think I realized this once before but had forgotten. So what was the point of the gismu pattern if stress is real factor at play? I would seem the only reason is to make lujvo out of gismu and still recognize the component syllables, while the stress moves to the penultimate syllable to distinguish word. Okay, it is still somewhat ingenuous, but not as much as I had first thought.

The only obvious way to change this is allow only CVCCV or CCVCV forms, but not both. Since the former offers substantially more possibilities, it is the obvious choice. Is it too much to ask? Let's look at the math.

The CVCCV form can technically have 17x5x17x17x5, or 122,825 possibilities. That is a lot, but it not correct, because in practice the final vowel is never used to distinguish two words. Moreover, to improve intelligibility the middle consonants never distinguish two words if they differ only on voice or similar sibilants. So for instance, we can be fairly certain there will not be both a `kislo` and a `kizlo`. I am not exactly sure how to formulate that, but roughly it will be around 17x5x8x17, or 14,450. Still a good number of words for a base vocabulary.

The CCVCV form must obey initial constant cluster rules, of which there are 48 possibilities. So the math for this is quite simple, 48x5x17, or 4,080 (again, the final vowel doesn't factor in). That is less than a third of the CVCCV form. While still a fair amount, it could be omitted without substantially undermining the available number of basic words. Rather the available number, I expect words starting with a constant cluster will be missed more for subjective reasons.

For Loglan/Lojban this is a doable. Although it might have a more constricting effect on fe'ivla which have a more liberal morphology -- that's another aspect that would require consideration. For Logla' however the idea isn't necessarily so applicable. Logla' roots are three letters `CVC` or `CCV`. That it just under a thousand words. With such a limited number, loosing over 200 of them is much more significant. 

