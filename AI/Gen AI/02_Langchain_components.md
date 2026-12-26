# 03 - LangChain Components

## 1. Introduction

LangChain is an open-source framework used to build applications powered by Large Language Models (LLMs).

In the previous lecture, we understood why LangChain is needed and how it simplifies the integration of different components.

In this lecture, we will understand the six major components of LangChain and the problems each component solves.

### Six Core Components of LangChain

| Component | Main Responsibility |
|---|---|
| Models | Interact with AI models |
| Prompts | Prepare instructions and inputs for models |
| Chains | Connect multiple operations into workflows |
| Indexes | Connect LLMs with external knowledge sources |
| Memory | Maintain conversational context |
| Agents | Decide and use tools to accomplish tasks |

### Overall Architecture

```text
             User Input
                 |
                 v
              Prompts
                 |
                 v
               Models
                 |
                 v
              Chains
                 |
          --------------
          |            |
          v            v
        Indexes       Memory
          |
          v
    External Knowledge

          Agents
             |
             v
       External Tools
             |
             v
       Final Response
```

This diagram represents the conceptual components discussed in the lecture, not a mandatory execution sequence. In an actual application, these components can be combined in different ways.

---

# 2. Models

**Timestamp: 05:46 - 16:47**

Models are one of the most important components of LangChain.

A model is the actual AI system that performs a task such as generating text, understanding language or converting text into numerical representations.

In LangChain, the Model component provides a standardized interface for interacting with different AI models.

## 2.1 Why Do We Need Models?

Let's understand the problem first.

Suppose we want to build an AI chatbot.

We decide to use OpenAI's GPT model.

To communicate with GPT, we need to use the OpenAI API.

Now suppose we want to switch to Google's Gemini model.

The problem is that different companies provide different APIs, SDKs, request formats and response structures.

For example:

- OpenAI has its own API structure.
- Google Gemini has its own API structure.
- Anthropic Claude has its own API structure.

If we directly integrate every provider into our application, we may need to write separate implementation code for each provider.

This creates problems:

1. Different API structures.
2. Different authentication methods.
3. Different request and response formats.
4. More provider-specific code.
5. Difficulties when switching between providers.

### How Does LangChain Solve This?

LangChain provides standardized interfaces for interacting with supported models.

Instead of managing every provider's implementation independently, we can use the appropriate LangChain integration.

Conceptually:

```text
             Application
                  |
                  v
          LangChain Model Interface
                  |
          ----------------------
          |          |         |
          v          v         v
        OpenAI     Gemini    Anthropic
          |          |         |
          v          v         v
         GPT       Gemini     Claude
```

This makes switching between supported providers easier.

**Important:** LangChain reduces integration effort, but different providers can still have different capabilities and configuration requirements.

## 2.2 Types of Models in LangChain

There are two important model categories discussed in this lecture:

1. Language Models
2. Embedding Models

### A. Language Models

Language Models are models that work with language and generate text-based responses.

They accept text input and produce text output.

Example:

```text
Input:
Explain Machine Learning in simple language.

        |
        v

    Language Model

        |
        v

Output:
Machine Learning is a branch of AI
that allows computers to learn from data.
```

Examples:

- OpenAI GPT
- Google Gemini
- Anthropic Claude
- Meta Llama
- Qwen

### B. Embedding Models

Embedding models convert text into numerical vectors.

These vectors represent the semantic information of the input text.

Example:

```text
Input:
I love programming.

        |
        v

   Embedding Model

        |
        v

Output:
[0.12, 0.45, -0.23, 0.67, ...]
```

These embeddings are useful for:

- Semantic Search
- Similarity Search
- RAG Applications
- Document Retrieval
- Recommendation Systems

### Language Models vs Embedding Models

| Language Models | Embedding Models |
|---|---|
| Generate text responses | Generate numerical vectors |
| Used for text generation | Used for semantic representation |
| Input: Text/messages | Input: Text |
| Output: Text or structured response | Output: Vector |
| Example: GPT, Gemini | Example: text-embedding models |

**Important:** A language model and an embedding model perform different tasks. An embedding model does not generate a conversational answer.

## 2.3 Other Model Capabilities

When selecting a model, we should also consider its capabilities.

Some important capabilities include:

**1. Structured Output**

The model can return responses in a predefined structure, such as JSON.

Example:

```json
{
    "name": "Rahul",
    "age": 25,
    "city": "Delhi"
}
```

