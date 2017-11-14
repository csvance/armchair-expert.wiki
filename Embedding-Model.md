## A->B
ArmchairExpert uses an embedding structure similar to a traditional Markov-chain, with a few extra systems added on. This means at its core, it is built around one word being used before another, or an A->B relationship:
![](https://s3.amazonaws.com/armchair-expert/images/WordRelationship.jpeg)

## Neighborhood Window
In addition to this type of basic word embedding involving the relationships between directly connected words, the  embedding system also uses a window function which cuts the a sentence into chunks, connecting words which are used in close proximity but not directly together. Behind the scenes, this is done using an A->B relationship for each word with each other word in the window, with a few constraints.

### Window Optimizations
- To create a chunk, first raw input is divided into lines, then into sentence groups using certain punctuation in the set of [.?!;]
- By doing this, we cut down on potentially wasteful relationships extending beyond the immediate sentence context as our window function often is limited from going left or right.
- Words that are not in a desirable embedding PoS are excluded from the chunk, such as pronouns, as their usage is purely generic, and not useful for this type of word embedding.
- Each word in the chunk is iterated through against each other word, and if the distance is more than one word away from the other word and less than or equal to the window size, a neighbor relation is created between them.
- By using these optimizations, we can reduce much of the complexity typically associated with a window value > 1 with minimal cost in embedding accuracy for our purposes.

## Ratings
Individual words, neighborhood windows, and word relationships all have ratings, which correspond to how often they appear in text and how often humorous reactions are detected to them. These ratings affect how often the Markov Decision Process will decide to use them.

## Part of Speech (PoS)
Parts of Speech are embedded using a probability tree, ensuring the bot will always output sentence structures consistent with what it was trained with.

## Replies
Replying utilizes a Markov Decision Process using our word embedding model to randomly generate sentences:
![](https://s3.amazonaws.com/armchair-expert/images/MarkovDecisionProcess.jpeg)