## 20th February

## Transformer Model

### Encoder-Decoder Architecture

Encoder -> Reader --------------Understands

Decoder -> Writer/Generator ----Generates

## Attention

- is the mechanism that allows the model to focus on the most relevant parts of the input sequence when generating the output sequence.

- lets each token decide how much importance/weight to give to each token in the input sequence.

---

- Causal Attention:
  - Only attends to the tokens that come before the current token in the input sequence.
  - This is useful when the output sequence is generated from left-to-right.
  - Contrast to non-causal attention which attends to all tokens in the input sequence.


## Transformer Model

- Encoder-Decoder Architecture:
  - Encoder processes the entire input sequence at once to create a contextual representation.
  - Decoder generates the output token by token, attending to the contextual representation created by the encoder.

- Attention:
  - Allows the model to focus on the most relevant parts of the input sequence when generating the output sequence.
  - Each token in the input sequence can decide how much importance/weight to give to each token in the input sequence.

- Encoder:
  - Uses bi-directional attention.
  - Processes the entire sequence at once to create a contextual representation.

- Decoder:
  - Uses causal attention to attend to the tokens generated so far in the output sequence.
  - Generates the output token by token.
  - Uses cross-attention to attend to the contextual representation created by the encoder.


## Decoder-only revolution:
- GPT models
- Autoregressive generation
- No encoder
- Self-attention only
- - 
- Multiple tasks without fine-tuning

### Decoder only Foundation
- Decoder only arch. fundamentals:
    - Stack transformer decode blocks that process seq. left-to-right with **causal** attention

- Data-flow through the model
    - Step 1 Tokenization
        - text -> integers
        - GPT 2 : Byte-pair encoding
        - Longer vocabulary -> Larger token IDs
    - Step 2 Embedding Lookup
        - Token -> Token ID -> Embedding Vector
    - Step 3 Positional Encoding
        - Adds information about the position of each token in the sequence
        - Sinusoidal functions encode absolute and relative positions
        - Helps the model understand the order of tokens

    - Step 4 Transformer block processing
        - Layer Normalization ------- Normalize the input
        - Masked Self-Attention ----- Attend to previous tokens only
        - Residual Layer ------------- Preserve original meaning
        - Layer Normalization -------- Normalize the output
        - Feed-Forward Network ----- Understand individual token better
        - Residual Layer -------------- Preserve original meaning
        - Layer Normalization --------- Normalize the output

## Self Attention 

Each token asks which other tokens are important , so as to realise what value to assign to the current token.

Assigns importance and builds context for each token.

![Self Attention](/images/Self_Attention.png)

