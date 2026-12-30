# 04 - LangChain Models | In-depth Tutorial with Code Demo

## 🎯 Goal

Understand how LangChain connects with different AI models and how to use them in real-world Generative AI applications.

By the end of this lecture, you should understand:

- What models are in LangChain.
- Difference between Language Models and Embedding Models.
- Difference between traditional LLMs and Chat Models.
- How to connect OpenAI and Anthropic models.
- How to use model parameters such as temperature and maximum output tokens.
- Difference between closed-source and open-source models.
- How to use Hugging Face models.
- How embedding models convert text into vectors.
- How to calculate similarity between documents using embeddings.

---

# 1. What Are Models in LangChain?

In LangChain, models are components that allow our application to interact with AI models.

Different companies provide different AI models:

- OpenAI → GPT models
- Anthropic → Claude models
- Google → Gemini models
- Meta → Llama models
- Hugging Face → Repository of open-source models

The problem is that every provider can have a different API, input format, output format, and integration method.

For example:

```python
# Conceptual example

# OpenAI
openai_response = openai_client.responses.create(...)

# Anthropic
claude_response = anthropic_client.messages.create(...)

# Google
gemini_response = gemini_client.generate_content(...)
```

If we directly integrate every provider into our application, switching between providers can require significant code changes.

### How LangChain helps

LangChain provides standardized interfaces for interacting with different model providers.

Instead of writing completely different application logic for every provider, we can use similar methods.

For example:

```python
response = model.invoke("What is Generative AI?")
```

The underlying model can be OpenAI, Anthropic, or another supported provider.

**Important:** LangChain standardizes the integration interface. It does not make every model behave identically or guarantee identical capabilities.

---

# 2. Types of Models in LangChain

There are two major model categories covered in this lecture:

1. Language Models
2. Embedding Models

<details>
</details>

## 2.1 Language Models

A Language Model takes text as input and generates text as output.

**Input:** Text

**Output:** Text

Example:

```text
Input:
What is the capital of India?

Language Model:
New Delhi is the capital of India.
```

Language Models are useful for:

- Chatbots
- Text generation
- Summarization
- Translation
- Question answering
- Content generation
- Code generation

### Basic architecture

```text
User Input
    |
    v
Language Model
    |
    v
Generated Text
```

## 2.2 Embedding Models

An Embedding Model converts text into a numerical representation called an **embedding**.

An embedding is generally represented as a vector containing multiple numerical values.

Example:

```text
Input:
"I love machine learning"

Embedding Model:

[0.21, 0.54, -0.12, 0.87, ...]
```

These vectors represent semantic information about the input text.

Embedding Models are useful for:

- Semantic Search
- Document Similarity
- RAG Applications
- Recommendation Systems
- Clustering
- Information Retrieval

### Basic architecture

```text
Text Input
    |
    v
Embedding Model
    |
    v
Numerical Vector
```

## 2.3 Language Models vs Embedding Models

| Feature | Language Model | Embedding Model |
|---|---|---|
| Input | Text or messages | Text |
| Output | Generated text or messages | Numerical vector |
| Main purpose | Generate responses | Represent meaning numerically |
| Used in | Chatbots, summarization | Semantic search, RAG |
| Example | GPT, Claude | OpenAI Embeddings, MiniLM |

### Simple real-world example

Suppose we are building a company documentation chatbot.

**Language Model:**

User asks:

"What is the company's leave policy?"

The Language Model generates a human-readable answer.

**Embedding Model:**

The application converts company documents and the user's query into vectors to find relevant documents.

Both models can work together in a RAG application.

```text
Company Documents
       |
       v
Embedding Model
       |
       v
Vector Database
       |
       v
User Query
       |
       v
Query Embedding
       |
       v
Retrieve Relevant Documents
       |
       v
Language Model
       |
       v
Final Answer
```

**Remember:**

- Embedding Model → Finds relevant information.
- Language Model → Generates the answer.

---

# 3. Language Models vs Chat Models

LangChain distinguishes between traditional text-completion language models and chat models.

