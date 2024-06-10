Welcome to the AssistantAI wiki!


# Project Overview

- Create a assistant AI to chat **about a user knowledge base** (.pdf, .md, data from a local database, etc ..)
- Use OpenAI / AWS Bedrock
- Spring Boot AI / LangChain4J
- MongoDB vecor

# Tech stack

to-do

# Project Structure

![image](https://github.com/AlbertProfe/AssistantAI/assets/20115148/cbe7787d-64ac-4bbe-b439-fea274684ef1)


# Embedings & MongoDB data vector

## Embedings

> [!NOTE]
> Embeddings are a fundamental concept in natural language processing and machine learning. They are a way to represent words, phrases, or documents as vectors in a high-dimensional space, where the distance and direction between vectors capture semantic relationships. Amazon Titan supports the generation of text and multimodal embeddings, offering a powerful tool for various use cases, from information retrieval to content recommendation.


- **Semantic Relationships**: Embeddings enable models to understand the semantic relationships between entities. Words with similar meanings are represented by vectors that are close in the embedding space.
- **Contextual Understanding**: Embeddings capture contextual information, allowing algorithms to discern nuances and subtle differences in meaning, enhancing the accuracy of various NLP tasks.
- **Dimensionality Reduction**: Embeddings effectively reduce the dimensionality of the data, retaining essential information while minimizing computational complexity.
- **Transfer Learning**: Pre-trained embeddings, such as those learned from large language models, can be transferred and fine-tuned for specific tasks, saving training time and resources.

## MongoDB as vector DB

We should define this fields at engine search, index definition:

> [!NOTE]
> - `path`: The field name in the collection on which index will be created
> - `numDimensions`: The Amazon Titan Embeddings G1 – Text v1.2 can intake up to 8k tokens and outputs a vector of 1,536 dimensions.
> - `similarity`: /Vector similarity function to use to search for top K-nearest neighbors.

```js
path: 'vector_data'
numDimensions: 1536
similarity: 'dotProduct'
```

# Code


# Output

