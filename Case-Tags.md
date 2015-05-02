## What are Case Tags?

Case Tags are structure words that name the argument slots of predicates. By giving the argument slots these  *tags*, they can be referenced without dependence on their ordinal positions. Tag names are not unique to each predicate (such a scheme would defeat the purpose). Rather, predicates draw from a common pool of tags and assign them according to similarity of role. These roles are the cases, hence the term *case tag*.

Taking into account all the possible combinations of tags, predicates can be grouped according to the tags they support. Each group represents an *archetypal predicate*. All predicates belong to an archetype. If you know the archetype of a word than you also know its case tags. (But not necessarily the order of those tags!)

In addition to a word's specific archetype, all words share a common *ordinal* archetype. This archetype simply assigns a number to the most significant arguments of a predicate. In Lojban these are named `fa fe fi fo fu`.

Natural languages typically use prepositions as case tags and tend to lump multiple cases into the connotations of the same words. Words like the English "by" can have many different connotations dependent wholly on context.

Case tags are very similar to types in programming language. ...

## Loglan's Optional Case Tags

Loglan has a set of case tags, largely patterned after natural language.

| Logla' | Loglan | Lojban | English  | Meaning                                        |
|--------|--------|--------|----------|------------------------------------------------|
|        | beu    |        | in       | Patients, Parts, Properties                    |
|        | cau    |        | by,for   | Quantities, Amounts, Values                    |
|        | dio    |        | to,for   | Recipients, Beneficiaries, Destinations        |
|        | foa    |        | in,of    | Wholes, Sets, Collectivities                   |
|        | goa    |        | than     | Greaters in greater/lesser than relations      |
|        | jui    |        | than     | Lessers in greater/lesser than relations       |
|        | kao    |        | by       | Actors, Agents, Doers                          |
|        | neu    |        | under    | Conditions, Fields, Circumstances              |
|        | pou    |        |          | Products, Outputs, Purposes                    |
|        | sau    |        | from     | Start, Sources, Origins, Reasons, Causes       |
|        | veu    |        | by,via   | Events, States, Deeds, Means, Routes, Effects  |

Even with such a small set, or perhaps because it is such a small set, there is significant debate as to which tags are appropriate for which arguments.

### Lojban's Modal Tags

Lojban has *Modal Tags*. As it turns out this is a rather confused mismash of actual case tags and a select set of predicates, simplified and converted to structure words for convenience of speech. Grammatically, they are used as if they were case tags, but in fact they are not. Most of these modal tags are the BAI selma'o listed in Chapter 9, Section 17 of the CLL.

After careful consideration, I have realized that most of Lojban's modal tags are not case tags. Rather they are a short-hand for abstract predicates -- a way to more concisely add a secondary fact to a sentence. For example, `sepu'a` in-order-to-please, is just a way to say `se pluka` on an event abstraction of the rest of a sentence.

Consequently I have realized there are far fewer case tags then I realized. Still considerably more then Loglan's mere eleven -- we can be more precise than that, but nothing in the range of the hundred or two that I expected. Now I expect there will be no more than a few dozen. That might seem like a good thing, but it has a serious downside in that the semantic space is far less utilized. The same case tags will be repeated frequently, only out-done by the reiterations of `le` and `lo`.

I want to given an example, just to be clear about what I mean. Take the word `kam` as the root for `come/go`, than `kamdio` can mean place-that-is-gone-to. That makes perfect sense because `dio` is the tag of the first argument of `kam`. However, if one said `kamni'a`, literally `go down`, one might think that means place-below-that-is -gone-*to*. But it does not, because no where in that word is the idea of *to* actually mentioned. It could just as well be *from*, or *via*. In other words, strictly as given, it is non-nonsensical.

On the other hand, perhaps there is an opportunity here to solve the following issue with the grammar. Because the case tags when used to mark off a sumit are the same as the tags appended to root words, it can at times be a little daunting to decipher what is being said.

    mi kam-cu dio bajkam-dio ti.
    I go to the-place-run-to from here.

Notice the two uses of `dio`. While technically correct, one can see how a slight mishearing could lead one to think `mi kam-cu dio ti` -- I was coming here. If there were perhaps some additional dimension applicable to end-tags, e.g. `dia` and `diu` as meaningful variants of `dio`, then this (albeit minor) issue would be moot as would the issue of a such a limited set of case tags. That's kind of putting the cart before the horse, but it's worth consideration.

## Predicate Archetypes

