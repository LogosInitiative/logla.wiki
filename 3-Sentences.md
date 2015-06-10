# Sentences

Logla sentences are *predications*. Statements are made by assigning subjects to a predicate. The subjects are also predicates, but are *nominalized* by this usage. For instance, the word `baj` means "X runs" when used as a predicate, but as a subject it means "X is a runner" or "X is able to run". Yet these variant readings all mean essentially the same thing! In order to make a more nuanced distinction, tense and aspect modifiers required.

Sentences are made up of a sequence of clauses. Each clause designates some part of the predication. With few exceptions, every sentence has at least a predicate clause. This is the clause that gives the sentence its overall meaning and dictates the expected form of the rest of the sentence. For the technically minded, this form is known as the predicate's *signature* or *interface*. The remaining clauses fill-out the places of the predicate.

    ti cu mam mi
    This is my mother.

In this sentence `mam` means mother and `ca` is a *predicate marker* indicating that we are using `mam` as the predicate of the sentence. Since `ti` appears before the predicate and no other designation is given, it is taken to fill the first argument of `mam`, the one who is a mother. `mi` is the second argument of the predicate, the mother-of-whom.

    mam mi cu kam fa dom
    my mother goes to a building

How do we tell the clauses apart? The easiest to distinguish are pronouns. When given by themselves they fill a sumti place. For all others, structure words called *articles* are used. Articles serve the role of a marker, but the also can serve a semantic role on the clause the are delimiting. The word "article" comes from the Latin *articulus* "small connecting part", the diminutive of *artus* meaning "joint". With respect to delimitation, there are two kinds of articles, those that mark off predicates, such as `cu`, and those that mark off arguments.

## Predicate Articles

We have already introduced the most innocuous of predicate articles, `cu` has no other meaning that to mark a predicate clause. It is used when the speaker has no need to further qualify a predicate. In other words, the speaker knows that context alone is sufficient. Other predicate articles can be used to to mark the predicate clause and effect the meaning of the predicate.

Temporal tense and aspect articles can set off a predicate clause, while qualifying the predication range in time.

    pa    past
    nau   present
    fu    future

    ?     incomplete
    ?     complete

Tense and aspect articles can be used with argument clauses too, but never to delimit the argument clause.

Subjunctive articles

    ?     must
    ?     should

Vocative articles

    ?     command/order
    ?     polite request


## Argument Articles

The most basic argument article is `lo`. It's a selector operator with a meaning similar to the existent **E** of symbolic logic, *there exists an X such that*. The predication that follows then specifies the "such that". The *X* refers to the first argument of the predicate. It is in this way that we reference things in the conversational context.

Lets consider the word `mam` which has the meaning "x1 is the mother of x2". To say "lo mam" means, in a very long-winded way, "in the context of our conversation there is an X such that X is a mother (or mothers), and it is this to which I refer".

The article `lo` is the default mode of selection. There are other ways to mark argument clasuses in a sentence, and in these cases `lo` can be omitted. It is assumed to be present.

One of these alternates is via *ordinal tags*, `fi fa fe fo fu`. These tags identify the particular argument of the bridi that the sumti fills by numerical order. (**NOTE: These will probably change, as they are going to be used much more often than in Lojban, `f` might not be the best consonant. Also we should ask, is using the same consonant for all of these too susceptible to misinterpretation?**)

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
