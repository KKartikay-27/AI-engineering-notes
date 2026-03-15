## 26th February

## Pytorch Implementation

![](/images/Self_Atterntion_Formula.png)

- Q: (batch_size, sequence_length, dq)
- K: (batch_size, sequence_length, dk)
- V: (batch_size, sequence_length, dv)

where:
- dq is the number of dimensions in the query vector
- dk is the number of dimensions in the key vector
- dv is the number of dimensions in the value vector

The attention mechanism in transformers typically uses three matrices:

- Q: Learned during training, captures the context in which the tokens are being considered.
- K: Learned during training, captures the importance of different tokens in the sequence.
- V: Learned during training, captures the actual information that the tokens represent.

These matrices are multiplied element-wise to produce attention weights. The dimensions of these matrices are as follows:

- The dimensions of the attention matrix are (batch_size, sequence_length, sequence_length).
- This matrix is then used to compute the weighted sum of the value vector, resulting in the output of the attention mechanism.

Note that the QKV matrices are learned during training, and they are learned jointly. This means that the model learns to compute the attention weights in a way that is optimal for the task at hand.

Overall, the QKV matrices are a key component of the attention mechanism in transformers, and they allow the model to effectively capture the relationships between different tokens in the sequence.


-----
## SFT

- SFT stands for Self-Attention with Fourier Transform. It is a variation of the self-attention mechanism that uses Fourier transforms to compute the attention weights.
- The basic idea behind SFT is to represent the input sequence as a collection of sinusoidal functions, and then use these functions to compute the attention weights.
- By doing so, the model learns to capture the frequency components of the input sequence, which can be useful for tasks like language modeling or time series forecasting.
- The exact implementation of SFT involves:
  - Representing the input sequence as a set of sinusoidal functions.
  - Computing the dot product of these functions with the Q and K matrices.
  - Applying softmax to obtain the attention weights.
- SFT has been shown to be effective in certain tasks, and it can be used as an alternative to the traditional self-attention mechanism in transformers.
- Note that SFT is a relatively new technique, and it is not yet widely used in practice. However, it is an interesting approach that can be useful in certain scenarios.

-----

## Meta Learning
- Meta learning is a machine learning paradigm that involves learning to learn.
- The goal of meta learning is to train a model that can adapt quickly to new tasks or environments.
- In meta learning, the model is trained on a set of tasks, and then it is able to learn new tasks more quickly than if it had been trained on those tasks from scratch.
- The key idea behind meta learning is to reuse the knowledge learned from previous tasks to improve performance on new tasks.
- There are several approaches to meta learning, including:
  - Model-agnostic meta learning (MAML): This approach involves training a model to learn how to adapt to new tasks using a few examples per task.
  - Prototypical networks: This approach involves training a model to learn prototypes for each class, and then using these prototypes to classify new examples.
  - Reinforcement learning: This approach involves training an agent to learn a policy that can be used to adapt to new environments.
- Meta learning has been shown to be effective in certain tasks, such as few-shot image classification and few-shot natural language processing.
- Note that meta learning is still an active area of research, and there is much work being done to improve the performance and efficiency of meta learning models.

---

## RLHF (Reinforcement Learning for Handling Failures)

- RLHF is a machine learning paradigm that involves learning to handle failures in a system.
- The goal of RLHF is to train a model that can adapt to failures in a system and take appropriate actions to mitigate their impact.
- In RLHF, the model is trained to learn how to handle failures by interacting with a simulated environment that models the system.
- The key idea behind RLHF is to use reinforcement learning to learn a policy that can be used to handle failures in the system.
- The goals of RLHF can be defined as a set of rewards that are received based on the actions taken to handle a failure.
- RLHF has been shown to be effective in certain domains, such as aviation and power systems, where handling failures can have significant consequences.

---

## Vision Transformers

Step1 : Split the image into patches

Step2 : Pass the patches through a linear layer

Step3 : Add positional embeddings

Step4 : Pass the output through a transformer encoder

Step5 : Pass the output through a linear layer to get the final output

Step6 : Pass the output through a softmax layer to get the final output