Understanding this distinction is important when working with LLM APIs.

## 3.1 Traditional Language Models (Text Completion Models)

A traditional text-completion model accepts a text prompt and generates a text continuation.

Example:

```text
Input:
The capital of India is

Output:
New Delhi.
```

The model continues the supplied text.

This approach is commonly associated with older completion-style APIs.

## 3.2 Chat Models

Chat Models are designed to work with conversational messages.

Instead of treating the entire input as one plain text prompt, they accept structured messages with roles.

Common message roles include:

- System: Defines the assistant's behavior.
- Human: Contains the user's message.
- AI: Contains the assistant's response.

Example:

```python
from langchain_core.messages import SystemMessage, HumanMessage

messages = [
    SystemMessage(content="You are a helpful Python tutor."),
    HumanMessage(content="Explain Python decorators.")
]

response = model.invoke(messages)

print(response.content)
```

The chat model processes these messages and returns an AI message.

### Difference

| Feature | Traditional LLM | Chat Model |
|---|---|---|
| Input | Text prompt | Structured messages |
| Output | Text completion | AI message |
| Interaction style | Text continuation | Conversational |
| Typical use | Text generation | Chatbots and assistants |

### Important clarification about memory

A Chat Model does not automatically remember every previous conversation.

For multi-turn conversations, the application generally needs to send the relevant conversation history again or use a memory/persistence mechanism.

For example:

```text
First Request:
My name is Rahul.

Second Request:
What is my name?
```

If the second request is sent without the previous conversation history, the model may not know the name.

The application must maintain and provide the required context.

**Interview Point:** Chat Models understand structured conversational messages, but conversation persistence is generally managed by the application.

---

# 4. Understanding the Model Component in LangChain

LangChain provides different model integrations through provider-specific packages.

For example:

| Provider | LangChain Integration |
|---|---|
| OpenAI | langchain-openai |
| Anthropic | langchain-anthropic |
| Hugging Face | langchain-huggingface |
| Google | langchain-google-genai |
| Ollama | langchain-ollama |

The model integration allows us to use a common interface such as:

```python
response = model.invoke("Hello")
```

The actual model and provider determine the response quality, capabilities, latency, and cost.

---

# 5. Setting Up the Environment

For the practical examples, we need Python and the relevant LangChain packages.

## 5.1 Create a Project

```bash
mkdir langchain-models
cd langchain-models

uv init
uv venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\activate
```

## 5.2 Install Dependencies

For OpenAI:

```bash
uv add langchain langchain-openai python-dotenv
```

For Anthropic:

```bash
uv add langchain-anthropic
```

For Hugging Face embeddings:

```bash
uv add langchain-huggingface sentence-transformers
```

For Ollama:

```bash
uv add langchain-ollama
```

Install only the packages required for the particular example.

## 5.3 Configure API Keys

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Never hard-code API keys inside Python files or commit `.env` files to GitHub.

Add this to `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
```

Load environment variables using:

```python
from dotenv import load_dotenv

load_dotenv()
```

The provider SDKs and LangChain integrations can read their respective API keys from environment variables.

---

# 6. Working with OpenAI Models

OpenAI provides models that can be accessed through its API.

LangChain offers the `ChatOpenAI` integration.

## 6.1 Basic Implementation

```python
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

model = ChatOpenAI(
    model="gpt-4o-mini"
)

response = model.invoke("What is the capital of India?")

print(response.content)
```

### Explanation

**1. Import ChatOpenAI**

```python
from langchain_openai import ChatOpenAI
```

This imports the LangChain integration for OpenAI chat models.

**2. Create the model**

```python
model = ChatOpenAI(
    model="gpt-4o-mini"
)
```

We specify which model we want to use.

**3. Invoke the model**

```python
response = model.invoke("What is the capital of India?")
```

The `invoke()` method sends the request to the model and returns its response.

**4. Extract the response**

```python
print(response.content)
```

A Chat Model generally returns an `AIMessage` object rather than a plain string.

The `.content` property contains the generated content.

## 6.2 Understanding the Output

