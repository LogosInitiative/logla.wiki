# Definite Operator 

**VERY MUCH A WORK IN PROGRESS**

What is `le`? This essentially the word `the` in English.

There is actually a surprising amount of [consternation][1] over this simple little term.

Here we will try to put forth a simple theory to settle the question, at least in so far as speaking Logla is concerned.

As with most any analysis of communication we must take into account the *persons* of speech, in particular, the speaker and the audience. In a conversation, of course, these roles frequently swap place. So let's refer to these people simply as the *participants* of conversation.

Each participant has a *conceptual realm* from with all their thoughts, and thus all of their utterances, make reference. Conceptual realms are unlike the realm of *Reality* in that they are composed of many *potential realities*. When conversing, participates construct a *collective conceptual realm* --a subset of their own realm which they *infer* to coincide with those of the other participants. That collective realm is in part presupposed by social and circumstantial factors. But it is rapidly narrowed and expanded, and assuming successful communication, more precisely coincident, through the course of a conversation.

To idealize the problem set we presuppose a perfect coincidence between each individual idea of the collective realm, into a a single collective realm we shall call the *conversational context*. We can think of this context as a stack of suppositions. Every time someone speaks, one or more suppositions are added to the stack.

With this framework in place we are ready to define `le` in terms of a simple algorithm. (I would like to do in propositional logic, but as a programmer it is much easier for me to think it algorithmic terms. I will leave the the logical form to others).

If one were to say `le P` where P is some predicate, and C is the conversational context, it simply means, if 

    for each x in C
      if P(x) && S = P
    end
    C << P(x)


    ¬(x ∈ C ∧ P(x)) → x ∈ C ∧ P(x)
    x ∈ C ∧ P(x) → x

 `∃x: P(x) ⇒ T ∧ P(x) → x`. In plain terms, *there exists some x such the P(x) is unconditionally true and thus implies x*. This may seems impossibly simple in light of the complex dialogues of major philosophers, but their consternation all derive from presupposing that the reference is in the realm of *Reality*. It is not. It is simply a presupposition added to the collective conceptual realm of conversation. Veridical evaluation of any such reference is left strictly for a separate process of consideration. We could of course state it terms of Reality by adding the conversation context into equation, it would be something like:

    (∃x: P(x) ⇒ T) ∈ C

[1]: https://en.wikipedia.org/wiki/Definite_description