This is useful when our application needs predictable data instead of unstructured text.

**2. Local Model Support**

Some models can run locally instead of depending on a cloud API.

Examples:

- Llama
- Qwen
- Mistral

Tools such as Ollama help run supported models locally.

**3. Multimodal Input**

Some models can process multiple types of input, such as:

- Text
- Images
- Audio
- Video

For example, a multimodal model can analyze an image and answer questions about it.

**4. Tool Calling**

Some models can generate structured tool-call requests that allow an application or agent framework to invoke external functions.

We will understand this in the Agents section.

**Key Takeaway:** The Model component provides a common way to work with different AI models without tightly coupling the entire application to one provider.

---

# 3. Prompts

**Timestamp: 16:47 - 24:20**

A prompt is the input or instruction that we provide to an LLM to get a desired response.

Prompts play a very important role in determining the quality, format and behavior of an LLM's response.

Let's understand this with an example.

Suppose we ask an LLM:

```text
Explain Artificial Intelligence.
```

It may provide a detailed technical explanation.

Now we change the prompt:

```text
Explain Artificial Intelligence
in simple language for a beginner.
```

The response will likely be different.

Even small changes in instructions can influence the model's output.

This is why Prompt Engineering is an important part of Generative AI.

## 3.1 What is Prompt Engineering?

Prompt Engineering is the process of designing and improving prompts to get more useful and relevant responses from an LLM.

It involves:

- Providing clear instructions.
- Defining the model's role.
- Providing relevant context.
- Specifying output formats.
- Providing examples when needed.
- Adding constraints.

## 3.2 Why Do We Need Prompt Templates in LangChain?

Suppose we are building an application that generates summaries.

We want users to provide:

- Topic
- Tone

For example:

User 1:

```text
Topic: Cricket
Tone: Funny
```

User 2:

```text
Topic: Artificial Intelligence
Tone: Professional
```

We could manually create a different prompt for every user.

However, this is not scalable.

Instead, we can create a reusable prompt template.

### Dynamic Prompt Templates

A prompt template contains placeholders that are replaced with actual values at runtime.

Example:

```text
You are an expert content writer.

Write about {topic}
in a {tone} tone.
```

When the user provides values:

```text
topic = Cricket
tone = Funny
```

The final prompt becomes:

```text
You are an expert content writer.

Write about Cricket
in a Funny tone.
```

This makes prompts reusable and dynamic.

## 3.3 Types of Prompting Techniques

The lecture discusses three important prompting approaches.

### A. Dynamic Prompting

Dynamic prompting means creating prompts using variables or placeholders.

Example:

```text
Explain {topic} in {language}.
```

Input:

```python
topic = "Machine Learning"
language = "Hindi"
```

Final Prompt:

```text
Explain Machine Learning in Hindi.
```

Use cases:

- Content generation.
- Translation.
- Summarization.
- Personalized responses.

### B. Role-Based Prompting

In role-based prompting, we assign a specific role or identity to the LLM.

This helps guide the model's behavior and response style.

Example:

```text
You are an experienced doctor.

Explain viral fever in simple language.
Also explain its common symptoms and precautions.
```

Other examples:

```text
You are an experienced Python developer.
Review the following Python code.
```

```text
You are a professional HR manager.
Draft a formal interview invitation.
```

In modern chat APIs, instructions can be separated into system and user messages.

Example:

```text
System Message:
You are an experienced Python developer.
Always explain code in simple language.

User Message:
Explain Python decorators.
```

### C. Few-Shot Prompting

Few-shot prompting means providing examples to an LLM before asking it to perform a task.

The model uses those examples to understand the expected pattern.

Let's understand this with a customer support example.

Suppose we want to classify customer messages into:

- Complaint
- Feedback
- Query

We provide examples:

```text
Example 1:

Input:
My product was damaged.

Output:
Complaint
```

```text
Example 2:

Input:
The delivery experience was excellent.

Output:
Feedback
```

```text
Example 3:

Input:
When will my order arrive?

Output:
Query
```

Now we provide a new message:

```text
Input:
I received the wrong product.
```

Expected Output:

```text
Complaint
```

The examples help the LLM understand the expected classification format.

### Zero-Shot vs One-Shot vs Few-Shot

| Technique | Meaning |
|---|---|
| Zero-Shot | No examples are provided |
| One-Shot | One example is provided |
| Few-Shot | A few examples are provided |

