## 24th February

![Transformers](/images/Transformers.png)

### Zero-shot task transfer
- Zero-shot task transfer means that the model can be fine-tuned on a new task without requiring task-specific parameters.
- It is achieved by using the contextualised representation of the input sequence (i.e., the output of the encoder) to capture the underlying knowledge of the task.
- This allows the model to perform well on the new task without requiring task-specific training.

### Causal masking
- Causal masking is a technique used in transformers to ensure that the model only attends to previous tokens in the sequence.
- This is achieved by using a mask in the self-attention mechanism to prevent the model from attending to future tokens.

## Data flow inside model

Words -> Tokens -> TokenID -> Embeddings -> Positional Encoding -> Decoding -> Logits -> Softmax -> Predicted Tokens

### Logits
- Logits are the raw, unnormalised scores assigned to each token in the vocabulary by the model.
- They are the output of the final linear layer in the decoder.
- Softmax is applied to the logits to obtain the final output of the model.

---

## Rotary Positional Embeddings

- Rotary positional embeddings are a technique used in transformers to encode the relative positions of tokens in the sequence.
- They are used to capture the relative positions of tokens in the sequence.    
- They are computed using a rotation matrix, which is applied to the input embeddings to obtain the positional embeddings.

---

![Self Attention Formula](/images/Self_Atterntion_Formula.png)

Q = Query

K = Key

V = Value

## Multi - head Attention
 
- Split hidden state into multiple heads
- Each head attends to different parts of the input sequence
- Each head has its own query, key, and value
- Each head is processed independently
- Final output is a weighted sum of the outputs of all heads

## Grouped Query Attention (GQA)

- GQA is a technique used in transformers to reduce the number of parameters in the model.
- Reduce KV cache size during inference


---


![Feed Forward Network](/images/Fast_Forward_Network.png)

---

## Greedy First Search (GFS)

- GFS is a technique used in transformers to generate the output sequence.
- The model selects the token with the highest probability at each step.
- This is done greedily, choosing the highest probability at each step without considering the long-term consequences of the choice.
- The model does not consider the overall sequence structure and how each choice affects it.
- The model only optimizes for the absolute immediate next step.

### Limitations of Greedy First Search

- Local Best Choice
    - The model only optimizes for the absolute immediate next step. It acts completely blind to how that choice affects the overall sentence structure long-term.
- Not Global Best
    - Choosing the highest probability word right now might block access to a sequence of words that, overall, had a much higher cumulative probability.

---

