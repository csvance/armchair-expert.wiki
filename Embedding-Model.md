## A->B
ArmchairExpert uses an embedding structure similar to a traditional Markov-chain, with a few extra systems added on. This means at its core, it is built around one word being used before another, or an A->B relationship:
![](https://s3.amazonaws.com/armchair-expert/images/WordRelationship.jpeg)

## Neighborhood Window
In addition to this type of basic word embedding involving the relationships between directly connected words, the  embedding system also uses a window function which cuts the a sentence into chunks, connecting words which are used in close proximity but not directly together. Behind the scenes, this is done using an A->B relationship for each word with each other word in the window, with a few constraints.
- Words that are not in a desirable embedding PoS are excluded from the window, such as pronouns, as their usage is purely generic, and not useful for this type of word embedding.

## Ratings
Individual words, neighborhood windows, and word relationships all have ratings, which correspond to how often they appear in text and how often humorous reactions are detected to them. These ratings affect how often the Markov Decision Process will decide to use them.

## Part of Speech (PoS)
Parts of Speech are embedded using a probability tree, ensuring the bot will always output sentence structures consistent with what it was trained with.

## Replies
Replying utilizes a Markov Decision Process using our word embedding model to randomly generate sentences:
![](https://s3.amazonaws.com/armchair-expert/images/MarkovDecisionProcess.jpeg)