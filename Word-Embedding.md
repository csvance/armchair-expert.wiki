# Ideas

## Multiple embedding networks relating forwards from subject words (NOUN, VERB, HASHTAG) to PoS

### NOUN
`NOUN -> ADJ`
`NOUN -> VERB`
`NOUN -> NUM`
`NOUN -> SYM`
`NOUN -> HASHTAG`
`NOUN -> EMOJI`
### VERB
`VERB -> ADV`
`VERB -> NOUN`
`VERB -> NUM`
`VERB -> SYM`
`VERB -> HASHTAG`
`VERB -> EMOJI`
### HASHTAG
`HASHTAG -> NOUN`
`HASHTAG -> VERB`
`HASHTAG -> ADV`
`HASHTAG -> ADJ`
`HASHTAG -> SYM`
`HASHTAG -> EMOJI`

## Generation Process
1. Decide on subject word (NOUN or VERB or HASHTAG)
2. Fill in all NOUN, VERB, HASHTAG based on subject
3. Fill in all ADJ, ADV based on proximity with NOUN and VERB
4. Fill in all EMOJI based on proximity with NOUN, VERB, ADJ, ADV, HASHTAG
5. Fill in all other PoS using a uniform distribution of collected words in relational database
