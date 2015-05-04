Consider the following Lojban words.

    barja    x1 runs on x2 using limbs x3 with gait x4
    bajykla  k1 runs to destination k2 from origin k3 via route k4 using limbs b3 with gait b4

Does the first definition of run seem at all like the typical notion of "running"? Of course not! The second word, `bajykla` is what running is all about. While it's kind of neat how `bajykla` is a lujva composed of `barja` and `klama`, being "neat" isn't high in my list of criteria for well defined words. 

At the very least I would argue that `barja` really means "treading", as in "running on a tread mill", since the definition has no arguments whatsoever for origin or destination. That would be satisfactory. But I suspect that is not what the definer really had in mind. I think rather, they simply left those arguments out, as if we could sensibly talk about running without them. They did so because a) they wanted the definition to stay under five arguments and b) they knew that a lujvo could be formed with klama. Those are horrible reasons. It's just that they are not particularly good ones either.

I have general principle about word definitions: *be true to the word*.

    barja    x1 runs to destination x2 from origin x3 via route x4 on surface x5 using limbs x6 with gait x7 at speed x8

Now that's running!

But, ugh, so may arguments. It would be so impractical to make good use of those later arguments. The Lojban grammar.

But perhaps there is a simple solution. Instead of stringing along all of the arguments in a single line, they could be organized into subgroups.

    barja    x1/y1 runs to destination x2/y6 from origin x3/y7 via route x4/y8 at speed x5;
                        on surface y2/x6 using limbs y3/x7 with gait y4/x8 at speed y5

So `barja` would have two **connotations**. The each with a different order of arguments. Different connotations can be referenced via a special set of cmavo for selecting them. These would be similar to `se te ve xe`. For lack of better options at the moment I will simply refer to these as `se' te' ve' xe'`. By placing one of these cmavo in front of the word it, the meaning takes on one of the other connotations. The connotations could use any variety of order of the arguments, but a word could have not more than five connotations. 

For ease of understanding we can organize such a definition into a table.

| run            |      |  se' |
|----------------|------|------|
| runner         |  x1  |  y1  |
| to destination |  x2  |  y6  |
| from origin    |  x3  |  y7  |
| via route      |  x4  |  y8  |
| at speed       |  x5  |  y5  |
| on surface     |  x6  |  y2  |
| using limbs    |  x7  |  y3  |
| with gait      |  x8  |  y4  |

I had always wondered how well Loglan/Lojban would fair without connotations. I thought it might be too much of a handicap. But now it can have it's own kind of connotations, one that would expand the capability of the vocabulary an order of magnitude. Now *that* is pretty neat.

## Expressing Connotations in the New Grammar

To apply this idea to the new grammar, first notice that the predicate of a sentence lacks a case-tag -- naturally since adding one would nominalize it and render it a non-relational "is". This provides the prefect place to attach a connotation "tag".

The particular words haven't been decided upon, but for an example let's define `ca` to reference the primary connotation and `le` the secondary.

    mi bajca ti
    I run to here.

    mi bajle ti
    I run on this-surface-here.

Connotations can also be used in normialized forms with ordinal tags (there's no reason to use them with other tags). In that usage they are *modal*.

    ta bajlefe
    That is a running-surface.
 