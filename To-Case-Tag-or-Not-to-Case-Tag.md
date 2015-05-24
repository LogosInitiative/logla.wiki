# To Case Tag or Not to Case Tag

After considerable thought, I've come to the conclusion that a decision has to be made whether to embrace ordinal tags or case tags. I think having both, albeit providing a great deal of flexibility, creates too much complexity. By embracing on or the other the grammar can be simplified further. Let's look at each possibility in turn. Keep in mind that some of the examples are pseudo-syntax.

## The Case for the Caseless

By fully embracing ordinal arguments, the grammar can draw upon a basic representation nearly parallel to the predicate grammar used in symbolic logic.

    kla ka mam ka dom ku
    go(mother,building)

Or to change the order of arguments, using `se`, `te` and the like.

    kla se ka dom ka mam ku
    go(building,mother)

It we wish to further elaborate on any argument, we follow the same pattern.

    kla cu ka mam ju mi ku ka dom ku
    go(mother(my),building)

In this example, `ju` is like `cu` except that it leaves the first argument as the open variable. In other words the definition of mother is `x1 is the mother of x2`, so `ju` makes x1 the selector and only x2 is left to fill in the arguments.

We don't even have to fill the arguments to alter the order.

    kla cu ka mam se ka dom ku
    go(whom-has-a-mother,building)

Another thing we can do is have the comma `ka` be other words to provide some variant semantics, such as perhaps abstractions like `nu` event-of, etc. Also, we can offer ways to order the arguments with ordinal tags, like Lojban's `fa fe fi fo fu`, but they aren't strictly necessary.

Also, I want to point out that the first argument can go on the right side of the predicate, but we have to still have a divider.

    mam se cu kla ka dom ku
    go(whom-has-a-mother,building)

They don't need to be the same word `cu`. But it has to be something. Perhaps ka could be used -- that makes sense.

    mam se cu kla ka dom ku
    go(whom-has-a-mother,building)


## The Case for Casees

Okay, the case ...

    kla ka mam to dom

Here the particles have semantic meaning. `ka` means "agent" (more or less) and `to` means "destination". We can switch them around with issue.

    kla to dom ka mam 

Like the ordinal example we can move an argument to the front.

    ka mam cu kla to dom

Of course, then we need a predicate marker like `cu`. It would be okay to have a default first argument I think, disregarding the order in all other respects, then we can leave out the first argument marker and still know what it is.

    mam cu kla to dom

Now here is where this gets interesting. What if we want to say mother of mine? We can't just add the tag `ge`.

    kla ka mam ge mi to dom

Because that might be confused with the a tag for `kla`. Not that `kla` has such a tag but another predicate can. So we need some way to distinguish that the tag is at a lower level. We could use a single particle, say `be`, as in `be ge`. That would work. But it turns out that we can use a part of the morphology here that is generally off limits, namely, the semi-vowels. So instead of `bege` we can use `geia` or `geua`, maybe even `gera` and `gela`.

    kla ka mam geia mi to dom