**Key Takeaway:** Prompt templates help us create reusable prompts, while prompt engineering helps us design better instructions for LLMs.

---

# 4. Chains

**Timestamp: 24:20 - 31:55**

Chains are one of the most important components of LangChain.

A Chain connects multiple operations or components into a workflow.

The output of one operation can automatically become the input of another operation.

Let's understand why we need Chains.

## 4.1 Why Do We Need Chains?

Suppose we want to build an application that:

1. Accepts a long English paragraph.
2. Translates it into Hindi.
3. Summarizes the translated paragraph.
4. Returns the final summary.

We need two LLM operations.

**Operation 1: Translation**

Input:

```text
A long English paragraph.
```

Output:

```text
Hindi translation of the paragraph.
```

**Operation 2: Summarization**

Input:

```text
Hindi translation.
```

Output:

```text
Short Hindi summary.
```

Without a chain, we need to manually manage the output of the first operation and pass it to the second operation.

Conceptually:

```python
translated_text = translation_model.invoke(
    english_text
)

summary = summary_model.invoke(
    translated_text
)
```

As workflows become more complicated, manually connecting every operation becomes difficult.

### How Do Chains Solve This?

Chains allow us to connect operations into a single workflow.

```text
       English Text
             |
             v
     Translation Model
             |
             v
       Hindi Text
             |
             v
     Summarization Model
             |
             v
      Hindi Summary
```

Now we can execute the workflow by providing the initial input.

The intermediate output is passed between the connected operations.

## 4.2 Types of Chains

The lecture discusses three important types of chains.

### A. Sequential Chain

In a Sequential Chain, operations execute one after another.

The output of the first operation becomes the input of the next operation.

Example:

```text
       User Input
            |
            v
        LLM 1
            |
            v
       LLM 2
            |
            v
        LLM 3
            |
            v
      Final Output
```

Real-world example:

1. Generate a blog title.
2. Generate a blog outline using the title.
3. Write the blog using the outline.

Each operation depends on the previous output.

### B. Parallel Chain

In a Parallel Chain, multiple operations execute independently at the same time using the same initial input or shared context.

Their outputs can later be combined.

Example:

Suppose the user provides an incident report.

We want to generate:

- A technical analysis.
- A business impact report.
- A security analysis.

Instead of executing these operations one after another, we can execute them in parallel.

```text
                 User Input
                      |
           ----------------------
           |          |         |
           v          v         v
         LLM 1      LLM 2     LLM 3
           |          |         |
           v          v         v
       Technical   Business  Security
       Analysis     Impact   Analysis
           |          |         |
           -----------|----------
                      |
                      v
                Combined Output
```

Benefits:

- Independent tasks can run simultaneously.
- Reduces overall execution time.
- Useful when multiple outputs are required from the same input.

### C. Conditional Chain

A Conditional Chain executes different operations depending on a condition.

Example:

Suppose we build a customer feedback system.

The system receives feedback and checks whether it is positive or negative.

If feedback is positive:

- Generate a thank-you message.

If feedback is negative:

- Generate an apology.
- Trigger an email to customer support.

Architecture:

```text
             User Feedback
                   |
                   v
             Sentiment Check
                   |
             -------------
             |           |
          Positive     Negative
             |           |
             v           v
       Thank You      Apology
        Message       Message
                         |
                         v
                  Notify Support
```

This allows applications to make decisions based on conditions.

**Important:** Sequential, parallel and conditional chains describe workflow patterns. Modern LangChain uses Runnable composition, branching and other orchestration mechanisms rather than requiring the older legacy Chain classes.

## 4.3 Summary of Chain Types

| Chain Type | Working | Example |
|---|---|---|
| Sequential | One operation after another | Translation followed by summarization |
| Parallel | Multiple operations at the same time | Technical and business analysis |
| Conditional | Selects operations based on conditions | Positive vs negative feedback |

**Key Takeaway:** Chains help us connect multiple operations and build complex workflows without manually managing every intermediate step.

---

# 5. Indexes

**Timestamp: 31:55 - 39:10**

Indexes help connect LLM applications with external knowledge sources.

This is particularly important when we want an LLM to answer questions using data that was not included in its original training.

Let's understand the problem.

## 5.1 Why Do We Need Indexes?

Suppose we use ChatGPT.

We ask:

```text
What is the leave policy of XYZ Company?
```

