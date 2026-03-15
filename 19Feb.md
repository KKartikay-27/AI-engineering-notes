## 19th February

## Simulating ChatGPT in python

```python
# initialize the client (uses OPENAI_API_KEY env variable by default)
client = OpenAI ()
# simple chat completion
response = client. chat. completions.create(
    model="gpt-4o-mini", 
    messages=[
        {"role": "system",
        "content": "You are a helpful assistant"},
        {"role": "user",
        "content": "Explain machine learning in one sentence"}
    ],
    max_tokens=100,
    temperature=0.7 # creative / deterministic
)
# extract and print the response
print(response.choices[0].message.content)
```
----
### Temperature

**temperature = 0.7**

Temperature is a hyperparameter in language models that controls the randomness of the model's output. A higher temperature results in more random and diverse output, while a lower temperature results in more deterministic and focused output. The temperature is usually set between 0 and 1.


---
### Device Map

**The device map is a dictionary that specifies which part of the model should be placed on which device (e.g., GPU, TPU)**

It is useful when you want to distribute the computation across multiple devices or accelerators. 

For example, if you have a model that consists of a language model and a transformer, you can use the device map to specify that the language model should be placed on GPU 0 and the transformer should be placed on GPU 1. Here's an example of how to use the device map:

### Semantic Search

Semantic search is a technique that uses machine learning to understand the meaning of a query and find relevant results. It is different from traditional keyword-based search, which only looks for exact matches of the keywords in the query.

## Vector Databases 


| Feature                   | Chroma                                                                                                   | Pinecone                                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Focus                     | General-purpose vector database                                                                            | Chat-based applications                                                                                   |
| Use cases                 | Wide range of use cases, including recommendation engines, search engines, and content-based filtering     | Chat-based applications, such as chatbots and virtual assistants                                          |
| Performance               | Designed to be easy to use and integrates well with cloud infrastructure                                   | Optimized for low-latency search and is designed to be fast and efficient                                     |
| Query types               | Supports a variety of query types, including similarity search, nearest neighbor search, and range search | Supports a variety of query types, including similarity search and nearest neighbor search                      |
| Data structure            | Uses a general-purpose data structure                                                                      | Uses a proprietary data structure called a "Pinecone index" optimized for chat-based search                 |
| Continuous indexing      | Supports continuous indexing, which allows it to automatically update the index as new data is added   | Supports continuous indexing and automatic index pruning, which helps to keep the index size under control |
| Low-latency search       | No specific optimization for low-latency search                                                           | Optimized for low-latency search                                                                             |
| Cost                      | No specific cost information available                                                                     | Pricing is based on the number of vectors stored and the number of queries performed                        |

In summary, Chroma is a general-purpose vector database that supports a wide range of use cases, while Pinecone is specifically designed for chat-based applications and is optimized for low-latency search.

**TRL - Transformer Reinforcement Learning**

### Fine tuning

Fine-tuning is the process of adapting a pre-trained model to a new task. It involves retraining the model's weights to improve its performance on the new task. This is often done by adding a task-specific output layer and training the model on a new dataset.

The goal of fine-tuning is to obtain a model that can perform well on the new task with a minimal amount of training data.

### Quantisation 

Quantization is the process of reducing the precision of the weights and activations in a neural network. This can be done to reduce the size of the model and improve its inference speed.

## RAG - Retrieval Augmented Generation

RAG is a technique that combines retrieval and generation to improve the performance of language models. It involves retrieving relevant information from a knowledge base and using it to generate a response.

