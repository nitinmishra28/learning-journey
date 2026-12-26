# 02 - Introduction to LangChain

## 1. Introduction

Before understanding LangChain, we need to understand one important problem.

Suppose we want to build an AI application where users can upload PDF documents and ask questions about their content.

For example:

- Upload a company policy PDF.
- Ask: What is the company's leave policy?
- The AI should read the document and provide an accurate answer based on its content.

Can we simply send the entire PDF to an LLM and ask it to answer questions?

Technically, we can, but this approach creates several problems:

1. Large documents may exceed the model's context window.
2. Sending entire documents repeatedly increases API costs.
3. The model may not focus on the relevant information.
4. We need a mechanism to search and retrieve relevant information.
5. We need to manage multiple components such as databases, embedding models and LLMs.

To solve these problems, we need a proper architecture.

This is where **LangChain** comes into the picture.

---

## 2. Understanding the Architecture Without LangChain

Let's understand how we can build a document-based AI chatbot without using LangChain.

Suppose a company has thousands of PDF documents and wants to build an AI assistant that answers questions using those documents.

We need to build a pipeline consisting of multiple components.

### 2.1 High-Level Architecture

The architecture can be divided into two major workflows:

1. Document Ingestion Pipeline
2. User Query Pipeline

### A. Document Ingestion Pipeline

This pipeline prepares documents so that we can search them efficiently later.

**Step 1: Document Storage**

First, we need to store the documents somewhere.

Examples:

- AWS S3
- Azure Blob Storage
- Google Cloud Storage
- Local File System

**Step 2: Document Loader**

A document loader extracts information from different file formats.

Examples:

- PDF
- TXT
- CSV
- Word Documents
- Web Pages

For example, a PDF loader extracts the text from a PDF document.

**Step 3: Text Splitting**

A large document cannot always be processed efficiently as a single piece of text.

Therefore, we divide it into smaller pieces called chunks.

Example:

Original Document:

```text
A company has 100 employees.

Employees receive 20 paid leaves annually.

Employees can carry forward a maximum of 5 unused leaves.
```

After splitting:

```text
Chunk 1:
A company has 100 employees.

Chunk 2:
Employees receive 20 paid leaves annually.

Chunk 3:
Employees can carry forward a maximum of 5 unused leaves.
```

Why do we need chunking?

- Reduces the amount of information processed at once.
- Helps retrieve relevant information.
- Makes embedding generation manageable.
- Helps provide focused context to the LLM.

**Step 4: Embedding Generation**

After splitting the documents, we convert each chunk into a numerical representation called an embedding.

An embedding represents the semantic meaning of text in the form of a vector.

Example:

```text
Text:
Employees receive 20 paid leaves annually.

Embedding:
[0.21, 0.45, -0.12, 0.78, ...]
```

The actual vector contains many dimensions depending on the embedding model.

We will study embeddings in detail in upcoming lectures.

**Step 5: Vector Database**

Now we store these embeddings in a Vector Database.

A vector database is designed to store and search vector representations efficiently.

Examples:

- FAISS
- Pinecone
- Chroma
- Weaviate
- Qdrant

Why do we need a vector database?

Suppose a user asks:

"How many holidays can an employee take?"

The database should retrieve the relevant information about annual paid leaves, even if the exact words in the question are different from those in the document.

This is possible through semantic search.

### Document Ingestion Workflow

```text
Original Documents
        |
        v
   Document Loader
        |
        v
    Text Splitter
        |
        v
  Embedding Model
        |
        v
   Vector Database
        |
        v
   Stored Embeddings
```

At this point, our documents are ready for searching.

---

## 3. Understanding the User Query Pipeline

Now let's understand what happens when a user asks a question.

Suppose the user asks:

"What is the annual paid leave policy?"

The system needs to find the relevant information from the previously stored documents.

**Step 1: User Query**

The user enters a question into the application.