The LLM may not know the answer because the company's internal leave policy is private information.

An LLM generally cannot access our private documents automatically.

We need to connect the LLM with external knowledge sources.

Examples:

- PDF documents.
- Company policies.
- Websites.
- Databases.
- Internal documentation.

This is where the Indexes component becomes useful.

## 5.2 Components of Indexes

The lecture discusses four major components:

1. Document Loaders
2. Text Splitters
3. Vector Stores
4. Retrievers

Let's understand each one.

### A. Document Loaders

Document Loaders are responsible for loading data from different sources.

Examples:

- PDF files.
- Text files.
- CSV files.
- Word documents.
- Websites.

Suppose our company has an HR policy PDF.

The Document Loader extracts its content so that it can be processed further.

```text
       HR Policy PDF
              |
              v
        Document Loader
              |
              v
        Extracted Text
```

### B. Text Splitters

A document may contain hundreds of pages.

Sending the entire document to an LLM every time is inefficient.

Therefore, we divide the document into smaller pieces called chunks.

This process is called Text Splitting or Chunking.

Example:

Original Text:

```text
A company provides 20 annual paid leaves.

Employees can carry forward 5 unused leaves.

Employees must request leave through the HR portal.
```

After splitting:

```text
Chunk 1:
A company provides 20 annual paid leaves.

Chunk 2:
Employees can carry forward 5 unused leaves.

Chunk 3:
Employees must request leave through the HR portal.
```

Why do we need chunking?

- Makes large documents manageable.
- Helps retrieve relevant information.
- Reduces unnecessary context.
- Makes embedding generation easier.

### C. Vector Stores

After splitting documents into chunks, we convert the chunks into embeddings.

These embeddings need to be stored somewhere.

A Vector Store is responsible for storing and retrieving vector representations.

Examples:

- FAISS.
- Chroma.
- Pinecone.
- Weaviate.
- Qdrant.

Example:

```text
       Document Chunks
              |
              v
        Embedding Model
              |
              v
          Embeddings
              |
              v
          Vector Store
```

The Vector Store stores the embeddings along with associated information such as document text and metadata, depending on the implementation.

### D. Retrievers

A Retriever is responsible for retrieving relevant documents based on a user's query.

Suppose the user asks:

```text
How many paid leaves do employees receive?
```

The retriever searches the stored document information and returns relevant chunks.

Example:

```text
User Question
      |
      v
 Query Embedding
      |
      v
 Semantic Search
      |
      v
 Relevant Chunks
```

These retrieved chunks can then be provided to the LLM as context.

**Important:** A Retriever is not itself a vector database. It is an interface or component responsible for fetching relevant information from an underlying data source.

## 5.3 Complete Indexing Workflow

Let's combine all four components.

### Document Ingestion

```text
        Company PDF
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
          Vector Store
```

### User Query

```text
         User Question
                |
                v
          Retriever
                |
                v
       Relevant Document Chunks
                |
                v
        Context + User Question
                |
                v
                LLM
                |
                v
          Final Answer
```

## 5.4 Real-World Example

Suppose we build an AI assistant for an organization.

The organization has thousands of documents.

Employees can ask questions such as:

- What is the annual leave policy?
- What is the notice period?
- How many holidays are available?
- What is the reimbursement policy?

The LLM uses the retrieved information from company documents to answer these questions.

This approach forms the foundation of Retrieval-Augmented Generation (RAG).

We will study RAG separately in detail.

**Key Takeaway:** Indexes help connect LLM applications with external knowledge sources so that models can answer questions using relevant information beyond their original training data.

---

# 6. Memory

**Timestamp: 39:10 - 44:04**

Memory is a component that helps maintain conversational context across multiple interactions.

To understand why we need memory, first understand one important property of LLM APIs.

## 6.1 Stateless Nature of LLM APIs

Most basic LLM API calls are stateless.

This means the model does not automatically remember previous API requests.

Let's understand this with an example.

User:

```text
My name is Rahul.
```

Assistant:

```text
Nice to meet you, Rahul!
```

Now the user asks:

```text
What is my name?
```

If we send only this second question to a stateless model, it may not know the answer.

Why?

Because the previous conversation was not included in the new request.

The model does not automatically have access to the complete conversation history.

## 6.2 How Does Memory Solve This?

Memory maintains relevant information from previous interactions and makes it available when generating future responses.

Example:

