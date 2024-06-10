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


## MongoDB as vector DB

We should define this fields at engine search, index definition:


    - `path`: “vector_data” // The field name in the collection on which index will be created
    - `numDimensions`: 1536 //The Amazon Titan Embeddings G1 – Text v1.2 can intake up to 8k tokens and outputs a vector of 1,536 dimensions.
    - `similarity`: “dotProduct” //Vector similarity function to use to search for top K-nearest neighbors.



# Code


# Output