When we print the complete response:

```python
print(response)
```

We may receive something similar to:

```text
content='New Delhi is the capital of India.'
additional_kwargs={}
response_metadata={...}
usage_metadata={
    'input_tokens': 15,
    'output_tokens': 8,
    'total_tokens': 23
}
```

The exact structure depends on the provider and integration.

The response can contain:

- Generated content
- Response metadata
- Token usage
- Model information
- Provider-specific information

To extract only the answer:

```python
print(response.content)
```

### Why is metadata useful?

In production applications, metadata helps us monitor:

- Token consumption
- API usage
- Cost
- Latency
- Model performance

---

# 7. Important Model Parameters

When calling an LLM, we can configure different parameters to control its behavior.

Two important parameters covered in the lecture are:

1. Temperature
2. Maximum Completion Tokens

## 7.1 Temperature

Temperature controls the randomness of the model's output.

In simple language:

- Lower temperature → More predictable responses.
- Higher temperature → More varied and potentially creative responses.

Example:

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-4o-mini",
    temperature=0
)
```

Now compare it with:

```python
model = ChatOpenAI(
    model="gpt-4o-mini",
    temperature=1.5
)
```

### Understanding Temperature Values

| Temperature | Behavior |
|---|---|
| 0 | More deterministic and predictable |
| 0.2 | Mostly focused and consistent |
| 0.7 | More variation |
| 1.0 | More randomness |
| 1.5 | Highly varied output, if supported |

The exact effect depends on the model.

**Important:** Temperature 0 does not guarantee identical results in every situation. Model versions, infrastructure, and other generation settings can also affect outputs.

### Practical Example

Suppose we ask:

```text
Suggest five names for an AI startup.
```

With low temperature:

```text
1. NeuralTech
2. AI Solutions
3. SmartMind
4. FutureAI
5. IntelliTech
```

With higher temperature, the model may produce more unusual names.

### When should we use temperature?

| Use Case | Suggested Approach |
|---|---|
| Mathematical answers | Low |
| Database-related responses | Low |
| Information extraction | Low |
| Code generation | Usually low to moderate |
| Creative writing | Moderate to high |
| Brainstorming | Moderate to high |

Temperature should be selected according to the task, not simply because a higher value sounds more creative.

## 7.2 Maximum Completion Tokens

A token is a unit of text processed by an LLM.

A token can represent:

- A complete word
- Part of a word
- A punctuation mark
- Other text units

Maximum completion tokens control the maximum number of tokens the model can generate in its response.

Example:

```python
model = ChatOpenAI(
    model="gpt-4o-mini",
    max_tokens=100
)
```

This limits the generated output to approximately 100 tokens at most, subject to the model and API's parameter conventions.

### Why is it important?

Suppose we are building a customer support chatbot.

We don't want every answer to become unnecessarily long.

We can control the output limit to:

- Reduce unnecessary long responses.
- Control generation cost.
- Improve response consistency.
- Limit the amount of generated content.

### Important distinction

| Parameter | Meaning |
|---|---|
| Context Window | Maximum input and output context the model can handle |
| Maximum Output Tokens | Maximum tokens generated in a response |
| Temperature | Controls randomness of generation |

A maximum output token limit is not the same as the model's total context window.

---

# 8. Working with Anthropic Claude Models

Anthropic is another AI company that provides Large Language Models through its Claude family.

Just like OpenAI, we can connect Claude with LangChain.

## 8.1 Install the Package

```bash
uv add langchain-anthropic
```

## 8.2 Configure the API Key

Add this to `.env`:

```env
ANTHROPIC_API_KEY=your_anthropic_api_key
```

## 8.3 Basic Implementation

```python
from dotenv import load_dotenv
from langchain_anthropic import ChatAnthropic

load_dotenv()

model = ChatAnthropic(
    model="claude-3-5-sonnet-latest",
    temperature=0
)

response = model.invoke(
    "Explain Generative AI in simple language."
)

print(response.content)
```

Use a currently available Claude model identifier supported by your Anthropic account.

### What is happening here?

The process is similar to OpenAI:

```text
Python Application
       |
       v