```text
What is the annual paid leave policy?
```

**Step 2: Query Embedding**

We convert the user's question into a vector using the same compatible embedding model used during document ingestion.

```text
Question:
What is the annual paid leave policy?

Query Embedding:
[0.19, 0.42, -0.15, 0.81, ...]
```

**Step 3: Semantic Search**

The query embedding is compared with the embeddings stored in the vector database.

The system retrieves the most relevant document chunks.

For example:

```text
Retrieved Chunk 1:
Employees receive 20 paid leaves annually.

Retrieved Chunk 2:
Employees can carry forward a maximum of 5 unused leaves.
```

**Step 4: Context Creation**

Now we combine the user's question with the retrieved information.

This creates the context that will be provided to the LLM.

```text
Context:
Employees receive 20 paid leaves annually.
Employees can carry forward a maximum of 5 unused leaves.

Question:
What is the annual paid leave policy?
```

**Step 5: LLM Processing**

We send this information to an LLM through an API.

Examples:

- OpenAI GPT
- Google Gemini
- Anthropic Claude
- Open-source models

The LLM understands the question and generates an answer using the provided context.

**Step 6: Final Response**

```text
Employees receive 20 paid leaves annually.
They can also carry forward a maximum of 5 unused leaves.
```

### Complete User Query Workflow

```text
       User Question
             |
             v
      Query Embedding
             |
             v
       Vector Search
             |
             v
   Retrieve Relevant Chunks
             |
             v
    Combine Context + Query
             |
             v
          LLM API
             |
             v
      Generated Answer
             |
             v
        Final Response
```

---

## 4. Understanding Semantic Search

Semantic Search is a search technique that focuses on understanding the meaning and context of a query instead of relying only on exact keyword matches.

Let's understand this with an example.

Suppose our document contains:

```text
Employees receive 20 paid leaves annually.
```

The user asks:

```text
How many holidays can an employee take?
```

### 4.1 Keyword Search

Keyword search looks for matching words.

For example:

- Search: Employee paid leaves
- Document: Employees receive 20 paid leaves annually.

Keyword search works well when the query and document contain matching terms.

However, it may struggle when the user uses different words to express the same meaning.

### 4.2 Semantic Search

Semantic search tries to understand the meaning of the query.

For example:

| Document | User Query |
|---|---|
| Paid leaves | Holidays |
| Employee compensation | Salary |
| Annual revenue | Yearly income |
| Vehicle purchase | Buying a car |

Even when the exact words are different, the system can identify that the text may have similar meanings.

This is possible using embeddings and vector similarity.

### 4.3 Keyword Search vs Semantic Search

| Keyword Search | Semantic Search |
|---|---|
| Matches words | Matches meaning |
| Depends heavily on exact terms | Handles related words and phrases |
| Usually based on lexical matching | Uses vector representations |
| May miss relevant synonyms | Can retrieve semantically related content |

**Important:** Semantic search does not always replace keyword search. Production systems often combine both approaches using Hybrid Search.

---

## 5. Understanding Embeddings

Embeddings are numerical representations of data that capture semantic information.

They convert text, images or other data into vectors that machine learning systems can process.

Example:

```text
Text:
I love programming.

Embedding:
[0.23, 0.56, -0.12, 0.89, ...]
```

Another example:

```text
Text:
I enjoy coding.

Embedding:
[0.25, 0.53, -0.10, 0.85, ...]
```

Because these sentences have similar meanings, their embeddings may also be close in vector space.

### Why Do We Need Embeddings?

1. To convert text into numerical representations.
2. To perform semantic search.
3. To find similar documents.
4. To retrieve relevant information.
5. To build RAG applications.

### Similarity Search

Vector databases use similarity measures to find relevant vectors.

Common similarity measures include:

- Cosine Similarity
- Euclidean Distance
- Dot Product

We will understand these concepts in detail when studying embeddings and vector databases.

