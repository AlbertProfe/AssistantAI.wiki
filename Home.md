Welcome to the AssistantAI wiki!


# Project Overview

- Create a assistant AI to chat **about a user knowledge base** (.pdf, .md, data from a local database, etc ..)
- Use OpenAI / AWS Bedrock
- Spring Boot AI / LangChain4J
- MongoDB vector

# Tech stack

- Models: [AWS Bedrock](https://aws.amazon.com/bedrock/) / [Azure](https://azure.microsoft.com/en-us/products/machine-learning/generative-ai) / [OpenAi](https://platform.openai.com/docs/api-reference/audio/createSpeech)
- Visual Tool: [Flowise](https://flowiseai.com/)
- Run/Test Local Models: [ollama](https://ollama.com/) / [LM Studio](https://lmstudio.ai/)
- VectorDB: [MongoDB](https://www.mongodb.com/atlas) / [Astra](https://www.datastax.com/products/datastax-astra)
- Java 17

# Approaches

- **Class Configuration** (not auto-configuration): MongoDB & AWS Bedrock Titan embeddings configuration: `@Bean` and `@Configuration` 
- **LangChain4J**: [LangChain4J](https://docs.langchain4j.dev/),  [GitHub](https://github.com/jdubois/2024-LangChain4J-demo)
- **Spring Boot AI** Starters: [Spring Boot AI](https://spring.io/projects/spring-ai), [Spring AI Bedrock](https://docs.spring.io/spring-ai/reference/api/bedrock.html), [Titan embedings](https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-titan-embedding.html), MongoDB as vector DB
- **Spring Boot AI** Starters: [Spring Boot AI](https://spring.io/projects/spring-ai), [Spring AI Chat OpenAI](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html)  OpenAI embeddings, MongoDB as vector DB
- **ApplicationRuner**: 
        - Spring Boot AI OpenAI, postgress vector DB, pdf source [video](https://www.youtube.com/watch?v=aNKDoiOUo9M&ab_channel=SpringDeveloper) and [Spring AI Chat pdf: code](https://github.com/spring-tips/llm-rag-with-spring-ai).
        - Using `AplicationRunner` with `@Bean` and `@Component`   

| Approach  | Title                           | Description                                                                                                           | Link                                                                                                        |
|------------------------------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| #1 | **Class Configuration** (not auto-configuration) | MongoDB & AWS Bedrock Titan embeddings configuration using `@Bean` and `@Configuration`.                              |                                                                                                             |
| #2 | **LangChain4J**                           | A demo of LangChain4J for building applications using the LangChain framework.                                         | [LangChain4J](https://docs.langchain4j.dev/), [GitHub](https://github.com/jdubois/2024-LangChain4J-demo)     |
| #3 | **Spring Boot AI** Starters               | Using Spring Boot AI Starters for Bedrock, Titan embeddings, and MongoDB as a vector database.                         | [Spring Boot AI](https://spring.io/projects/spring-ai), [Spring AI Bedrock](https://docs.spring.io/spring-ai/reference/api/bedrock.html), [Titan embeddings](https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-titan-embedding.html) |
| #4 | **Spring Boot AI** Starters               | Using Spring Boot AI Starters for OpenAI embeddings and MongoDB as a vector database.                                  | [Spring Boot AI](https://spring.io/projects/spring-ai), [Spring AI Chat OpenAI](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html) |
| #5 | **ApplicationRunner**                     | Integrating Spring Boot AI with OpenAI, Postgres vector DB, and PDF source using `ApplicationRunner` with `@Bean` and `@Component`. | [video](https://www.youtube.com/watch?v=aNKDoiOUo9M&ab_channel=SpringDeveloper), [Spring AI Chat pdf: code](https://github.com/spring-tips/llm-rag-with-spring-ai)     |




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

# Bedrock AWS

## What is Amazon Bedrock?

> **Amazon Bedrock** is a fully managed service that offers a choice of high-performing foundation models (FMs) from leading AI companies like AI21 Labs, Anthropic, Cohere, Meta, Mistral AI, Stability AI, and Amazon through a single API, along with a broad set of capabilities you need to build generative AI applications with security, privacy, and responsible AI.

Using **Amazon Bedrock**, you can **customize the models with your data using techniques such as fine-tuning and Retrieval Augmented Generation (RAG)**, and build agents that execute tasks using your enterprise systems and data sources.

## Amazon Titan Text Embeddings models

![image](https://github.com/AlbertProfe/AssistantAI/assets/20115148/56644a29-c96c-4fa1-92c3-62c653b94cf4)
![image](https://github.com/AlbertProfe/AssistantAI/assets/20115148/981fed78-61ff-496e-ba9c-50db265d94be)
![image](https://github.com/AlbertProfe/AssistantAI/assets/20115148/dc51c35e-1dbb-4954-8bad-090d928612cd)