LangChain Integration
       |
       v
Anthropic API
       |
       v
Claude Model
       |
       v
Generated Response
```

### Why use LangChain?

Without LangChain, we would write provider-specific integration code.

With LangChain, we can often switch between model providers while keeping much of our application logic unchanged.

For example:

```python
# OpenAI
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-4o-mini"
)
```

```python
# Anthropic
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(
    model="claude-3-5-sonnet-latest"
)
```

Both support a similar invocation pattern:

```python
response = model.invoke("Explain RAG.")
```

However, provider-specific parameters, features, structured output support, and response metadata can differ.

---

# 9. Closed-Source vs Open-Source Models

So far, we have discussed models accessed through provider APIs.

Examples include:

- OpenAI GPT
- Anthropic Claude

These are commonly accessed as hosted services.

Now let's understand open-source and open-weight models.

## 9.1 Closed-Source Models

Closed-source models are generally accessed through APIs provided by their respective companies.

Examples:

- OpenAI GPT
- Anthropic Claude

### Advantages

- Easy API integration.
- No need to manage model infrastructure.
- Provider handles model hosting.
- Convenient for getting started.

### Disadvantages

- API usage can cost money.
- Dependence on external providers.
- Less control over model infrastructure.
- Data handling depends on the provider's policies and configuration.

## 9.2 Open-Source and Open-Weight Models

Open models can be downloaded and run on our own infrastructure, depending on their license and technical requirements.

Examples include:

- Llama
- Mistral
- Gemma
- Qwen

Hugging Face is a popular platform where developers can discover model repositories, model weights, documentation, and related tools.

Website:

https://huggingface.co/

### Advantages

- More control over deployment.
- Can run models locally or on private infrastructure.
- Greater flexibility for customization.
- Can reduce dependence on external model APIs.

### Disadvantages

- Requires suitable hardware or cloud infrastructure.
- Deployment and maintenance become our responsibility.
- Large models can require significant memory and compute.
- License restrictions may apply.

**Important terminology:** Not every model described as open is fully open-source in the strict sense. Some provide open weights but have restrictions on usage, distribution, or commercial deployment. Always check the model license.

## 9.3 Closed-Source vs Open Models

| Feature | Closed-Source / Hosted | Open-Weight / Self-Hosted |
|---|---|---|
| Access | Usually API | Model download or hosted service |
| Infrastructure | Provider-managed | Can be self-managed |
| Customization | Depends on provider | Often more flexible |
| Cost | API usage charges | Infrastructure and operational cost |
| Deployment | Easier to start | Requires setup |
| Control | Provider-dependent | More infrastructure control |

### Which one should we use?

It depends on the application.

For a small application, a hosted API may be the easiest starting point.

For an organization that needs more infrastructure control, private deployment, or customization, self-hosted models may be worth evaluating.

Open models are not automatically cheaper or better. Hardware, performance, operational overhead, and licensing all matter.

---

# 10. Using Open-Source Models Through Hugging Face

Hugging Face provides a large collection of pre-trained models.

We can use models from Hugging Face for different tasks:

- Text generation
- Text classification
- Embeddings
- Translation
- Summarization
- Image processing

For this lecture, the important concept is that we can use locally available models instead of depending entirely on paid APIs.

A model can be downloaded and loaded into our Python application, provided our system has the required dependencies and resources.

### Basic Hugging Face workflow

```text
Select Model from Hugging Face
          |
          v
Download Model
          |
          v
Load Model in Python
          |
          v
Provide Input
          |
          v
Generate Output
```

### Important considerations

Before downloading a model, check:

1. Model size.
2. Required RAM and VRAM.
3. Model architecture.
4. Supported tasks.
5. License.
6. Installation requirements.

A large model may not run efficiently on a normal laptop.

---

# 11. Embedding Models in Detail

Now let's move to the second major category: Embedding Models.

An Embedding Model converts text into a vector representation.

Example:

```text
Text:
"I love machine learning"

