# Lecture 5: vLLM, Context Window & KV Cache
## How an AI Model Answers Multiple Users Efficiently

> **Lemon-language summary:** Gemma is the brain, GPU is the muscle, SageMaker gives the model a place to run, and vLLM is a smart engine that helps manage the work. The Context Window is the model's working space for one request. KV Cache is temporary memory that helps the model avoid repeating previous calculations.

In this lecture, we will understand:

1. What is vLLM?
2. Why was vLLM introduced?
3. What is an Inference Engine?
4. What is a Context Window?
5. What is KV Cache?
6. Context Window vs KV Cache.
7. Why does KV Cache consume GPU memory?
8. What is PagedAttention?
9. What is Continuous Batching?
10. SageMaker Endpoint vs vLLM.
11. How everything connects in our AI Tutor project.
12. How to deploy Gemma 4 31B using SageMaker and vLLM.

---

# 1. First, Understand the Main Components

Imagine you are running a restaurant.

| AI Project Component | Restaurant Example | Actual Responsibility |
|---|---|---|
| Gemma 4 | Chef | The AI model that generates answers |
| GPU | Kitchen equipment | Provides computing power |
| vLLM | Kitchen/order manager | Manages inference requests efficiently |
| SageMaker | Restaurant building | Provides AWS infrastructure to host the model |
| Backend | Waiter | Receives questions and calls the model API |
| S3 | Storage room | Stores model files and artifacts |
| ECR | Container storage | Stores Docker images |

Remember:

- Gemma is the actual brain.
- GPU provides computing power to the brain.
- vLLM helps the brain serve requests efficiently.
- SageMaker provides the infrastructure where everything runs.
- Backend communicates with the model.

**vLLM is not another AI model, and SageMaker is not the AI model either.**

---

# 2. What Exactly Is vLLM?

**vLLM is an open-source Inference and Serving Engine for Large Language Models (LLMs).**

Let's understand these words.

### What is Inference?

Inference means using an already-trained AI model to generate an answer.

For example:

- We have already downloaded Gemma 4.
- We have deployed it on AWS.
- A student asks: "What is photosynthesis?"
- Gemma processes the question and generates an answer.

This process is called inference.

### What is Serving?

Serving means making your AI model available to your application through an API.

For example:

Your React application sends a question to your Python backend.

Your backend calls the model endpoint.

The model generates an answer and sends it back.

This entire process is called model serving.

### What is an Inference Engine?

An inference engine is software that loads the model and manages the work required to generate answers.

It handles things such as:

- Processing incoming requests.
- Managing GPU memory.
- Generating tokens.
- Managing multiple requests.
- Returning generated responses.

**In Lemon Words:**

vLLM is software that helps run an LLM and manage incoming questions efficiently, especially when many users are asking questions simultaneously.

---

# 3. Why Did vLLM Become Useful?

Imagine we have deployed Gemma 4 31B on an AWS GPU.

Now our AI Tutor has 100 students.

All students start asking questions simultaneously.

For example:

- Student 1 asks a question.
- Student 2 asks a question.
- Student 3 asks a question.
- Student 4 asks a question.
- 100 students are sending requests.

Now the system needs to manage all these requests.

It needs to:

1. Receive questions from different users.
2. Schedule requests for processing.
3. Manage GPU memory.
4. Manage KV Cache for active requests.
5. Generate answers efficiently.
6. Return responses to users.

A basic or poorly configured serving system may perform these operations inefficiently.

Three important challenges are:

### Problem 1: GPU Memory Management

LLMs use GPU memory for:

- Model weights.
- KV Cache.
- Intermediate computations.
- Other runtime requirements.

When many users send requests, KV Cache can consume a significant amount of GPU memory.

Poor memory management can lead to wasted memory and fewer requests being served simultaneously.

### Problem 2: Managing Multiple Requests

When hundreds of users send requests simultaneously, the serving system must schedule them efficiently.

Poor request scheduling can increase waiting time and reduce GPU utilization.

### Problem 3: GPU Utilization

GPU hardware is expensive.

We want to use its computing capacity efficiently instead of leaving resources unused unnecessarily.

**This is where vLLM becomes useful.**

It provides specialized techniques for efficient LLM inference and serving.