---

## 6. Understanding the Role of LLMs

Now we have documents, embeddings and a vector database.

But one important component is still missing.

We need something that can:

1. Understand natural language questions.
2. Understand the retrieved context.
3. Generate meaningful responses.
4. Follow instructions.

This is where Large Language Models (LLMs) come into the picture.

An LLM is a machine learning model trained on large amounts of text data to understand and generate human-like language.

Examples:

- GPT
- Gemini
- Claude
- Llama
- Qwen

### Why Use an LLM API?

Training and hosting large language models can require significant computational resources.

Instead of downloading and running a large model ourselves, we can use an API provided by companies that host these models.

For example:

```text
Our Application
      |
      v
   LLM API
      |
      v
Hosted Language Model
      |
      v
 Generated Response
```

Benefits:

- No need to train a model from scratch.
- No need to manage large model infrastructure.
- Easier integration into applications.
- Pay according to the provider's pricing model and usage.

We can also use locally hosted models when the infrastructure and model requirements allow it.

---

## 7. Challenges of Building Everything Without LangChain

Now let's understand the main problems developers face when building an LLM application from scratch.

### Challenge 1: Managing Multiple Components

Our application requires several components:

- Document Storage
- Document Loaders
- Text Splitters
- Embedding Models
- Vector Databases
- LLM APIs

Each component has its own configuration, dependencies and implementation.

Managing all these integrations manually can make the application complicated.

### Challenge 2: Switching Providers

Suppose we initially use OpenAI for generating embeddings.

Later, we decide to use a Hugging Face embedding model.

Similarly, we might want to switch:

- OpenAI to Google Gemini.
- Pinecone to FAISS.
- One document loader to another.
- One embedding model to another.

Without proper abstraction, changing providers can require modifications across multiple parts of the application.

This increases development and maintenance effort.

### Challenge 3: Orchestration

Orchestration means coordinating multiple components and managing how data flows between them.

Consider our RAG application:

1. Load documents.
2. Split documents into chunks.
3. Generate embeddings.
4. Store embeddings.
5. Accept a user query.
6. Retrieve relevant chunks.
7. Send context to the LLM.
8. Generate the final response.

Every step depends on the output of the previous step.

Managing this entire workflow manually requires additional code.

### Challenge 4: Code Maintainability

As our application grows, managing integrations, configurations and workflows becomes increasingly difficult.

We need a reusable and modular architecture.

This is the problem LangChain helps address.

---

## 8. What is LangChain?

LangChain is an open-source framework for developing applications powered by Large Language Models.

It provides reusable abstractions and integrations that help developers connect different components of an LLM application.

Instead of implementing every integration independently, we can use LangChain components to organize and manage our workflows.

### What Does LangChain Provide?

- Model integrations
- Embedding integrations
- Document Loaders
- Text Splitters
- Vector Store integrations
- Retrievers
- Prompt Templates
- Output Parsers
- Chains and Runnables
- Tool integrations

### Simple Example

Without LangChain:

```text
Application
    |
    |---- Document Loader
    |
    |---- Text Splitter
    |
    |---- Embedding Model
    |
    |---- Vector Database
    |
    |---- LLM API
    |
    |---- Custom Integration Code
```

With LangChain:

```text
Application
    |
    v
 LangChain Components
    |
    |---- Document Loaders
    |
    |---- Text Splitters
    |
    |---- Embeddings
    |
    |---- Vector Stores
    |
    |---- Models
    |
    |---- Retrievers
    |
    v
   Final Output
```

LangChain helps us connect these components through consistent interfaces and reusable abstractions.

**Important:** LangChain does not replace the LLM, embedding model or vector database. It helps us integrate and orchestrate them.

---

## 9. Benefits of LangChain

### 9.1 Multiple Model Integrations

LangChain supports integrations with multiple model providers.

Examples:

- OpenAI
- Google Gemini
- Anthropic
- Hugging Face
- Ollama

