# To Case Tag or Not to Case Tag

After considerable thought, I've started to think that a decision has to be made whether to embrace ordinal tags or case tags. I think having both, albeit providing a great deal of flexibility, creates too much complexity. By embracing on or the other the grammar can be simplified further. Let's look at each possibility in turn. Keep in mind that some of the examples are pseudo-syntax.

## The Case for the Caseless

By fully embracing ordinal arguments, the grammar can draw upon a basic representation nearly parallel to the predicate grammar used in symbolic logic. Let `ke` and `ku` be be open and close parenthesis, and `ka` a comma.

    kla ke mam ka dom ku
    go(mother,building)

Of course for our purposes we'd prefer to put the first argument out front. We can do this with a predicate marker.

    mam cu kla ke dom ku

We don't really need the  end parenthesis `ku` here, but we cannot totally forget it because in some cases it might be needed to terminate an inner clause (as we shall see in a second), it's just that in most cases it can be elided.

    mam cu kla ke dom

The order of arguments can be changed using swap operators like `se`, `te`, etc.

    dom cu kla se ke mam

It we wish to further elaborate on any argument, we follow the same pattern.

    mam be mi ku cu kla ke dom

In this example, `be` is like `ke` except that it works a level below the main predicate, and it leaves the first argument as the open variable. In other words the definition of mother is `x1 is the mother of x2`, so `be` makes `x1` the selector and only `x2` is left to fill, hence `mam be mi ku`. The `ku` can be elided because the `cu` forces the clause closed.

    mam be mi cu kla ke dom

We can also change the order of argument predicates.

    mam se cu kla ke dom
    whomsoever-has-a-mother goes to the building

Another thing we can do is have the `ke` and `ka` be the same word, it won't affect our ability to decipher the statements, and other words can be used in their stay to provide some variant semantics, such as abstractions like `nu` event-of, etc. 

    mam cu kla nu dom
    mother goes to the event of the building
    (don't confuse building with the verb to build!)

We can also offer ways to order the arguments with ordinal tags, like Lojban's `fa fe fi fo fu`, but these are not strictly necessary.

    fa mam cu kla fe dom

In short, this approach is very much like Loglan and Lojban as currently defined, with only some minor adjustments.

Ordinal arguments have some nice advantages. Generally they can be more concise. They also can be very flexible in rearranging the order of arguments, which might develop subtle emphasis.

On the downside, ordinal arguments can be hard to recall beyond three or four arguments. Though most words have less than that, compounds can get a but unwieldy.

In fact, probably the largest difficulty of not have case tags at all is that compounds have a less rigorous rules for merging. We can't depend on matching up case tags. We have one of two choices. Either we accept a bit of *intuition* and *convention* in the formation of compounds (which means many will end up in dictionaries), or we can limit compounds to merging first arguments, akin to symmetrical lujvo. If we need more than that, then a connective must be used that describes the merger precisely. A common alternate would be the merging of x1 with y2 -- a transitive compound. Or we could just have both.


## The Case for Cases

In the case tag approach, instead of using order to determine argument placement, we use semantically significant tags.

    kla ka mam to dom

So in this example `ka` would mean "agent" and `to` would mean "destination". We can switch them around without issue.

    kla to dom ka mam 

Like the ordinal example we can move an argument to the front. Again, we need a predicate marker like `cu`.

    ka mam cu kla to dom

Predicates can have a default first argument, disregarding order in all other respects, then we can leave out the first argument marker and still know what it is.

    mam cu kla to dom

Now here is where this gets interesting. What if we want to say mother of mine? We can't just add the "child tag", let's call it `ge`.

    mam ge mi cu kla to dom

This doesn't work because `ge` might confused as a tag for `kla`. Not that `kla` has such a tag but another predicate might. So we need some way to calrify that the tag is at a lower level. We could use a single particle, say `be`.

    mam be ge mi cu kla to dom

That would work, but it has one downside. It is perhaps a little to easy to get confused, say it the listener misheard the `be`.

As it turns out there may be a way to avoid this. We can use a part of the morphology that is generally off limits, namely, the semi-vowels. So instead of `be ge` we can use `geia` or `geua`, maybe even `gera` and `gela`. Each can represent a lower level as required.

    mam geia mi cu kla to dom

It is doubtful that dropping more than a few levels is reasonably intelligible, so that should be sufficient, but if necessary I am sure there are ways to adjust this system to support any depth. The downside here is less concision. For every sub-agrument we will be repeating the `ia` or `ua`. Consider,

    kla toia mi froia tu cu mam
    the goer from me to you is mom

As opposed to,

    kla be to mi fro tu cu mam
    the goer from me to you is mom

It is important to note that `geia` and `geua` are not simply a compounds of `ge` and `ia` or `ua`. Rather the case tags are derived from root words that take this form according to specific rules. For example, `tor` becomes the case tag `to'a`, but it is so common we drop the `'a` to get just `to`. When using these lower level forms we put the ending back, and replace the `'` with the semi-vowel, hence we would get `toia` or `toua`.

Perhaps surprisingly, case tags can still support swap operators by using the root from which the case tag is derived. For example, since `to` is derived from the word `tor`.

    dom cu tor kla ka mam

The `to` argument moved to the front because of compounding of `kal` with `tor`, and we do not need to mark it.

The disadvantage of the case tag system is less concision and additional complexity, although not significantly so.

The real benefit is the semantic arguments. It makes it very easy to recall the arguments of predicates. Since most predicates share the same case tags, it isn't hard to quickly get a strong handle on the grammar. Also, this makes it possible for words to support more arguments without difficulty. Ordinal predicates would be essentially impossible with a dozen arguments. But with case tags they are no more difficult. 

It might also be possible for predicates to have multiple connotations. If the two connotation share none of the same case tags (except perhaps the first) then it would be possible to use the word in two different ways without confusion. This is a highly experimental notion, and may prove to be of too little use, but it is technically feasible.



