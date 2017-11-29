# Ideas

## Multiple embedding networks relating from subject words (NOUN, VERB, HASHTAG) to various PoS

### NOUN
`NOUN -> ADJ`
`NOUN -> VERB`
`NOUN -> NUM`
`NOUN -> SYM`
`NOUN -> HASHTAG`
`NOUN -> EMOJI`
`NOUN -> URL`
### VERB
`VERB -> ADV`
`VERB -> NOUN`
`VERB -> NUM`
`VERB -> SYM`
`VERB -> HASHTAG`
`VERB -> EMOJI`
`VERB -> URL`
### HASHTAG
`HASHTAG -> NOUN`
`HASHTAG -> VERB`
`HASHTAG -> ADV`
`HASHTAG -> ADJ`
`HASHTAG -> SYM`
`HASHTAG -> EMOJI`
`HASHTAG -> URL`

## Generation Process
1. Decide on subject word (NOUN or VERB or HASHTAG)
2. Fill in all NOUN, VERB, HASHTAG based on subject
3. Fill in all URL based on proximity with subject words. If no other subject PoS exists in the sentence structure, use the chosen initial subject word.
4. Fill in all ADJ, ADV based on proximity with NOUN and VERB
5. Fill in all EMOJI based on proximity with NOUN, VERB, ADJ, ADV, HASHTAG
6. Fill in all other PoS using a uniform distribution of collected words in relational database

## Automated Training
* All unsupervised training operations should be able to be called in an automated fashion:
* PoS Tree
* Capitalization
* Word Embeddings

## Scheduled Training
* If the words in the embedding networks never change, the bot can become stale
* Moving from a RDBMS model to a neural network model, updating weights based on reactions may not be completely intuitive, and we can't just add new words on the fly
* The entire neural net should be regenerated for subject words every night
* Feed lines that generated good reactions multiple times
* Keep track of line reactions in the lines table, instead of word, wordassoc, and wordrelation