This gives developers flexibility when choosing an LLM provider.

### 9.2 Easy Integration

LangChain provides integrations for different services.

We can connect:

- LLMs
- Embedding Models
- Vector Databases
- Document Loaders
- External APIs

### 9.3 Reusable Components

Instead of writing the same integration logic repeatedly, we can reuse existing components.

### 9.4 Workflow Orchestration

LangChain helps connect multiple operations into a single workflow.

For example:

```text
User Input
    |
    v
Prompt Template
    |
    v
LLM
    |
    v
Output Parser
    |
    v
Final Response
```

### 9.5 Flexibility

We can replace individual components when requirements change, provided their interfaces and capabilities are compatible.

For example, we can change an embedding provider without redesigning the entire RAG architecture.

However, changing providers may still require configuration changes, model-specific adjustments and testing.

---

## 10. Switching Between Different Providers

One important advantage of LangChain is its integration architecture.

Suppose we initially use OpenAI for our application.

Later, we want to use Google Gemini.

LangChain provides separate integrations for different providers while maintaining common model interfaces where applicable.

Conceptually:

```text
             Application
                  |
                  v
           Model Interface
                  |
          -----------------
          |               |
          v               v
       OpenAI           Gemini
          |               |
          v               v
       GPT Model      Gemini Model
```

Similarly, we can use different embedding models and vector stores.

**Important:** LangChain reduces integration effort, but switching providers is not necessarily a one-line change in every application. Model capabilities, API behavior, token limits and structured output support may differ.

---

## 11. LangChain Alternatives

LangChain is not the only framework available for developing LLM-powered applications.

Some alternatives include:

### 11.1 LlamaIndex

LlamaIndex focuses on connecting LLMs with external data.

It provides tools for:

- Data ingestion
- Indexing
- Retrieval
- RAG applications
- Querying external data sources

It is particularly useful for building knowledge-intensive applications.

### 11.2 Haystack

Haystack is an open-source framework for building applications involving:

- Search
- Question Answering
- RAG
- Document Retrieval
- AI Pipelines

### 11.3 Semantic Kernel

Semantic Kernel is an SDK from Microsoft for integrating AI models with applications.

It supports:

- AI orchestration
- Plugins
- Function calling
- AI workflows

### Comparison

| Framework | Main Focus |
|---|---|
| LangChain | LLM application development and orchestration |
| LlamaIndex | Data integration and retrieval |
| Haystack | Search, RAG and AI pipelines |
| Semantic Kernel | AI integration and orchestration |

The best choice depends on the application's requirements.

---

## 12. Real-World Use Case: Company Knowledge Assistant

Let's understand how all these concepts work together in a real-world application.

Suppose we are building an AI assistant for a company.

The company has thousands of documents containing:

- HR Policies
- Employee Information
- Project Documentation
- Technical Documentation
- Internal Guidelines

Employees should be able to ask questions about these documents.

### Architecture

```text
             Company Documents
                     |
                     v
               Document Loader
                     |
                     v
                Text Splitter
                     |
                     v
               Embedding Model
                     |
                     v
               Vector Database
                     |
                     |
              User Asks Question
                     |
                     v
               Query Embedding
                     |
                     v
                Vector Search
                     |
                     v
           Relevant Document Chunks
                     |
                     v
              Context + Question
                     |
                     v
                  LLM API
                     |
                     v
               Generated Answer
                     |
                     v
                User Response
```

### Example

User Question:

```text
How many paid leaves do employees receive?
```

Retrieved Context:

```text
Employees receive 20 paid leaves annually.
```

LLM Response:

```text
Employees receive 20 paid leaves annually,
according to the company policy.
```

This is an example of a Retrieval-Augmented Generation (RAG) application.

We will study RAG in detail in upcoming lectures.

---

## 13. Important Concepts to Remember