Embedding:
[0.12, 0.45, -0.32, 0.78, ...]
```

The vector contains numerical values that represent semantic features learned by the embedding model.

## 11.1 Why Do We Need Embeddings?

Suppose we have these two sentences:

```text
Sentence 1:
I love machine learning.

Sentence 2:
I enjoy studying artificial intelligence.
```

The wording is different, but the meanings are related.

A keyword-based search may not identify their relationship effectively.

An embedding model converts both sentences into vectors.

We can then compare the vectors to estimate semantic similarity.

This is the foundation of semantic search.

## 11.2 Embedding Model Workflow

```text
Sentence 1 -----------------+
                            |
                            v
                     Embedding Model
                            |
                            v
                       Vector 1

Sentence 2 -----------------+
                            |
                            v
                     Embedding Model
                            |
                            v
                       Vector 2

                            |
                            v
                    Similarity Calculation
                            |
                            v
                    Similarity Score
```

If the vectors are close in the embedding space, they may represent semantically related text.

The exact result depends on the embedding model and similarity metric.

---

# 12. OpenAI Embedding Models

OpenAI also provides embedding models through its API.

LangChain offers the `OpenAIEmbeddings` integration.

## 12.1 Install Required Package

```bash
uv add langchain-openai
```

## 12.2 Generate Embeddings

```python
from dotenv import load_dotenv
from langchain_openai import OpenAIEmbeddings

load_dotenv()

embedding_model = OpenAIEmbeddings(
    model="text-embedding-3-small"
)

text = "I love machine learning"

vector = embedding_model.embed_query(text)

print(vector)
```

### Explanation

**1. Create an embedding model**

```python
embedding_model = OpenAIEmbeddings(
    model="text-embedding-3-small"
)
```

We select the embedding model.

**2. Generate an embedding**

```python
vector = embedding_model.embed_query(text)
```

This converts the input text into a numerical vector.

**3. Print the vector**

```python
print(vector)
```

The output is a list of floating-point numbers.

## 12.3 Understand Embedding Dimensions

An embedding dimension represents the number of numerical values in the generated vector.

For example:

```python
vector = [0.12, 0.45, -0.32, 0.78]

print(len(vector))
```

Output:

```text
4
```

The vector has 4 dimensions.

Actual embedding models generally produce much larger vectors.

For example, OpenAI's `text-embedding-3-small` produces 1536 dimensions by default.

**Remember:** Embedding dimensions are determined by the model and its configuration. They are not chosen randomly by the application.

---

# 13. Open-Source Embedding Models Using Hugging Face

We do not always need a paid API to generate embeddings.

We can also use open-source embedding models locally.

One popular library is Sentence Transformers.

Website:

https://www.sbert.net/

A commonly used model is:

`sentence-transformers/all-MiniLM-L6-v2`

It converts sentences into 384-dimensional vectors.

## 13.1 Install Dependencies

```bash
uv add langchain-huggingface sentence-transformers
```

## 13.2 Generate Embeddings

```python
from langchain_huggingface import HuggingFaceEmbeddings

embedding_model = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

text = "I love machine learning"

vector = embedding_model.embed_query(text)

print(vector)
print("Dimensions:", len(vector))
```

Output:

```text
[0.12, -0.23, 0.45, ...]
Dimensions: 384
```

The actual numerical values will vary.

### What happens internally?

```text
Input Text
    |
    v
Sentence Transformer
    |
    v
Neural Network
    |
    v
384-Dimensional Vector
```

The model converts the sentence into a vector that can be compared with other vectors.

### OpenAI vs Hugging Face Embeddings

| Feature | OpenAI Embeddings | Hugging Face Embeddings |
|---|---|---|
| Execution | Hosted API | Can run locally |
| API Key | Required | Not required for local inference |
| Cost | API usage charges | No per-request API charge for local inference |
| Hardware | Provider manages inference | Your system manages inference |
| Example | text-embedding-3-small | all-MiniLM-L6-v2 |

The choice depends on accuracy requirements, cost, hardware, latency, and deployment needs.

---

# 14. Document Similarity Using Embeddings

This is one of the most important practical applications covered in the lecture.

Suppose we have two documents:

```python
doc1 = "I love machine learning and artificial intelligence."