All Predicates deal with state and changes of state. Thus all archetypes are topical translations of the basic factors for describing states and their changes. 

    State

    Patient  - The medium of change.
    Origin
    Destination
    Route/Method
    Means/Tool

    Agent
    Agent-Patient        Agent and patient are the same. (e.g. )
    Agent-Origin         Agent and origin are the same. (e.g. give)
    Agent-Destination    Agent and destination are the same. (e.g. take)


Having a clear understanding of case tags and a theory of archetypal predicates, Logla' has a larger and more refined set of case tags.

### Ordinal Archetype

| Logla' | Loglan | Lojban  | Meaning                                   |
|--------|--------|---------|-------------------------------------------|
|        |        | fa      | 1st Slot                                  |
|        |        | fe (se) | 2nd Slot                                  |
|        |        | fi (te) | 3rd Slot                                  |
|        |        | fo (ve) | 4th Slot                                  |
|        |        | fu (xe) | 5th Slot                                  |

### Identity Archetype

* Identity - There is only one identity tag, use any number of times to identity two distinctly named things as one and the same.

### Similarity Archetype

* Reference
* ? Target

### Qualitative Archetype

* Patient -
* Quality -

### Comparative Archetype

* Greater - The greater of the two things being compared. (e.g. **This** weighs more than that.)
* Lesser - The lesser of the two things being compared. (e.g. This weighs more than **that**.)
* Value - The relative value of the comparison. (e.g. He is taller by **two feet**.)
* Standard - The standard or reference frame by which a comparison is made.

### Patient-State Archetype

* Patient - One who experiences a state of being.
* State - A state of being.

### Transference Archetype

* Patient
* Origin
* Destination

There a four sub-types of the transference archetype, one for each possible pairing with an agent. The agent may be an additional tag, or the agent may be the same as the patient, origin or destination. These can be referred to as the *Agent Transference Archetype*, the *Agent-Patient Transference Archetype*, the *Agent-Origin Transference Archetype* and the *Agent-Destination Transference Archetype*, respectively.

### Exchange Archetype

The exchange archetype is similar to the transference archetype. It differs only by having a second object (patient) with is transferred back from the destination to the origin. The quintessential example of this is the act of purchasing a product. 

This is not a complete list of archetypes. There are still a wide variety of less common possibilities.

In addition, some tags are universal. They apply as well to any, or almost any, archetype. For example, the Result tag is useful in nearly any context. These tags are thus left out of the archetype listing as they are inconsequential to their distinction.


## List of Tags

1. Agent - (e.g. **He** does.)
2. Agent + Origin - (e.g. **He** gives.)
3. Agent + Destination - (**He** takes.)

4. Object - (e.g. He gives **it** to me.)

7. Origin (e.g. He came from the **store**.)
5. Destination - (e.g. He gives it to **me**.)

6. Location - Place at which (He stayed **here**.)
7. Location + Origin (e.g. He came from the **store**.)
8. Location + Destination (e.g. He went **home**.)
9. Time - (e.g. We ate **early**.)
10. Time + Origin - (e.g. We begin in the **morning**.)
11. Time + Destination - (e.g. He arrived a **dawn**.)
12. Route - (e.g. He traveled via the **road**.)
13. Instrument - (e.g. He hit it with his **hand**.)
14. Method - (e.g. He fixed it with the **instructions**.)
15. Circumstance - (e.g. He did it because of the **heat**.)
16. Result - (e.g. He molded it into a **house**.)
17. Purpose - (e.g. He did it to **win**.)
18. Composition - Material cause or property (e.g. He made it of **wood**.)
19. Comparative Greater - (e.g. **This** weighs more than that.)
20. Comparative Lesser - (e.g. This weighs more than **that**.)
21. Comparative Equality Reference - (e.g. Dogs are similar to **wolves**.)
22. Comparative Equality Target - (e.g. **Dogs** are similar to wolves.)
23. Comparative Standard -
24. Value - The degree, level, quantity or amount. (e.g. It costs a **dollar**).
25. Patient - (e.g. **I** feel great.)
26. State - (e.g. I feel **great**.)
27. Whole - (e.g. The cub belongs to that **pride**.)
28. Part - (e.g. The **cub** belongs to that pride.)
29. Form - (e.g. It appeared **spherical**.)
30. Manner - (e.g. He ran **hard**.)

Events, Deeds, Means, Effects (by,via)?
Possession ?


## New Grammar

Since case tags derive from root words, a speaker can be redundant by using a root and it's derived tag together. For example, in Lojban `gau` is derived from `gasnu`. In Logla' let us assume the root is `gas`, then `gas gau` would be a rather redundant way to say "doer", literally "the doer of doing".