```text
User:
My name is Rahul.

        |
        v

    Conversation
       Memory
        |
        v

User:
What is my name?

        |
        v

Memory + Current Question
        |
        v

       LLM
        |
        v

Assistant:
Your name is Rahul.
```

Memory helps the application maintain conversational continuity.

## 6.3 Types of Memory

The lecture introduces different types of memory.

### A. Conversation Buffer Memory

Conversation Buffer Memory stores the complete conversation history.

Example:

```text
User: My name is Rahul.

Assistant: Nice to meet you, Rahul!

User: I am learning Python.

Assistant: That's great!

User: What is my name?
```

The complete history is provided to the model along with the current question.

Advantages:

- Preserves complete conversation history.
- Useful when earlier details are important.
- Maintains conversational context.

Disadvantages:

- Conversation history keeps growing.
- More tokens may be consumed.
- Can become expensive for long conversations.
- May exceed the model's context window.

### B. Conversation Buffer Window Memory

Conversation Buffer Window Memory stores only the most recent N interactions or conversation messages, depending on the implementation.

For example, if the window size is 2:

```text
Complete Conversation:

Message 1
Message 2
Message 3
Message 4
Message 5
```

Only the latest messages within the configured window are retained.

Example:

```text
Message 4
Message 5
```

Advantages:

- Controls the amount of conversation history.
- Reduces token consumption.
- Useful for maintaining recent conversational context.

Disadvantages:

- Older information may be lost.
- The model may not remember details from earlier interactions.

### C. Conversation Summary Memory

Conversation Summary Memory stores a summarized version of the conversation instead of the complete conversation.

Example:

Original Conversation:

```text
User:
My name is Rahul.

Assistant:
Nice to meet you!

User:
I am learning Python and working
on a machine learning project.

Assistant:
That's great!
```

Summary:

```text
The user's name is Rahul.
He is learning Python and working
on a Machine Learning project.
```

This summary can be provided in future interactions.

Advantages:

- Reduces the amount of conversation history.
- Preserves important information.
- Useful for long conversations.

Disadvantages:

- Some details may be lost during summarization.
- Summary generation introduces additional processing.

### D. Custom Memory

Custom Memory allows developers to store specific information according to application requirements.

For example, a customer support chatbot may store:

```text
Customer ID: 101

Customer Name: Rahul

Preferred Language: English

Previous Issue: Payment Failure
```

This information can be retrieved when required.

Advantages:

- Application-specific memory.
- Greater control over stored information.
- Can be integrated with databases and external storage.

## 6.4 Comparison of Memory Types

| Memory Type | What It Stores | Main Advantage |
|---|---|---|
| Buffer Memory | Complete conversation | Full conversation history |
| Buffer Window Memory | Recent N messages | Controls context size |
| Summary Memory | Conversation summary | Saves tokens |
| Custom Memory | Application-specific information | Flexible storage |

## 6.5 Important Modern Understanding

The memory classes discussed above belong to older LangChain memory abstractions.

In modern LLM applications, conversation history and long-term memory are often implemented using:

- Message history.
- Database storage.
- Summarization.
- Retrieval-based memory.
- Application-specific state management.

For example, LangGraph supports stateful workflows and persistence through checkpointers.

**Key Takeaway:** LLM API calls do not automatically remember previous interactions. Memory or conversation-history management allows applications to maintain context.

---

# 7. Agents

**Timestamp: 44:04 - End**

Agents are one of the most important concepts in modern Generative AI.

An AI Agent is a system that uses an LLM to decide what actions are needed to accomplish a task and can interact with external tools.

To understand Agents, let's first understand the limitation of a normal chatbot.

## 7.1 Chatbot vs AI Agent

Suppose we ask a normal chatbot:

```text
What is the current temperature in Delhi?
```

A normal LLM may not know the current temperature because its training data is not necessarily up to date.

It needs access to an external source to obtain current information.

Now suppose we ask:

```text
Find the current temperature in Delhi
and multiply it by 3.
```

To solve this problem, the system needs to:

1. Get the current temperature.
2. Perform a mathematical calculation.
3. Return the final result.

A normal LLM cannot reliably perform the real-time data retrieval without access to an appropriate tool.

An AI Agent can solve this by using external tools.

## 7.2 What Are Tools?

Tools are external functions or services that an AI application can invoke to perform specific tasks.

Examples:

- Calculator.
- Weather API.
- Search API.
- Database query.
- Email service.
- File operations.
- External business APIs.

Each tool has a specific responsibility.

Example:

| Tool | Responsibility |
|---|---|
| Calculator | Perform mathematical calculations |
| Weather API | Retrieve weather information |
| Search API | Search external information |
| Database Tool | Retrieve database records |
| Email Tool | Send emails |

## 7.3 How Does an Agent Work?

Let's understand the example discussed in the lecture.

User Query:

```text
Find today's temperature in Delhi
and multiply it by 3.
```

The agent has access to two tools:

1. Weather API.
2. Calculator.

### Step-by-Step Execution

**Step 1: Understand the User Query**

The agent identifies that the user wants the current temperature in Delhi multiplied by 3.

**Step 2: Identify Required Actions**

The agent determines that it needs:

- Current temperature.
- Mathematical calculation.

**Step 3: Select Weather Tool**

The agent selects the Weather API to retrieve the temperature.

Example response:

```text
Temperature in Delhi: 25°C
```

**Step 4: Select Calculator Tool**

The agent passes the retrieved temperature to the calculator.

```text
25 × 3 = 75
```

**Step 5: Generate Final Response**

```text
The current temperature in Delhi is 25°C.

After multiplying it by 3:

25 × 3 = 75.

Final Answer: 75
```

### Complete Agent Workflow

```text
             User Query
                  |
                  v
              AI Agent
                  |
                  v
          Understand the Task
                  |
                  v
           Select Weather Tool
                  |
                  v
              Weather API
                  |
                  v
             Temperature
                  |
                  v
           Select Calculator
                  |
                  v
           Calculation Tool
                  |
                  v
              Final Result
                  |
                  v
             User Response
```

## 7.4 What Makes an Agent Different?

A traditional chatbot generally responds to a user based on the information provided in the conversation and the model's learned knowledge.

An agent can decide to invoke tools and use their results to complete a task.

| Chatbot | AI Agent |
|---|---|
| Primarily generates responses | Can decide and execute actions |
| May not have external tool access | Can use external tools |
| Usually follows a conversational flow | Can follow multi-step workflows |
| Limited to available context and capabilities | Can retrieve external information through tools |

A chatbot can also have tool-calling capabilities. The important distinction is not simply whether the application is called a chatbot or agent, but whether it can select and coordinate actions to accomplish a goal.

## 7.5 Reasoning and Tool Selection

An agent needs to determine:

1. What does the user want?
2. What information is missing?
3. Which tool can provide that information?
4. What should happen after the tool returns its result?
5. Is another tool required?
6. When is the task complete?

This process is commonly described as an agent reasoning and action loop.

The lecture also introduces Chain of Thought as a concept associated with step-by-step problem solving.

An important distinction: an agent can use internal reasoning to select actions, but an application does not need to expose the model's private reasoning process to the user. We generally expose the final answer and appropriate action summaries.

## 7.6 Real-World Agent Applications

**1. Travel Booking Agent**

- Search for flights.
- Compare available options.
- Check hotel availability.
- Assist with reservations.

**2. Customer Support Agent**

- Retrieve customer details.
- Check order status.
- Create support tickets.
- Send notifications.

**3. Database Agent**

- Understand a user's question.
- Generate an appropriate database query.
- Execute an authorized query.
- Present the results.

**4. Research Agent**

- Search different sources.
- Retrieve relevant information.
- Summarize findings.
- Prepare a report.

**Important:** Real-world agents need permission controls, input validation, tool restrictions and safeguards before executing actions such as payments, bookings or database modifications.

---

# 8. How All Six Components Work Together

Now let's understand how the six components can be used together in a real-world application.

Suppose we want to build an AI-powered company assistant.

Employees can ask questions about company documents and perform certain actions.

### Component Responsibilities

| Component | Responsibility in Our Application |
|---|---|
| Models | Generate responses and embeddings |
| Prompts | Define instructions and response formats |
| Chains | Connect different processing steps |
| Indexes | Retrieve relevant company documents |
| Memory | Maintain conversation context |
| Agents | Select and execute external tools |

### Example Workflow

User:

```text
What is the leave policy of my company?
```

1. **Prompts:** Prepare instructions for the LLM.
2. **Models:** Process the question and generate embeddings where required.
3. **Indexes:** Retrieve relevant leave-policy information.
4. **Memory:** Include relevant previous conversation context.
5. **Chains:** Connect retrieval, prompt preparation and generation steps.
6. **Agents:** If required, invoke authorized tools to retrieve additional information or perform actions.