doc2 = "I enjoy studying AI and machine learning."
```

We want to determine how similar these documents are.

Comparing only individual words is not sufficient because the same meaning can be expressed using different words.

We can use embeddings and cosine similarity.

## 14.1 Step 1: Generate Embeddings

```python
from langchain_huggingface import HuggingFaceEmbeddings

embedding_model = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

doc1 = "I love machine learning and artificial intelligence."
doc2 = "I enjoy studying AI and machine learning."

vector1 = embedding_model.embed_query(doc1)
vector2 = embedding_model.embed_query(doc2)
```

Now we have two numerical vectors.

## 14.2 Step 2: Calculate Cosine Similarity

Cosine similarity measures the cosine of the angle between two vectors.

Formula:

\[
\text{Cosine Similarity}(A,B)
=
\frac{A \cdot B}{\|A\|\|B\|}
\]

Where:

- \(A\) = First vector.
- \(B\) = Second vector.
- \(A \cdot B\) = Dot product.
- \(\|A\|\) = Magnitude of vector A.
- \(\|B\|\) = Magnitude of vector B.

For normalized vectors, cosine similarity is equivalent to their dot product.

## 14.3 Step 3: Implement Cosine Similarity

We can use scikit-learn:

```bash
uv add scikit-learn
```

```python
from sklearn.metrics.pairwise import cosine_similarity

similarity = cosine_similarity(
    [vector1],
    [vector2]
)

print(similarity[0][0])
```

Example output:

```text
0.85
```

This is an illustrative output. The actual score depends on the embedding model and input sentences.

### Understanding the Score

For cosine similarity:

| Score | General Interpretation |
|---|---|
| Close to 1 | Vectors point in similar directions |
| Close to 0 | Vectors are approximately unrelated in direction |
| Close to -1 | Vectors point in opposite directions |

The score should not be interpreted as a universal percentage of semantic similarity.

The correct interpretation depends on the embedding model, data, and application.

## 14.4 Complete Document Similarity Program

```python
from langchain_huggingface import HuggingFaceEmbeddings
from sklearn.metrics.pairwise import cosine_similarity

# Initialize embedding model
embedding_model = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

# Documents
doc1 = "I love machine learning and artificial intelligence."

doc2 = "I enjoy studying AI and machine learning."

# Generate embeddings
vector1 = embedding_model.embed_query(doc1)
vector2 = embedding_model.embed_query(doc2)

# Calculate similarity
similarity = cosine_similarity(
    [vector1],
    [vector2]
)

print("Similarity Score:", similarity[0][0])
```

### What did we achieve?

We converted two text documents into numerical vectors and compared them mathematically.

This is a basic implementation of semantic similarity.

---

# 15. Real-World Applications of Embeddings

Embeddings are not limited to comparing two sentences.

They are used in many production applications.

## 15.1 Semantic Search

Suppose a user searches:

```text
How can I reset my password?
```

Our database contains:

```text
Document 1:
Password recovery instructions.

Document 2:
Company holiday policy.

Document 3:
Steps to change your account password.
```

An embedding-based search can retrieve relevant documents even when the exact keywords do not match.

## 15.2 RAG Applications

In RAG, we convert documents into embeddings and store them in a vector database.

When the user asks a question, we generate an embedding for the query and retrieve similar document chunks.

```text
Company Documents
       |
       v
Text Splitting
       |
       v
Embedding Model
       |
       v
Vector Database

User Question
       |
       v
Query Embedding
       |
       v
Similarity Search
       |
       v
Relevant Chunks
       |
       v
Language Model
       |
       v
