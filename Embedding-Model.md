## A->B
ArmchairExpert uses an embedding structure similar to a traditional Markov-chain, with a few extra systems added on. This means at its core, it is built around one word being used before another, or an A->B relationship:
![](https://s3.amazonaws.com/armchair-expert/images/WordRelationship.jpeg)

## Neighborhood Window
In addition to this type of basic word embedding involving the relationships between directly connected words, the  embedding system also uses a window function which cuts the sentence group into chunks, connecting words which are used in close proximity but not directly together. Behind the scenes, this is done using an A->B relationship for each word with each other word in the window.
![](https://s3.amazonaws.com/armchair-expert/images/WordNeighbor.jpeg)
### Window Optimizations
- To create a chunk, first raw input is divided into lines, then into sentence groups using certain punctuation in the set of [,.?!:;]
- By having this division done before creating chunks, the resulting window is far more natural in representing embeddings than would have been possible by simply dividing into chunks.
- Words that are not in a desirable embedding PoS are excluded from the chunk, such as pronouns, as their usage is purely generic, and not useful for this type of word embedding.
- Each word in the chunk is iterated through against each other word, and if it is more than one word away from the other word, a neighbor relation is created between them.
- By using these optimizations, we can achieve better performance than the Skip-gram model with the same window size for minimal to no tradeoff.
![](https://s3.amazonaws.com/armchair-expert/images/w2.png)
![](https://s3.amazonaws.com/armchair-expert/images/w4.png)
![](https://s3.amazonaws.com/armchair-expert/images/w8.png)
![](https://s3.amazonaws.com/armchair-expert/images/w16.png)

## Ratings
Individual words, neighborhood windows, and word relationships all have ratings, which correspond to how often they appear in text and how often humorous reactions are detected to them. These ratings affect how often the Markov Decision Process will decide to use them.

## PoS
Parts of Speech are embedded using an A->B relationship, which is also effected by frequency of use, but not reactions.

## Replies
Replying utilizes a Markov Decision Process using our word embedding model to randomly generate sentences:
![](https://s3.amazonaws.com/armchair-expert/images/MarkovDecisionProcess.jpeg)