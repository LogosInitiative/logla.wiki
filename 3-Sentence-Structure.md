# Sentence Structure

Logla sentences are *logical predications*. Statements are made by assigning subjects to a predicate. The subjects are also predicates, but are nominalized by usage. For instance, the word `baj` means "X runs" when used as a predicate, but as a subject it means "X is a runner". Yet these two readings mean the same thing! Tense and aspect modifiers are required to make a more precise distinction.

Sentences are made up of a sequence of clauses. Each clause designates some part of the predication. With few exceptions, every sentence has at least a predicate clause. This is the clause that gives the sentence its overall meaning and dictates the expected form of the rest of the sentence. For the technically minded, this form is known as the predicate's *type signature* or *type interface*. The remaining clauses fill-out the places of the predicate.

    ti cu mam mi
    This is my mother.

In this sentence `mam` means mother and `ca` is a *predicate tag* indicating that we are using `mam` as the predicate of the sentence. Since `ti` appears before the predicate and no other designation is given, it is taken to fill the first argument of `mam` -- the one that is a mother. `mi` is the second argument of the predicate, mother-of-whom.

    mam mi cu kam fa dom
    my mother goes to a building

How do we tell the clauses apart? The easiest to distinguish are pronouns. When given by themselves they fill a sumti place. For all others, certain structure words called *articles* are used that serve the additional duty of deliminator. The word "article" comes from the Latin *articulus* "small connecting part", diminutive of *artus* "joint". With respect to delimitation, there two kinds of articles, those that mark predicates (bridi) and those that mark arguments (sumti).

## Predicate Articles

We have already introduced the most innocuous of predicate delimiters, `cu` has no other meaning that to mark a predicate clause. It is used when the speaker has no need to further qualify a predicate. In other words, the speaker knows that context alone is sufficient. However other predicate articles can be used to to mark the predicate clause and effect the meaning of the predicate.

Temporal tense and aspect articles can set off a predicate clause, while qualifying the predication range in time.

    pa    past
    nau   present
    fu    future

    ?     incomplete
    ?     complete

Tense and aspect articles can be used with argument clause, but never to delimit the argument clause.

Subjunctive articles

    ?     must
    ?     should

Vocative articles

    ?     command/order
    ?     polite request


## Argument Articles

The most basic sumti article is `lo`. It's a selector operator with a meaning similar to the existent **E** of symbolic logic, *there exists an X such that*. The predication that follows then specifies the "such that". The *X* refers to the first argument of the predicate. It is in this way that we reference things in the conversational context.

Lets consider the word `mam` which has the meaning "x1 is the mother of x2". To say "lo mam" means, in a very long-winded way, "in the context of our conversation there is an X such that X is a mother, or mothers, and it is this to which I refer".

The article `lo` is the default mode of selection. There are other ways to delimit sumti in a sentence, and in these case `lo` can be omitted, but assumed to be present.

One of these alternates is via ordinal case tags, `fi fa fe fo fu`. These tags identify the particular argument of the bridi that the sumti fills by numerical order. (**NOTE: These will probably change, as they are going to be used much more often than in Lojban, `f` might not be the best consonant. Also we should ask, is using the same consonant for all of these too susceptible to misinterpretation?**)

    mam cu kam fa dom fe gerk
    the mother goes to the building from the dog

The nice thing about using ordinal tags is the ease with which arguments can be moved around. For instance we can make that exact same claim as above while swapping the order of the last two arguments.

    mam cu kam fe gerk fa dom 
    the mother goes from the dog to the building

It's important to remember that these are relative references to the predicates arguments. If we were to adjust the order of the arguments with a conversion article, we would likewise need to adjust the use of the ordinal tags.

    gerk cu se kam fe mam fi dom 
    from the dog, the mother goes to the building

In all of the cases there is an implicit `lo` present. It's perfectly acceptable to be explicit.

    lo gerk cu se kam fe lo mam fi lo dom 

Another article that serves as common deliminator are case tags. These work like the ordinal tags but identify the argument of the bridi by name.

    mam cu kam tau dom fro gerk
    the mother goes to the building from the dog

Unlike the ordinal tags, case tags are absolute. Conversion articles do not effect their meaning.

So far we have demonstrated to identify argument places by number or by name, except for the first argument. This is because we can allow the order the arguments occur to dictate their argument placement. So the first argument rarely needs demarcation just to specify its placement (although we can).

The cleanest way to allow order itself to determine the argument placement for the remaining slots is by using the *null article*, `nu`. It does nothing but effectively separates the arguments. In fact, in the prior examples using case tags we can assume a default `nu` is present.

    mam cu kam lo dom lo gerk
    the mother goes to the building from the dog

**Unfortunately SE and freinds can't do this b/c they can be used almost anywhere. What to do?**

, `se`, `te`, ... (in Loglan `nu`, `fu` and `ju`; in Lojban `se`, `te`, `ve` and `xe`). 
The next is `se` which does the same, but it also brings the second argument of sumti predicate to the fore. For instance, we can say

    se kam
    destination

A special conversion article is the *infinitive article*

    ni    in-itself (infinitive)

For example we might say:

    mi cu fav ni ruj

Notice we did not say `nu ruj` because `ruj` means `X is red in color`, so `nu ruj` would mean "thing(s) that are red in color". But saying `ni ruj`, we are referring the predicate as the thing-in-itself. Dictionary entries will often give the definition of this usage to make a predicates meaning clear. The infinitive is special in that it makes no sense to use it in combination with conversion articles.

Then there are the *abstract articles* ...

    event/act of
    property of
    quantity of
    truth of
    predication of

These abstractors are more complicated, in that they are short-hand form of predicates that take a whole bridi as argument.

I'm sure at this point, if you are already familiar with Loglan or Lojban, you are wondering where `la`, `le`, `lo` and friends got off to. Not to worry. In Logla, the assumption is always `lo`. So in all the examples above you can imagine there's an implicit `lo` involved. To adjust verdacity (Lojban's `le`) we simply use a supplemental article.

    mi cu fav le ruj
    I favor the things-*I-describe-as*-green
 
All and Existent ...

    existent (at least one)
    all (each individual)
    mass (all as a unit)