Final Answer
```

## 15.3 Recommendation Systems

Embeddings can represent products, users, or content.

We can compare vectors to find similar products or content.

Example:

A user likes a particular programming course.

The recommendation system can retrieve courses with similar embedding representations.

## 15.4 Document Clustering

Embeddings can help group documents with similar meanings.

For example:

- Python-related documents.
- Machine learning documents.
- Database documents.
- Cloud computing documents.

Clustering algorithms can operate on the generated vectors.

---

# 16. Important Concept: Embedding Model Consistency

When building a RAG application, we generally need to use the same compatible embedding space for documents and user queries.

For example:

```text
Document
   |
   v
Embedding Model A
   |
   v
Document Vector

User Query
   |
   v
Embedding Model A
   |
   v
Query Vector
```

Both vectors can now be compared in the same embedding space.

### What if we use different embedding models?

Suppose:

```text
Document -> Model A -> 384 dimensions

Query -> Model B -> 768 dimensions
```

These vectors cannot be directly compared using ordinary vector similarity because their dimensions differ.

Even if both models produce 384-dimensional vectors, their embedding spaces may not be compatible.

**Important:** Same dimensions do not guarantee the same embedding space.

If we switch to an incompatible embedding model, we generally need to regenerate the stored document embeddings.

This is especially important when upgrading embedding models in production RAG applications.

---

# 17. Complete Architecture: Language Model + Embedding Model

Let's combine everything.

Suppose we are building a company knowledge assistant.

We have:

- Company documents.
- A vector database.
- An embedding model.
- A language model.
- A user asking questions.

### Document Ingestion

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
```

### User Query

```text
User Question
       |
       v
Embedding Model
       |
       v
Query Vector
       |
       v
Vector Database
       |
       v
Relevant Document Chunks
       |
       v
Prompt + Retrieved Context
       |
       v
Language Model
       |
       v
Final Answer
```

### Role of Each Component

| Component | Responsibility |
|---|---|
| Document Loader | Loads documents |
| Text Splitter | Splits documents into chunks |
| Embedding Model | Converts text into vectors |
| Vector Database | Stores and searches vectors |
| Retriever | Retrieves relevant chunks |
| Language Model | Generates the final answer |

This is the foundation of a RAG application.

---

# 18. Important Terminology

| Term | Meaning |
|---|---|
| Language Model | Model that generates text |
| Chat Model | Model interface designed for conversational messages |
| Embedding | Numerical representation of text |
| Embedding Dimension | Number of values in an embedding vector |
| OpenAI | AI company providing hosted models |
| Anthropic | AI company providing Claude models |
| Hugging Face | Platform and ecosystem for AI models |
| Sentence Transformers | Library for generating sentence embeddings |
| Temperature | Parameter controlling generation randomness |
| Maximum Output Tokens | Limit on generated output tokens |
| Context Window | Amount of context a model can process |
| Semantic Search | Search based on meaning rather than exact keyword matching |
| Cosine Similarity | Metric for comparing vector directions |
| Vector Database | Database designed to store and search vectors |
| `invoke()` | LangChain method for invoking a model |
| `AIMessage` | LangChain message object representing AI output |

---

# 19. Interview Questions and Answers

### Q1. What are models in LangChain?

Models are components that allow applications to interact with different AI models through standardized interfaces.

### Q2. What are the two major types of models in LangChain?

1. Language Models.
2. Embedding Models.

### Q3. What is the difference between a Language Model and an Embedding Model?

A Language Model generates text, whereas an Embedding Model converts text into numerical vectors.

### Q4. What is a Chat Model?

A Chat Model is designed to process structured conversational messages containing roles such as System, Human, and AI.

### Q5. What is the difference between traditional LLMs and Chat Models?

Traditional text-completion models accept plain text prompts and generate continuations. Chat Models accept structured conversational messages.

### Q6. Does a Chat Model automatically remember previous conversations?

No. The application generally needs to maintain and pass the conversation history or use an appropriate persistence mechanism.

### Q7. What is the purpose of LangChain's model component?

It provides standardized interfaces for integrating different model providers into applications.

### Q8. What is `invoke()` in LangChain?

`invoke()` is a method used to send input to a model and receive its response.

### Q9. What is temperature?

Temperature controls the randomness of generated responses. Lower values generally produce more predictable responses, while higher values produce more variation.

