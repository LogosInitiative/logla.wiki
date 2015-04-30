I am starting to wonder if the whole idea of a predicate-based language, at least in the form that Loglan/Lojban  render it, is a joke. What makes me say that? That more I consider the Modal Tags (CLL, Ch. 6 Sec. 17) the more the idea of arguments slots seems childish. With the potential exception of a few tags, Lojban could be spoken without ever using arguments. Consider:

    mi cu klama seka'a ti ra'i le mi zduni zau le mi mamfa
    I go to here from my home approved-by my mom

Other than the initial `I cu klama` no predicate arguments were utilized in this sentence. And even the one exception could be replaced with `goa mi`. It's modal tags all the way down. So what is the point of arguments exactly? Is is merely brevity? The ability to shove the same meaning into:

    mi cu klama ti le mi zduni zau la mi mamfa

That make sense for the first two arguments. The third is on the fence. Beyond three it is clearly moot, considering how hard it can be to recall what those arguments slots mean. Which is probably why almost all modern natural language work in this very way -- a simple SVO structure and modal tags, called *prepositions* for everything else.

To be perfectly clear about all this, it is important to realize that modal tags are not case tags. They do not simply give a name to an argument slot. Rather they are predicates in themselves.

If we have a sentence.

    mi cu klama 
    I go

And we add a modal tag,

    mi cu klama gu'a le dargu
    I go above the road

What are we really saying? The problem here is we tend to read this like it English, but it is not. This is not saying, the place I am going is above the road. To do that would require using a *destination* tag. Rather this is simple saying that the act of going as a whole was above the road. This is more obvious if we add add a destination.

    mi cu klama la baston. gu'a le dargu
    I go to Boston above the road.

If we were to write this out in functional predicate style it would be like this:

    gu'a(klama(mi, la baston), dargu).

Does it seem odd that `gu'a` is a predicate? It should, because somehow gu'a in this sentence is acting as both a tag and it's own predication. When we use case tags, we are essentially assigning places of the predicate by name, a type of pronoun assignment. But when we add a tag that is not part of the predicates definition, we are effectively adding a predication that takes the original predicate as an argument.

This is what concerns me, because it means that the special tags might not be very necessary. Rather we simply need a predicate that means the same and a pronoun to refer to prior predication, e.g. lets say `du` refers to the last predicate and `gutta` is a predicate that means `x is above y`.

    mi cu klama la baston. .e du gutta le dargu
    I go to Boston and the going is above the road.

No doubt this could be done with a relative clause too, something like

    mi cu klama po gutta le dargu poi la baston.