I have been trying to work out a modified grammar that works in case tags, both in identifying the arguments of the selbri and the internal positions of the sumti. It is not proving easy.

    mi kam cu la run fe la spein.
    I come/go to the running destination from Spain.

Notice that if we change `fe` to the case tag `dio` ambiguity ensues.

    mi kam cu la run dio la spein.

Technically it is still decipherable, but just barely. It only works if the end-tags are mandatory. If we all the other tags we can see why more easily.

    kao mi kam cu dio la run dio sau la spein.

It may suffice, but it gets worse trying to complete more information about `la run`. A complete relative clause does the trick,

    kao mi kam cu dio la run poi dio ke'a sau lo pak ko'u sau la spein.

But using the Loglan je/jue short-cuts gets even hairier. Should the clause go between `run` and `dio` or after `dio`?

    kao mi kam cu dio le run je sau le pak fa dio sau la spein.
    kao mi kam cu dio le run dio je sau le pak fa sau la spein.

It would seem that the second it would have to be the first least the second `dio` be thought an additional term in the relative clause. 

    kao mi kam cu dio le run dio je sau le pak fa sau la spein.

It's not as bad to *see* if the end-tags are join with the word they modify.

    kao mi kam cu dio le rundio je sau le pakfa sau la spein.


## Tag Modifiers, The New Modals

Note that if a word has a `-` before or after it is intended to be used as a prefix or suffix on related words, but it can still be used alone.


### Existential

| Logla' | Loglan | Lojban | Meaning                                   |
|--------|--------|--------|-------------------------------------------|
|        |        |        | Identity                                  |
|        |        |        | Same, Alike                               |
|        |        |        | Nature, Essence  (e.g. childhood)         |
|        |        |        | Spirit                                    |

### Casual

| Logla' | Loglan | Lojban | Meaning                                   |
|--------|--------|--------|-------------------------------------------|
|        |        | ri'a   | Agent                                     |
|        |        | gau    | - Intentional Agent, Doer                 | 
|        |        |        | - Indirect Agent, Instigator              |
|        |        |        | - Incidental Agent                        | 
|        |        |        | Patient                                   |
|        |        | va'u   | Recipient                                 |
|        |        |        | - Incidental Recipient, Beneficiary       |
|        |        |        | Agent = Patient, Reflexive Agent          |
|        |        |        |                                           |
|        |        | sema'e | Material Composition                      |
|        |        | sepa'u | Part                                      |
|        |        | sepi'o | Means, Tool , Instrument                  |
|        |        | ki'u   | Purpose, Goal                             |
|        |        |        | Circumstance                              |
|        |        | ja'e   | Result                                    |

### Spacial Modifiers

If use alone, they imply a Locative Tag.

| Logla' | Loglan | Lojban | Meaning                                   |
|--------|--------|--------|-------------------------------------------|
|        |        | ga'u   | Above                                     |
|        |        | ni'a   | Below                                     | 
|        |        | ca'u   | Front, Bow                                |
|        |        |        | Behind, Aft                               |
|        |        | zu'a   | Left, Starboard                           |
|        |        | ri'u   | Right, Portside                           |
|        |        | ne'i   | Inside, Within                            |
|        |        |        | Outside                                   |
|        |        |        | Contact, Touching                         |
|        |        |        | Near                                      |
|        |        |        | Within Range                              |
|        |        |        | Out of Range                              |
|        |        | be'a   | North                                     |
|        |        |        | West                                      |
|        |        |        | East                                      |
|        |        |        | South                                     |

### Temporal Modifiers

| Logla' | Loglan | Lojban     | Meaning                                   |
|--------|--------|------------|-------------------------------------------|
|        |        | pu         | Before                                    |
|        |        | ba         | After                                     |

### 

Lojban has separate modifiers for space vs time.

|        |        |         | Touching                                  |
|        |        | -vi,-zi | Near                                      |
|        |        | -va,-za | Midway                                    |
|        |        | -vu,-zu | Far                                       |

### Quantitative

| Logla' | Loglan | Lojban | Meaning                                   |
|--------|--------|--------|-------------------------------------------|
|        |        | mau    | Greater                                   |
|        |        | me'a   | Lesser                                    |
|        |        | sedu'i | Equal                                     |

### Other

| Logla' | Loglan | Lojban | Meaning                                   |
|--------|--------|--------|-------------------------------------------|
|        | pua    |        | Word, Grammatical term                    |
|        |        |        |                                           |