Final Response:

```text
According to the company leave policy,
employees receive 20 annual paid leaves.

You can also carry forward a maximum
of 5 unused leaves.
```

This is a conceptual example. Not every application requires all six components, and agents are not mandatory for a basic RAG chatbot.

---

# 9. Difference Between All Six Components

This comparison is especially important for interviews.

| Component | Main Question It Answers |
|---|---|
| Models | Which AI model performs the task? |
| Prompts | What instructions should the model follow? |
| Chains | How should different operations be connected? |
| Indexes | Where does external knowledge come from? |
| Memory | What previous information should be retained? |
| Agents | Which actions or tools should be used to complete the task? |

### Easy Way to Remember

Consider building a company AI assistant:

- Models = Brain.
- Prompts = Instructions.
- Chains = Workflow.
- Indexes = Knowledge source.
- Memory = Conversation history.
- Agents = Decision-making and action execution.

These are simplified analogies, but they help remember the responsibilities of each component.

---

# 10. Important Terminology

| Term | Meaning |
|---|---|
| LLM | Large Language Model |
| Model Interface | Standardized way to interact with different models |
| Embedding Model | Converts data into numerical vectors |
| Prompt Engineering | Designing effective instructions for LLMs |
| Prompt Template | Reusable prompt containing placeholders |
| Zero-Shot | Asking a model to perform a task without examples |
| One-Shot | Providing one example |
| Few-Shot | Providing a few examples |
| Chain | Connected sequence of operations |
| Sequential Chain | Operations executed one after another |
| Parallel Chain | Independent operations executed simultaneously |
| Conditional Chain | Operations selected based on conditions |
| Document Loader | Loads data from different sources |
| Text Splitter | Divides documents into smaller chunks |
| Vector Store | Stores and searches vector embeddings |
| Retriever | Retrieves relevant information |
| Memory | Maintains useful conversational context |
| Agent | Uses an LLM to select and execute actions |
| Tool | External function or service used by an agent |
| Stateless | Does not automatically retain previous request context |
| Orchestration | Coordination of multiple components and operations |

---

# 11. Interview Questions and Answers

## Models

**Q1. What are Models in LangChain?**

Models provide interfaces to interact with different AI models. They help developers integrate language models and embedding models into applications.

**Q2. What are the two major model categories discussed in LangChain?**

1. Language Models.
2. Embedding Models.

**Q3. What is the difference between Language Models and Embedding Models?**

Language models generate text-based responses, whereas embedding models convert input data into numerical vector representations.

**Q4. Why does LangChain provide model abstractions?**

Different model providers have different APIs and integration requirements. LangChain provides standardized interfaces to reduce provider-specific implementation code.

## Prompts

**Q5. What is a prompt?**

A prompt is an instruction or input provided to an LLM to guide its response.

**Q6. What is Prompt Engineering?**

Prompt Engineering is the process of designing and optimizing prompts to obtain more useful and relevant model outputs.

**Q7. What is a Prompt Template?**

A Prompt Template is a reusable structure containing placeholders that are dynamically replaced with actual values.

**Q8. What is Few-Shot Prompting?**

Few-Shot Prompting means providing a small number of examples to an LLM before asking it to perform a task.

**Q9. What is the difference between Zero-Shot, One-Shot and Few-Shot Prompting?**

- Zero-Shot: No examples.
- One-Shot: One example.
- Few-Shot: Multiple examples.

## Chains

**Q10. What are Chains in LangChain?**

Chains connect multiple operations into a workflow, allowing outputs from one operation to be passed to another.

**Q11. What are the three chain patterns discussed in the lecture?**

1. Sequential.
2. Parallel.
3. Conditional.

**Q12. What is a Sequential Chain?**

A Sequential Chain executes operations one after another, where one operation's output becomes the next operation's input.

**Q13. What is a Parallel Chain?**

A Parallel Chain executes independent operations simultaneously and can combine their outputs.

**Q14. What is a Conditional Chain?**

A Conditional Chain selects different execution paths based on conditions.

## Indexes

**Q15. Why do we need Indexes in LangChain?**

Indexes connect LLM applications with external knowledge sources such as PDFs, websites and databases.

**Q16. What are the four components of Indexes discussed in the lecture?**

