# To Case Tag or Not to Case Tag

After considerable thought, I've started to think that a decision has to be made whether to embrace ordinal tags or case tags. I think having both, albeit providing a great deal of flexibility, creates too much complexity. By embracing one or the other, the grammar can be simplified. Let's look at each possibility in turn. Keep in mind that the examples are partly pseudo-syntax.

## The Case for the Caseless

By fully embracing ordinal arguments, the grammar can draw upon a basic representation reflective of the predicate grammar used in symbolic logic. Let `ke` and `ku` be be open and close parenthesis, and `ka` a comma.

    kla ke mam ka dom ku
    go(mother,building)

For our purposes we'd want to put the first argument out front. To do this we need a predicate marker, `cu`.

    mam cu kla ke dom ku

We don't really need the  end parenthesis `ku`. But we cannot totally forget it because in some cases it might be needed to terminate an inner clause (as we shall see in a second), it's just that in most cases it can be elided.

    mam cu kla ke dom

The order of arguments can be changed using swap operators like `se`, `te`, etc. Technically this can be placed either before or after the predicate, we simply need to decide which of the two placements should be the rule. Lojban puts it before, so for contrast we will put it after.

    dom cu kla se ke mam

It we wish to further elaborate on any argument, we follow the same pattern, but instead of `ke` we use `be` to indicate that the clause is a sub-clause before the level of the main predicate.

    mam be mi ku cu kla ke dom

In addition `be` leaves the first argument as an open variable. In other words the definition of mother is `x1 is the mother of x2`, so `be` makes `x1` the selector and only `x2` is left to fill, hence `mam be mi ku`. The `ku` can be elided because the `cu` forces the clause closed.

    mam be mi cu kla ke dom

We can also change the order of argument predicates.

    mam se cu kla ke dom
    whomsoever-has-a-mother goes to the building

Another thing we can do is have the `ke` and `ka` be the same word, it won't affect our ability to decipher the statements, and other words can be used in its stay to provide some variant semantics, such as abstractions like `nu` event-of, etc. 

    mam cu kla nu dom
    mother goes to the event of the building
    (don't confuse building with the verb to build!)

Finally, we offer a way to freely order the arguments with ordinal tags, like Lojban's `fa fe fi fo fu`.

    fa mam cu kla fe dom

In short, this approach is very much like Loglan and Lojban as currently defined, with only some minor adjustments.

Ordinal arguments have some nice advantages. Generally they can make sentences a bit more concise. They also are very flexible in rearranging the order of arguments, which might develop subtle emphasis.

On the downside, ordinal arguments can be hard to recall beyond four arguments. Though most words have less than that, compounds can get a bit unwieldy. In fact, probably the largest difficulty of not having case tags at all is that compounds have a less rigorous rules for merging. We can't depend on matching up case tags. So we have one of two choices. Either we accept *intuition* and *convention* in the formation of compounds -- which means many will end up in dictionaries -- or we can limit compounds to merging first arguments, akin to symmetrical lujvo. (Note, special connector words can be used to create more complex mergers.)


## The Case for Cases

In the case tag approach, instead of using order to determine argument placement, we use semantically significant tags.

    kla ka mam to dom

So in this example `ka` would mean "agent" and `to` would mean "destination". We can switch them around without issue.

    kla to dom ka mam 

Like the ordinal example we can move an argument to the front. Again, we need a predicate marker like `cu`.

    ka mam cu kla to dom

Predicates can have a default first argument -- disregarding order in all other respects -- then we can leave out the first argument marker and still know what it is.

    mam cu kla to dom

Now here is where this gets interesting. What if we want to say mother of mine? We can't just add the "child tag", let's call it `ge`.

    mam ge mi cu kla to dom

This doesn't work because `ge` might be mistaken for a tag of `kla`. Not that `kla` has such a tag but another predicate might. So we need some way to calrify that the tag is at a lower level. To do this we could use a single particle, say `be`.

    mam be ge mi cu kla to dom

That works, but perhaps a little to easy to get confused, say it the listener misheard the `be`. An alternate is to use a part of the morphology that is generally off limits, namely, the semi-vowels. So instead of `be ge` we can use `geia` or `geua` (maybe even `gera` and `gela`). Each can represent a lower level as required.

    mam geia mi cu kla to dom

It is doubtful that dropping more than a few levels is reasonably intelligible, so that should be sufficient, but if necessary I am sure there are ways to adjust this system to support any depth. The downside here is less concision. For every sub-argument we must repeat the `ia` or `ua`. Consider,

    kla toia mi froia tu cu mam
    the goer from me to you is mom

As opposed to,

    kla be to mi fro tu cu mam
    the goer from me to you is mom

It is important to note that `geia` and `geua` are not simply a compounds of `ge` and `ia` or `ua`. Rather the case tags are derived from root words that take this form according to specific rules. For example, `tor` becomes the case tag `to'a`, but it is so common we drop the `'a` to get just `to`. When using these lower level forms we put the ending back, and replace the `'` with the semi-vowel, hence we would get `toia` or `toua`.

Perhaps surprisingly, case tags can still support swap operators by using the root from which the case tag is derived. For example, since `to` is derived from the word `tor`.

    dom cu tor kla ka mam

The `to` argument moved to the front because of compounding of `kal` with `tor`, and we do not need to mark it.

The main disadvantage of the case tag system is less concision. But the benefit is the semantic arguments -- it becomes very easy to recall the arguments of predicates. Since predicates share many of the same case tags, it isn't hard to quickly get a strong handle on the grammar. Also, this makes it possible for words to support more arguments without difficulty. Ordinal predicates with more than a half-dozen arguments would be all but impossible to recollect.

It might also be possible for case-based predicates to have multiple connotations. If the two connotation share none of the same case tags (except perhaps the first) then it would be possible to use the word in two different ways without confusion. This is a highly experimental notion, and may prove to be of too little use, but it is technically feasible.