Two important concepts are:

1. PagedAttention.
2. Continuous Batching.

---

# 4. What Is a Context Window?

**Context Window is the maximum amount of text, measured in tokens, that an AI model can consider in one request.**

Think of it as the model's working desk.

Imagine a student is studying on a desk.

The desk has limited space.

The student can place:

- Books.
- Notes.
- Previous questions.
- Current questions.
- Instructions.

But the desk has limited capacity.

Similarly, an AI model has a limited context window.

### Example

Suppose Gemma has a context window of 32,000 tokens.

That means the model can consider up to the configured context limit for one request.

A request may contain:

1. System instructions.
2. Previous conversation history.
3. Current user question.
4. RAG-retrieved information.
5. Generated response.

All these consume tokens from the available context budget.

### Example: AI Tutor

Suppose a student asks:

"What is photosynthesis?"

Your backend may send the following information to Gemma:

```text
System Instruction:
You are a helpful AI tutor. Explain concepts simply.

Conversation History:
Student: What is biology?
AI: Biology is the study of living organisms.

Current Question:
Student: What is photosynthesis?

RAG Context:
Photosynthesis is the process by which green plants
convert sunlight into chemical energy.
```

All this information becomes part of the model's input.

The model then generates its answer.

### What Happens When the Context Window Is Full?

The model cannot keep adding unlimited text to the same request.

Your application may need to:

- Remove older conversation messages.
- Summarize previous conversations.
- Retrieve only relevant information through RAG.
- Limit the amount of generated output.
- Keep the most important instructions and context.

### Important Point

The context window is a capacity limit.

It is NOT permanent storage for every conversation a user has ever had.

---

# 5. What Is KV Cache?

KV Cache stands for **Key-Value Cache**.

To understand it, first understand one thing.

An LLM generates answers one token at a time.

For example:

```text
Student Question:
What is photosynthesis?

AI Generation:
Photosynthesis
      |
      v
is
      |
      v
the
      |
      v
process
      |
      v
by
      |
      v
which
      |
      v
plants
```

During processing, the Transformer model calculates attention information called:

- Keys (K)
- Values (V)

These are generated by the attention layers of the model.

The KV Cache stores previously calculated keys and values.

Why?

Because when the model generates the next token, it does not need to calculate the same previous attention information again.

### Lemon Example: Remembering Your Calculations

Imagine you are solving a long mathematics problem.

You have already calculated:

```text
Step 1 = 10
Step 2 = 20
Step 3 = 30
```

Now you need to calculate Step 4.

Would you calculate Steps 1, 2 and 3 again?

No!

You will use your previous calculations and continue.

KV Cache works in a similar way.

It stores useful attention information from previously processed tokens so the model can continue generating the next token efficiently.

### Why Is KV Cache Important?

Without KV Cache, the model would need to repeatedly calculate attention information for previous tokens during generation.

KV Cache avoids much of this repeated work.

**In Lemon Words:**

KV Cache is temporary memory that stores previously calculated attention information so the model doesn't need to repeat the same work again and again while generating an answer.

---

# 6. Context Window vs KV Cache

This is one of the most important differences to understand.

Both are related to tokens, but they are NOT the same thing.

| Context Window | KV Cache |
|---|---|
| Defines the maximum token context available for a request | Stores attention keys and values for processed tokens |
| Think of it as the size of a working desk | Think of it as notes from previous calculations |
| Includes input and generated output within the context budget | Helps avoid recalculating previous attention information |
| Represents a capacity limit | Represents a memory structure |
| Does not itself mean text is permanently stored | Uses memory during inference |

### Simple Example

Suppose your model has a context window of 32,000 tokens.

A student sends a long question.

The model processes the input tokens.

During processing, KV Cache entries are created.

Now the model starts generating an answer.

What happens?

1. The model uses the existing KV Cache for previously processed tokens.
2. It generates the next token.
3. It calculates and stores new KV Cache information.
4. It generates another token.
5. This process continues until the answer is complete.

Remember:

**Context Window = How much token context can fit.**

**KV Cache = Stored attention information that helps process that context efficiently.**

### Does a Bigger Context Window Require More KV Cache?

Generally, yes.

Longer sequences usually require more KV Cache memory, assuming the model architecture and other settings remain the same.