| Concept | Meaning |
|---|---|
| Document Loader | Extracts content from different data sources |
| Text Splitter | Divides large documents into smaller chunks |
| Embeddings | Numerical representations of data |
| Vector Database | Stores and searches vector representations |
| Semantic Search | Searches based on meaning and context |
| LLM | Generates human-like text |
| LLM API | Provides access to hosted language models |
| Orchestration | Coordinates multiple components and workflows |
| LangChain | Framework for building LLM-powered applications |
| RAG | Retrieves external information and provides it to an LLM |

---

## 14. Interview Questions

**Q1. What is LangChain?**

LangChain is an open-source framework that helps developers build LLM-powered applications by providing reusable components and integrations.

**Q2. Why do we need LangChain?**

Building LLM applications requires integrating several components, such as document loaders, embedding models, vector databases and LLM APIs. LangChain simplifies their integration and orchestration.

**Q3. Can we build an LLM application without LangChain?**

Yes. LangChain is not mandatory. We can integrate different services using their native SDKs and APIs. However, LangChain provides reusable abstractions that can reduce development effort.

**Q4. What is semantic search?**

Semantic search retrieves information based on the meaning and context of a query rather than depending only on exact keyword matches.

**Q5. What are embeddings?**

Embeddings are numerical vector representations of data that capture semantic information and allow systems to perform similarity searches.

**Q6. Why do we need a vector database?**

A vector database stores vector embeddings and allows us to efficiently retrieve similar vectors based on a query.

**Q7. What is orchestration in GenAI?**

Orchestration is the process of coordinating different components and managing the flow of data between them to complete an LLM workflow.

**Q8. What is the difference between an LLM and LangChain?**

An LLM is a language model that understands and generates text. LangChain is a framework that helps developers integrate LLMs with other components to build applications.

**Q9. What is the difference between keyword search and semantic search?**

Keyword search focuses on matching words, whereas semantic search focuses on understanding the meaning and context of the query.

**Q10. What are the alternatives to LangChain?**

Some alternatives include LlamaIndex, Haystack and Semantic Kernel.

**Q11. Can LangChain work with locally hosted models?**

Yes. LangChain provides integrations with locally hosted models through tools such as Ollama and other supported model interfaces.

**Q12. Does LangChain eliminate the need for vector databases?**

No. LangChain provides integrations with vector databases, but it does not replace their storage and search capabilities.

---

## 15. Key Takeaways

1. Building an LLM application involves multiple components.
2. Documents need to be loaded and split into smaller chunks.
3. Embedding models convert text into numerical vectors.
4. Vector databases store embeddings and support similarity search.
5. Semantic search helps retrieve relevant information based on meaning.
6. LLMs generate answers using the provided context.
7. Managing all these components manually creates orchestration and maintenance challenges.
8. LangChain simplifies integration and orchestration through reusable components.
9. LangChain supports multiple LLM providers, embedding models and vector databases.
10. LlamaIndex, Haystack and Semantic Kernel are alternative frameworks.

---

## 16. References

- [CampusX - Generative AI using LangChain](https://www.youtube.com/watch?v=nlz9j-r0U9U&list=PLKnIA16_RmvaTbihpo4MtzVm4XOQa0ER0)
- [LangChain Official Documentation](https://docs.langchain.com/)
- [LlamaIndex Documentation](https://docs.llamaindex.ai/)
- [Haystack Documentation](https://docs.haystack.deepset.ai/)

---

## Final Understanding

The main problem LangChain solves is the complexity of connecting and managing multiple components required to build LLM-powered applications.

Consider LangChain as an orchestration and integration layer between different services.

It does not generate intelligence on its own. The LLM generates responses, embedding models generate vectors, and vector databases store and retrieve those vectors.

LangChain helps connect these components and build complete applications.

**Remember:** Understand the architecture first. Learning LangChain functions without understanding what happens internally will not help you build production-ready GenAI applications.