### Q10. What is the maximum output token parameter?

It controls the maximum number of tokens the model can generate in a response.

### Q11. What is the difference between context window and maximum output tokens?

The context window determines how much input and output context the model can handle. Maximum output tokens limits the generated response.

### Q12. What is the difference between closed-source and open-weight models?

Closed-source models are generally accessed through provider-managed services, while open-weight models can often be downloaded and deployed on our own infrastructure, subject to their licenses.

### Q13. What is Hugging Face?

Hugging Face is a platform and ecosystem that provides access to models, datasets, and tools for machine learning and AI development.

### Q14. What is an embedding?

An embedding is a numerical vector representation of data, such as text, that can be used for similarity search and other machine learning tasks.

### Q15. What is an embedding dimension?

It is the number of numerical values contained in an embedding vector.

### Q16. What is semantic search?

Semantic search retrieves information based on meaning and context rather than relying only on exact keyword matching.

### Q17. What is cosine similarity?

Cosine similarity measures the cosine of the angle between two vectors to estimate how similar their directions are.

### Q18. Why do we need embedding models in RAG?

Embedding models convert document chunks and user queries into vectors so that relevant information can be retrieved through similarity search.

### Q19. Can we use open-source embedding models without an API key?

Yes. Models such as Sentence Transformers can run locally without requiring a paid embedding API.

### Q20. Can two embedding vectors with different dimensions be compared directly?

Not using ordinary vector similarity operations. They must have compatible dimensions and belong to a compatible embedding space.

### Q21. If two embedding models generate vectors with the same dimensions, can we compare them directly?

Not necessarily. Equal dimensions do not guarantee compatible embedding spaces.

### Q22. Why is cosine similarity used in document similarity?

It helps compare the direction of two vectors, making it useful for measuring similarity between embeddings.

### Q23. What happens when we change the embedding model in a RAG application?

If the new model uses an incompatible embedding space, we generally need to regenerate embeddings for the stored documents.

### Q24. Can LangChain work with OpenAI and Anthropic using similar code?

Yes. Both integrations support a similar invocation pattern, although provider-specific capabilities and configurations may differ.

### Q25. What is the role of an embedding model in a recommendation system?

It converts users, products, or content into vectors so that similar items can be identified through vector similarity.

---

# 20. Final Summary

In this lecture, we explored the Model component of LangChain in detail.

The most important concepts are:

1. LangChain provides standardized interfaces for interacting with different AI model providers.
2. Language Models generate text from input.
3. Chat Models work with structured conversational messages.
4. Chat Models do not automatically maintain conversation history.
5. Temperature controls the randomness of generated output.
6. Maximum output tokens controls the maximum generated response length.
7. OpenAI and Anthropic provide hosted model APIs.
8. Open-weight models can be deployed locally or on private infrastructure, subject to hardware and licensing requirements.
9. Embedding Models convert text into numerical vectors.
10. Embeddings are useful for semantic search, RAG, recommendation systems, and document similarity.
11. Cosine similarity helps compare embedding vectors.
12. Documents and queries should use compatible embedding spaces.
13. LangChain makes it easier to integrate different models into the same application.

## Most Important Takeaway

**Language Models generate answers, whereas Embedding Models help applications understand and compare the meaning of text through numerical representations.**

Both are important building blocks of modern Generative AI applications, especially RAG systems.

---

# 21. References

- [CampusX - LangChain Models | In-depth Tutorial with Code Demo](https://www.youtube.com/watch?v=HdcLE8JuMrA)
- [CampusX - Complete Generative AI using LangChain Playlist](https://www.youtube.com/playlist?list=PLKnIA16_RmvaTbihpo4MtzVm4XOQa0ER0)
- [LangChain Documentation](https://docs.langchain.com/)
- [OpenAI Documentation](https://platform.openai.com/docs/)
- [Anthropic Documentation](https://docs.anthropic.com/)
- [Hugging Face](https://huggingface.co/)
- [Sentence Transformers Documentation](https://www.sbert.net/)