More simultaneous conversations can also increase KV Cache memory requirements.

The actual memory requirement depends on:

- Number of model layers.
- Attention heads.
- Sequence length.
- KV Cache data type.
- Model architecture.
- Number of simultaneous requests.

---

# 7. Why Does KV Cache Consume GPU Memory?

Imagine your AI Tutor has 100 students.

All 100 students are chatting with Gemma simultaneously.

Each active request may need its own KV Cache.

For example:

| Student | Conversation Length | KV Cache Requirement |
|---|---|---|
| Student A | Short | Lower |
| Student B | Medium | Medium |
| Student C | Long | Higher |
| Student D | Very Long | Higher |

As conversations become longer, their KV Cache requirements generally increase.

Now imagine hundreds of students.

The model weights already occupy GPU memory.

KV Cache also needs GPU memory.

Other computations need memory too.

This creates a challenge.

**How can we manage GPU memory efficiently so that more requests can be served?**

This is one of the problems vLLM is designed to address.

---

# 8. What Is PagedAttention?

PagedAttention is one of the important techniques introduced by vLLM.

Let's understand it with a warehouse example.

Imagine you have a warehouse.

You need to store items for 100 customers.

### Traditional Memory Management

Suppose you reserve one huge storage area for every customer.

But customers may not use the entire reserved area.

Some storage space remains unused.

This can waste memory.

### PagedAttention Approach

Now imagine dividing the warehouse into smaller storage boxes.

Instead of reserving one huge area:

- Give customers smaller boxes.
- Allocate additional boxes when needed.
- Manage the boxes more flexibly.

PagedAttention manages KV Cache in smaller blocks rather than requiring one large continuous memory area for each sequence.

### Lemon Words

Instead of reserving one huge cupboard for every student, manage their notes in smaller boxes and allocate boxes as needed.

This helps vLLM manage GPU memory more efficiently.

### Important Points

- PagedAttention does not make GPU memory unlimited.
- It does not increase the model's context window.
- It does not eliminate GPU memory requirements.
- It is a memory-management technique.

---

# 9. What Is Continuous Batching?

Imagine 10 students are using your AI Tutor.

Requests arrive at different times.

```text
Student A sends a question.
Student B sends a question.
Student C sends a question.

Student A finishes generating an answer.

Student D sends a new question.

Student B is still generating an answer.
Student C is still generating an answer.
```

A rigid batching system may need to wait for an entire batch to finish before creating another batch.

But continuous batching works differently.

It dynamically manages the requests.

- Completed requests leave the active batch.
- New requests can join.
- Other requests continue generating answers.

### Lemon Example: A Bus

Imagine a bus travelling on a route.

- Some passengers get off at their destination.
- New passengers get on.
- Other passengers continue travelling.

The bus doesn't need to wait until everyone reaches the final destination.

Continuous batching works similarly with inference requests.

### Why Is It Useful?

It can improve:

- GPU utilization.
- Request throughput.
- Overall serving efficiency.

Remember:

**Throughput** means how much work the system completes in a given time.

**Latency** means how long an individual user waits for a response.

Higher throughput does not automatically mean every user's response will have lower latency.

---

# 10. SageMaker Endpoint vs vLLM

This is a very common confusion.

**SageMaker Endpoint and vLLM are NOT competitors. They perform different jobs.**

### SageMaker Endpoint

SageMaker Endpoint provides a managed hosting interface for your deployed model.

It receives inference requests from your application.

### vLLM

vLLM is an inference engine that can run inside your model-serving container.

It manages model inference and helps handle requests efficiently.

### Gemma

Gemma is the actual AI model that generates responses.

### Option A: SageMaker Without vLLM

```text
AI Tutor Backend
       |
       v
SageMaker Endpoint
       |
       v
Model Serving Container
       |
       v
Gemma Model on GPU
       |
       v
Generated Answer
```

In this architecture, you use another compatible serving implementation or your own inference code.

### Option B: SageMaker With vLLM

```text
AI Tutor Backend
       |
       v
SageMaker Endpoint
       |
       v
Container Running vLLM
       |
       v
Gemma Model on GPU
       |
       v
Generated Answer
```

In this architecture:

- SageMaker hosts the endpoint.
- The container runs vLLM.
- vLLM serves Gemma.
- Gemma generates the answer.

### Important Point

SageMaker does not automatically mean that vLLM is being used.

You must select or configure a serving implementation.

---

# 11. Complete AI Tutor Architecture

Now let's connect everything.

```text
                 STUDENT
                    |
                    v
              REACT FRONTEND
                    |
                    v
              PYTHON BACKEND
                    |
                    |
          Prepare User's Request
                    |
          System Instructions
          Conversation History
          RAG Retrieved Context
                    |
                    v
            SAGEMAKER ENDPOINT
                    |
                    v
               vLLM ENGINE
                    |
          ---------------------
          |                   |
          v                   v
     PagedAttention     Continuous Batching
          |                   |
          |                   |
          ---------------------
                    |
                    v
             GEMMA 4 31B
                    |
                    v
                  GPU
                    |
                    v
             GENERATED ANSWER
                    |
                    v
              PYTHON BACKEND
                    |
                    v
              REACT FRONTEND
                    |
                    v
                 STUDENT
```

### What Happens Internally?

1. Student asks a question.
2. React frontend sends it to the backend.
3. Backend prepares the prompt.
4. Backend calls the SageMaker endpoint.
5. SageMaker sends the request to the serving container.
6. vLLM manages the inference request.
7. vLLM manages KV Cache and request scheduling.
8. Gemma generates the answer using the GPU.
9. The answer returns to the backend.
10. Backend sends the answer to the frontend.

Your backend is still important.

It handles:

- Authentication.
- User permissions.
- Chat history.
- RAG orchestration.
- Application business logic.
- API communication.

vLLM focuses on model inference and serving.

---

# 12. What Does Each Technology Do?

| Technology | Responsibility |
|---|---|
| Gemma 4 | Actual AI model |
| Qwen | Another AI model family |
| Llama | Another AI model family |
| vLLM | Inference and serving engine |
| SageMaker | AWS model hosting platform |
| GPU | Computing hardware |
| Docker | Packages serving software |
| ECR | Stores Docker images |
| S3 | Stores model files |
| Backend | Application logic and API calls |
| Context Window | Maximum token context available for a request |
| KV Cache | Stores attention keys and values |
| PagedAttention | Manages KV Cache memory in blocks |
| Continuous Batching | Dynamically manages inference requests |
| RAG | Retrieves external information and supplies it to the model |

---

# 13. How Can We Deploy Gemma 4 31B Using SageMaker and vLLM?

For our AI Tutor project, one possible architecture to evaluate is:

**Custom SageMaker Deployment + vLLM + Quantized Gemma 4 31B**

Let's understand the deployment flow.

### Step 1: Choose the Model

Obtain the intended Gemma 4 31B model from Hugging Face or another supported source.

### Step 2: Choose Quantization

Select a suitable model precision or quantization format.

For example:

- BF16.
- INT8.
- W4A16.

Quantization can reduce model memory requirements.

However, quantization may affect model quality and performance.

### Step 3: Store Model Files in S3

Upload the model artifacts to Amazon S3.

Example:

```text
s3://my-ai-tutor-bucket/models/gemma-4-31b/
```

### Step 4: Prepare Docker Container

Create or select a compatible Docker container containing:

- vLLM.
- Required Python packages.
- Model-serving dependencies.
- Necessary configuration.

### Step 5: Push Docker Image to ECR

Upload the Docker image to Amazon Elastic Container Registry.

ECR stores the container image.

### Step 6: Configure SageMaker

Create the SageMaker model configuration.

Configure:

- Container image from ECR.
- Model artifacts from S3.
- IAM execution role.
- GPU instance type.
- Environment variables.

### Step 7: Create SageMaker Endpoint

Deploy the model using a suitable GPU instance.

### Step 8: Connect Backend

Your backend calls the SageMaker endpoint.

Your application can now send student questions to Gemma.

### Step 9: Test the Deployment

Test:

- Response quality.
- Response latency.
- Concurrent requests.
- GPU utilization.
- GPU memory usage.
- KV Cache usage.
- Throughput.
- Deployment cost.

### Important Compatibility Check

Do not assume every model format works with every vLLM version or GPU.

Before deployment, verify:

1. The exact Gemma 4 architecture is supported.
2. The exact quantization format, such as W4A16, is supported.
3. Your selected GPU architecture is compatible.
4. GPU memory is sufficient.
5. Tokenizer and required model code are supported.
6. Your SageMaker container is compatible with the model and GPU.

A model being available on Hugging Face does not automatically mean it can run with every vLLM container.

---

# 14. Does vLLM Train or Fine-Tune Gemma?

No.

**vLLM is primarily an inference and serving engine, not a training or fine-tuning framework.**

Let's understand the differences.

| Activity | Meaning |
|---|---|
| Pre-training | Teaching a model general patterns using large datasets |
| Fine-tuning | Further training a model for a specific task |
| Quantization | Reducing numerical precision to lower resource requirements |
| Inference | Using a trained model to generate answers |
| Serving | Making inference available through an API |

For our AI Tutor:

We can first focus on:

1. Selecting Gemma.
2. Quantizing it if needed.
3. Deploying it.
4. Connecting the backend.
5. Testing inference.

Fine-tuning can be a separate later stage.

Quantization and fine-tuning are different operations.

---

# 15. Important Things to Remember

1. vLLM is an inference engine, not an AI model.
2. Gemma is the actual model.
3. GPU provides computing power.
4. SageMaker provides hosting infrastructure.
5. A SageMaker endpoint does not automatically mean vLLM is being used.
6. vLLM can help manage multiple requests efficiently.
7. PagedAttention manages KV Cache in blocks.
8. Continuous batching dynamically manages incoming requests.
9. Context Window defines the token capacity for a request.
10. KV Cache stores attention keys and values for processed tokens.
11. Context Window and KV Cache are related but different.
12. KV Cache consumes memory, usually GPU memory during inference.
13. KV Cache is not permanent conversation-history storage.
14. vLLM does not make GPU memory unlimited.
15. vLLM does not automatically fine-tune or quantize a model.
16. Model, quantization, GPU and vLLM compatibility must be checked before deployment.

---

# 16. Quick Revision Questions

Try answering these questions without looking at the lecture.

1. What is vLLM?
2. Is vLLM an AI model?
3. What is the difference between inference and fine-tuning?
4. Why did vLLM become useful?
5. What is an inference engine?
6. What is a context window?
7. What happens when the context window becomes full?
8. What is KV Cache?
9. What are Keys and Values in Transformer attention?
10. Why does KV Cache help during token generation?
11. What is the difference between Context Window and KV Cache?
12. Why does a longer conversation generally need more KV Cache memory?
13. Why is KV Cache important when multiple students use the application?
14. What is PagedAttention?
15. How does PagedAttention help manage GPU memory?
16. What is Continuous Batching?
17. What is the difference between throughput and latency?
18. What is the difference between SageMaker Endpoint and vLLM?
19. Can SageMaker run a model without vLLM?
20. Does vLLM train or fine-tune Gemma?
21. Where do S3 and ECR fit in the deployment architecture?
22. Why must we check quantization compatibility before deployment?

---

# 17. One-Minute Recap

Remember this simple explanation:

| Component | Lemon Explanation |
|---|---|
| Gemma | The brain |
| GPU | The muscle |
| SageMaker | The place where the brain runs |
| vLLM | The engine that manages model serving |
| Context Window | The available working space for tokens |
| KV Cache | Temporary notes of previous attention calculations |
| PagedAttention | Organizes KV Cache into smaller blocks |
| Continuous Batching | Manages incoming requests dynamically |
| Backend | The waiter who communicates with the model |

### Final Understanding

**Gemma is the brain. GPU is the muscle. SageMaker provides the place to run the model. vLLM manages model serving efficiently. The Context Window is the available token workspace. KV Cache stores previously calculated attention information so the model can generate the next tokens without repeating all previous attention calculations.**

---

# 18. Further Reading

1. [Official vLLM Documentation](https://docs.vllm.ai/)
2. [PagedAttention Research Paper](https://arxiv.org/abs/2309.06180)
3. [Amazon SageMaker Documentation](https://docs.aws.amazon.com/sagemaker/)
4. [Google Gemma Documentation](https://ai.google.dev/gemma)

---

**End of Lecture 5**