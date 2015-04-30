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

I realize these example do not have precisely the same meanings. The use of `le` versus `lo` and `poi` versus `noi` being the significant reasons. However the examples could be made precise if there were suitable words that could be used in the logical form that provided for these meanings.

There is another option, one that is uniquely suited to predicate logic. Instead of the articles acting as separator between the sumti, imagine that they are a type of pronoun. In the case `la le li lo lu` are all *definite pronouns*. Then we simple make predicate statements one after the other using these definite pronouns in the applicable slots. Where two slot contain the same pronoun, they are the same object. For example:

    kamla mi la spein.
    bajykla zi'o la le
    panka le

Putting the three together in one sentence is trivial. We know where each clause begins simply because it always starts with the predicate.

    kamla mi la spein. bajykla zi'o la le panka le

Since `mi` is a pronoun and not a predicate it can be used directly in slot, as can a proper noun. (Note, that `spein` will probably need a special word to segregate it but we'll leave it out for this example.) This example uses ordinal identification of slots, but case tags can be used just as easily.

    kamla mi dio la sau spein. bajykla zi'o dio la sau le panka le

This sentence is no longer than it would be in normal Lojban, and yet the grammar is an order of magnitude simpler. In fact, relative clauses become completely unnecessary. Instead all the power lies in the various types of pronouns. Not only can there be *definite pronouns* and obviously *indefinite pronouns*, but there can also be *restrictive* and *incidental* association pronouns. I am not completely sure how possession would work in this but it may be possible as well, and if it is, then I don't see there is anything this grammar can't do.

So, is this grammar perhaps *too easy*? Too regular for human usage? Can we keep track of the many pronouns well enough? And are we loosing anything significant in the design?

With regard to tracking too many pronouns. If it really is a problem then we could compromise, allowing direct insertion of predicates as sumti, while still banishing the notion of relative clauses. This largely defeats the purpose however, as it would increase the complexity of the grammar.

Another question is how to handle "meta-predicates". How, for instance, do we say "I made it green." It is easy enough to say "I caused it." and "It is green." But how do we fuse them into an casual relation?

    crino da rinka mi da
    
The simplest way is via logical connective. There is an implied AND between the separate statements, so there is no reason we cannot change that.

    crino da .ijo rinka mi da
    it is green if-and-only-if I caused it

That's close to our intended meaning, but it still lacks a direct predication of causality of becoming green. We could always remedy this by creating a non-logical connective meaning "because". That will work, but even though should only be a convenience of a more rigorous grammar.  What we need is a way to take about a predicate as a whole. For this Lojban has *abstractors*. There a few different kinds (event, state, property, &c.) -- perhaps more than is really necessary. We will leave those details for later, and simply provide a single term for *predicate abstraction*. For our example let's use `ca ce ci ...` Like other pronouns we have more than one should we need to reference more than one predicate in a sentence. Now we can say,

    crino ca da rinka mi ca
    it is green and I caused `it is green`

Which is exactly what we mean. There is a way we could to do this without resorting to another pronoun, but it is not quite as versatile. Even so it might be sufficient. Lojban has words like `go'i` which refers to the prior bridi. So we could say,

    crino da rinka mi go'i

And it would mean the same thing. Now let's try a slight more difficult one to really seal the deal. Let's translate, "I ate the apple because it was hot."

    citka mi la plise la rinka la ca glare ca 

The word `rinka` is probably not quite the right word here. We need a predicate for `because` not `cause`, but it is the closest I could find at the moment. Just go with it for now. Notice however, we state that the fact the it's hot is the cause of the *apple*. Instead of saying,

    citka ca mi la plise la rinka ca ce glare ce

Where the heat is the cause of the eating. That is subtle difference that English can't capture, except through stress.

    I *eat* the apple because it is hot.
    I eat the *apple* because it is hot.
