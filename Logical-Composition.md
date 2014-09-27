When composing a sentence in Loglan or Lojban, the ideal notion is that we are composing logical predication (bridi). The simple bridi (having no relative clauses) gives a clear example.

    lo fagri cu jelgau lo zdani
    "the fire burns the house"

The definitions are:

    fagri  = x1 is a fire/flame in fuel x2 burning-in/reacting-with oxidizer x3 (default air/oxygen)
    jelgau = g1 burns j1
    zdani  = x1 is a nest/house/lair/den/[home] of/for x2

When we say "lo fagri cu jelgau lo zdani", we are actually making a compressed form of the *logical composition*:

    ∃x, ∃y:
    jelgau(X, Y),
    fagri(X, _, _),
    zdani(Y, _).

We could say this more literally in Lojban as

    da de zo'u
    da cu jelgau de .e
    da cu fagri .e
    de cu zdani .i

Or to be a bit more literary, "da jelgau de .e da fagri .e de zdani". The first part `da da zo'u`, is called the prenex. It is somewhat extraneous in terms of speech since the variable terms (`da` and `de`) readily (or could readily) imply their existential nature. Let's compare this to our original statement.

    da fagri .e da jelgau de .e de zdani
    lo fagri cu jelgau lo zdani

I rearranged the order of the logic example to line up better with the original. The original on the other hand can not be rearranged so easily. To do so would require adding extra words and erode it's advantage of brevity over the logical form. That, in fact, is exactly what I wish to point out. For all the additional grammar that Lojban (and Logan) have created to allow the second form to have the same meaning as the first, it buys fairly little in syllabic savings. In fact, more complex sentences can erode the advantage further.

    tu poi le mlatu pu lacpu ke'a ku'o cu ratcu
    da mlatu .e da pu lacpu tu .e tu ratcu

So why do we not use the much simpler logical form? The counter suite is the difficulty the human minds  has tracking multiple variables. In our examples we have no more than two: `da` and `de` in the first, `tu` and `da` in the second. The human mind can easily track *four* items without effort. Scientific studies show that beyond this we begin to loose track. Yet, this limitation is not a necessary deterrent because it provides a natural limit on the complexity of sentences. Once saturated, it simply means we have to restate our references. In addition there a "tricks" we can play that extend our capability. While we have difficulty tracking more than a handful of items, we do not find it so difficult to do if the items are partitioned into a few separate sets. For instance, one set could be solely for use withing a sentence, while another set is used between sentences.

We could also arrive a compromise, still allowing for direct insertion of predicates as sumti, but banishing the notion of relative clauses.

NOTE: I realize these example do not have precisely the same meanings. The use of `le` versus `lo` and `poi` versus `noi` being the significant reasons. However the examples could be made precise if there were suitable words that could be used in the logical form that provided for these meanings.