1. Document Loaders.
2. Text Splitters.
3. Vector Stores.
4. Retrievers.

**Q17. What is a Document Loader?**

A Document Loader extracts or loads content from different data sources.

**Q18. What is a Text Splitter?**

A Text Splitter divides large documents into smaller chunks for efficient processing and retrieval.

**Q19. What is a Vector Store?**

A Vector Store stores vector embeddings and supports similarity-based retrieval.

**Q20. What is a Retriever?**

A Retriever fetches relevant information from a data source based on a user query.

**Q21. What is the difference between a Vector Store and a Retriever?**

A Vector Store manages vector storage and search, whereas a Retriever provides an interface for retrieving relevant information.

## Memory

**Q22. Why do we need Memory in LangChain?**

Memory helps applications retain relevant information from previous interactions and maintain conversational continuity.

**Q23. Why are LLM API calls called stateless?**

Basic LLM API calls do not automatically retain previous requests. Conversation history must be provided or managed separately.

**Q24. What are the four memory types discussed in the lecture?**

1. Conversation Buffer Memory.
2. Conversation Buffer Window Memory.
3. Conversation Summary Memory.
4. Custom Memory.

**Q25. What is the difference between Buffer Memory and Buffer Window Memory?**

Buffer Memory retains the complete conversation history, whereas Buffer Window Memory retains only a limited number of recent messages.

**Q26. What is Summary Memory?**

Summary Memory maintains a summarized version of the conversation instead of storing the complete conversation history in the prompt.

## Agents

**Q27. What is an AI Agent?**

An AI Agent is a system that uses an LLM to decide which actions are needed and can invoke external tools to accomplish a task.

**Q28. What are Tools in AI Agents?**

Tools are external functions or services that an agent can use to perform specific tasks, such as calculations, searches and API calls.

**Q29. What is the difference between a chatbot and an AI Agent?**

A basic chatbot primarily generates conversational responses, whereas an agent can select tools, execute actions and coordinate multiple steps to complete a task.

**Q30. Can an AI Agent access real-time information?**

Yes, if it has access to appropriate tools or APIs that provide real-time information.

**Q31. Give an example of an AI Agent.**

An agent can use a weather API to retrieve the current temperature and a calculator to perform mathematical operations.

---

# 12. Final Summary

This lecture introduced the six core components of LangChain and explained why each component is required when building LLM-powered applications.

### 1. Models

Models provide the interface to interact with different AI systems.

Two important categories are:

- Language Models: Generate text.
- Embedding Models: Generate numerical vectors.

### 2. Prompts

Prompts provide instructions to LLMs.

Important techniques:

- Dynamic Prompting.
- Role-Based Prompting.
- Few-Shot Prompting.

### 3. Chains

Chains connect different operations into workflows.

Three patterns:

- Sequential.
- Parallel.
- Conditional.

### 4. Indexes

Indexes connect LLMs with external knowledge sources.

Four important components:

- Document Loaders.
- Text Splitters.
- Vector Stores.
- Retrievers.

### 5. Memory

Memory helps maintain conversational context.

Types discussed:

- Buffer Memory.
- Buffer Window Memory.
- Summary Memory.
- Custom Memory.

### 6. Agents

Agents use LLMs to decide which tools to invoke and what actions to perform.

Examples:

- Calculator.
- Weather API.
- Search API.
- Database Tools.

### Most Important Learning

All six components solve different problems.

They are not six mandatory steps that every LangChain application must execute.

We combine them according to the requirements of our application.

---

# 13. References

- [CampusX - LangChain Components (YouTube)](https://www.youtube.com/watch?v=-xSJA8-o6Eg&list=PLKnIA16_RmvaTbihpo4MtzVm4XOQa0ER0&index=4)
- [Official LangChain Documentation](https://docs.langchain.com/)
- [LangChain Models](https://docs.langchain.com/oss/python/langchain/models)
- [LangChain Prompts](https://docs.langchain.com/oss/python/langchain/prompts)
- [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)

---

# Final Understanding

LangChain provides different components to solve different problems in LLM application development.

Models interact with AI systems, Prompts guide their responses, Chains connect operations, Indexes provide external knowledge, Memory maintains conversational context, and Agents use tools to accomplish tasks.

Understanding these six components gives us the foundation required to build more advanced Generative AI applications, including RAG systems and AI Agents.

**Remember: First understand what problem each component solves. Then learn its implementation.**