## 3rd March

## Decoding Strategies

- Greedy Search
- Beam Search
- Top-k Sampling
- Top-p Sampling/ Nucleus Sampling

### Greedy Search

- Always picks the token with the highest probability.
- It picks at each step the most likely next token, based on the current context.

### Beam Search

- Maintains a fixed number of candidate sequences (called the beam width) at each step.
- At each step, it generates multiple candidates and keeps the top-k sequences based on their likelihood.
- It is more **computationally expensive than greedy search**, but it can produce better results.

### Top-k Sampling

- At each step, it only considers the top-k most likely tokens.
- It then samples from these k tokens according to their probability distribution.

### Top-p Sampling (Nucleus Sampling)

- At each step, it only considers the tokens whose cumulative probability mass exceeds a threshold p.
- It then samples from these tokens according to their probability distribution.


### The effect of Temperature in Sampling techniques

- Temperature controls the randomness of the sampling process.
- A higher temperature makes the model more random, while a lower temperature makes it more deterministic.
- A temperature of 0 is equivalent to greedy search.
- A temperature of 1 is equivalent to random sampling.
- A temperature of 0.5 is equivalent to sampling with a lower temperature.
- A temperature of 2 is equivalent to sampling with a higher temperature.
