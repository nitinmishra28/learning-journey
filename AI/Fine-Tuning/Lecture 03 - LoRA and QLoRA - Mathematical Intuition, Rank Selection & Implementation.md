# Lecture 03 - LoRA and QLoRA: Mathematical Intuition, Rank Selection & Implementation

## 🎯 1. Lecture Overview & Purpose

### Goal

The goal of this lecture is to understand the mathematical intuition behind:

1. LoRA (Low-Rank Adaptation)
2. Matrix Decomposition
3. Rank Selection
4. Trainable Parameters
5. QLoRA (Quantized LoRA)
6. Quantization and Dequantization
7. LoRA and Quantization Configuration using Python

We will understand these concepts using simple examples instead of directly jumping into complex mathematics.

### Why Do We Need to Understand LoRA and QLoRA?

Modern Large Language Models (LLMs) contain billions of parameters.

For example:

- Llama 2 7B contains approximately 7 billion parameters.
- Llama 2 70B contains approximately 70 billion parameters.
- GPT-style large models can contain hundreds of billions of parameters.

If we want to customize these models using our own data, updating every parameter can require enormous GPU memory and computational resources.

LoRA and QLoRA help us fine-tune these models more efficiently.

**Important:** LoRA and QLoRA are parameter-efficient fine-tuning techniques (PEFT). They reduce the number of trainable parameters and the resources required for fine-tuning.

---

# 2. Understanding Base Models and Pre-trained Models

## 2.1 What Is a Base Model?

A base model is a model that has already been trained on a large amount of data.

Examples include:

- GPT models
- Llama 2
- Gemini
- Other Transformer-based language models

During pre-training, the model learns patterns from large collections of text, such as:

- Books
- Websites
- Articles
- Documentation
- Other text datasets

The model learns relationships between words and predicts the next token based on the previous context.

### Example

Suppose the input is:

```text
India is the capital of
```

The model tries to predict the next token.

Possible prediction:

```text
India is the capital of New Delhi
```

The model learns these patterns by repeatedly predicting tokens during training.

**Note:** LLMs generally work with tokens, not complete words. A token can be a complete word, part of a word, punctuation, or another text unit.

Also, the number of tokens used during training is not the same thing as the number of model parameters.

- Tokens represent the input/output units of text.
- Parameters represent the learned numerical values inside the model.

## 2.2 What Is Fine-Tuning?

Fine-tuning means taking an already trained model and training it further on a specific dataset to improve its behavior for a particular requirement.

### Example

Suppose we have a pre-trained LLM that understands general language.

Now we want to build a chatbot for a finance company.

We can provide finance-related training data so that the model becomes more suitable for finance-related tasks.

```text
Pre-trained Model
        |
        v
Custom Training Dataset
        |
        v
Fine-Tuning
        |
        v
Customized Model
```

## 2.3 Three Approaches to Fine-Tuning

### 1. Full Parameter Fine-Tuning

In full parameter fine-tuning, we update all the trainable parameters of the pre-trained model.

Suppose our model contains 7 billion parameters.

During full fine-tuning, we update all 7 billion parameters.

```text
Pre-trained Model
        |
        v
Update All Model Parameters
        |
        v
Fine-Tuned Model
```

**Example use cases:**

- Building a highly customized conversational model.
- Adapting a model to a large specialized dataset.
- Changing model behavior across many capabilities.

**Problem:**

Updating billions of parameters requires significant:

- GPU VRAM
- RAM
- Computing power
- Training time
- Storage

It can also make experimentation and deployment expensive.

### 2. Domain-Specific Fine-Tuning

Domain-specific fine-tuning means adapting a model to a particular industry or domain.

Examples:

| Domain | Example Application |
|---|---|
| Finance | Finance-related chatbot |
| Healthcare | Medical document assistant |
| Retail | Retail sales assistant |
| Sales | Sales analysis assistant |
| Legal | Legal document assistant |

**Example:**

A general LLM may understand normal conversations, but we want it to understand finance-related terminology and answer finance-related questions more effectively.

We fine-tune it using suitable finance-related data.

### 3. Specific-Task Fine-Tuning

Specific-task fine-tuning focuses on improving a model for a particular task.

Examples:

- Question Answering (Q&A)
- Document Question Answering
- Text-to-SQL
- Text Classification
- Summarization

**Example:**

Suppose we want to build a Text-to-SQL application.

User asks:

```text
Show total sales for each customer.
```

The model generates:

```sql
SELECT customer_id, SUM(sales)
FROM orders
GROUP BY customer_id;
```

We can fine-tune a model using examples of natural-language questions and their corresponding SQL queries.

### Difference Between the Three Approaches

| Approach | Main Purpose | What Gets Customized? |
|---|---|---|
| Full Parameter Fine-Tuning | Broad model adaptation | All model parameters |
| Domain-Specific Fine-Tuning | Industry-specific knowledge and behavior | Model behavior for a domain |
| Specific-Task Fine-Tuning | Particular task | Model behavior for a task |

**Important:** These approaches describe different fine-tuning objectives. Full parameter fine-tuning describes how parameters are updated, whereas domain-specific and task-specific describe what we want the model to learn. Domain-specific or task-specific fine-tuning can also be performed using LoRA.

---

# 3. Problems with Full Parameter Fine-Tuning

Let's understand why updating all parameters becomes difficult.

Suppose we have a model with 175 billion parameters.

That means:

$$
175B = 175,000,000,000
$$

If we update every parameter, we need to manage an enormous number of numerical values.

During training, memory is needed for more than just model weights.

It may also be needed for:

1. Model weights
2. Gradients
3. Optimizer states
4. Activations
5. Other training-related data

For example, Adam optimizer maintains additional states for model parameters.

Therefore, training memory can be significantly larger than the memory required just to store the model weights.

### Why Is This a Problem?

**1. GPU VRAM limitation**

A large model may not fit into the available GPU memory.

**2. Training cost**

Large models require powerful GPUs and longer training time.

**3. Deployment cost**

We need sufficient resources to load and run the model.

**4. Experimentation difficulty**

Trying different datasets and configurations becomes expensive.

### Solution: Parameter-Efficient Fine-Tuning

Instead of updating every parameter, we try to update only a small number of additional parameters.

This is where LoRA comes into the picture.

---

# 4. Understanding LoRA (Low-Rank Adaptation)

## 4.1 What Is LoRA?

LoRA stands for **Low-Rank Adaptation**.

It is a parameter-efficient fine-tuning technique used to customize large pre-trained models.

The main idea is:

**Instead of updating the original pre-trained weights, LoRA freezes them and learns a smaller set of additional parameters.**

Let's understand this step by step.

### Normal Fine-Tuning

Suppose a model contains a weight matrix:

$$
W_0
$$

During normal full fine-tuning, the model updates the original weights.

```text
Original Weights
       |
       v
Training
       |
       v
Updated Weights
```

### LoRA Fine-Tuning

In LoRA:

1. We keep the original weights fixed.
2. We create two smaller trainable matrices.
3. We train these smaller matrices.
4. Their multiplication represents the weight update.
5. We combine the learned update with the original weights when needed.

```text
             Original Weights (W0)
                      |
                 Frozen Weights
                      |
                      |
                      +------------------+
                                         |
Input ---------------------------------> Model
                                         |
                      +------------------+
                      |
              LoRA Matrices (A and B)
                      |
                Trainable Parameters
                      |
                      v
               Weight Update (BA)
```

The original model weights are not updated during LoRA training.

Only the LoRA parameters are trained.

## 4.2 Research Paper Equation

The main LoRA equation is:

$$
W = W_0 + \Delta W
$$

Where:

- $W_0$ = Original pre-trained weight matrix.
- $\Delta W$ = Learned weight update.
- $W$ = Final effective weight matrix.

LoRA represents the weight update using two smaller matrices:

$$
\Delta W = BA
$$

Therefore:

$$
\boxed{W = W_0 + BA}
$$

Here:

- $A$ = First trainable matrix.
- $B$ = Second trainable matrix.
- $BA$ = Approximation of the weight update.

**Easy understanding:**

Imagine the original model has learned something already.

We do not want to change everything it has learned.

We only want to teach it some additional behavior.

LoRA learns these additional changes separately and adds them to the original model's weights.

---

# 5. Understanding Matrix Decomposition

Before understanding rank, we need to understand matrix decomposition.

## 5.1 What Is a Matrix?

A matrix is simply a collection of numbers arranged in rows and columns.

Example:

$$
W =
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
$$

This matrix contains:

- 3 rows
- 3 columns
- 9 numerical values

Therefore:

$$
3 \times 3 = 9 \text{ parameters}
$$

## 5.2 Why Do We Need Matrix Decomposition?

Suppose we want to learn changes to a $3 \times 3$ matrix.

If we directly store the entire update matrix:

$$
\Delta W =
\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}
$$

We need 9 trainable values.

For a very large model, storing full-sized update matrices can still require a lot of memory.

LoRA solves this by representing the update using two smaller matrices.

Instead of directly learning all 9 values, we learn two smaller matrices.

This is called low-rank decomposition.

## 5.3 Understanding Rank

Rank determines the size and capacity of the LoRA matrices.

For a weight matrix having dimensions:

$$
W \in \mathbb{R}^{m \times n}
$$

LoRA creates two matrices:

$$
B \in \mathbb{R}^{m \times r}
$$

$$
A \in \mathbb{R}^{r \times n}
$$

Here:

- $m$ = Number of rows.
- $n$ = Number of columns.
- $r$ = Rank.

When we multiply them:

$$
BA \in \mathbb{R}^{m \times n}
$$

The result has the same dimensions as the original weight matrix.

### Important Formula

Number of trainable parameters in LoRA:

$$
\boxed{P = mr + rn}
$$

Or:

$$
\boxed{P = r(m+n)}
$$

This is the number of parameters stored in matrices A and B.

---

# 6. Worked Example: 3 × 3 Matrix with Rank = 1

Let's understand the most important example from this lecture.

Suppose the original update matrix has dimensions:

$$
3 \times 3
$$

Without decomposition, we need:

$$
3 \times 3 = 9 \text{ parameters}
$$

Now apply LoRA with rank:

$$
r = 1
$$

### Step 1: Create Matrix B

Dimensions:

$$
B = 3 \times 1
$$

Example:

$$
B =
\begin{bmatrix}
1 \\
2 \\
3
\end{bmatrix}
$$

Number of parameters:

$$
3 \times 1 = 3
$$

### Step 2: Create Matrix A

Dimensions:

$$
A = 1 \times 3
$$

Example:

$$
A =
\begin{bmatrix}
4 & 5 & 6
\end{bmatrix}
$$

Number of parameters:

$$
1 \times 3 = 3
$$

### Step 3: Multiply B and A

$$
BA =
\begin{bmatrix}
1 \\
2 \\
3
\end{bmatrix}
\begin{bmatrix}
4 & 5 & 6
\end{bmatrix}
$$

Multiplication:

$$
BA =
\begin{bmatrix}
4 & 5 & 6 \\
8 & 10 & 12 \\
12 & 15 & 18
\end{bmatrix}
$$

Notice that the output matrix has dimensions:

$$
3 \times 3
$$

So, we have reconstructed a matrix of the required dimensions using two smaller matrices.

### Step 4: Compare Parameters

Without LoRA:

$$
3 \times 3 = 9
$$

With LoRA:

$$
(3 \times 1) + (1 \times 3)
$$

$$
= 3 + 3 = 6
$$

| Method | Trainable Parameters |
|---|---:|
| Full update matrix | 9 |
| LoRA with rank 1 | 6 |

We reduced the number of trainable parameters from 9 to 6.

### Important Mathematical Clarification

The multiplication of two smaller matrices does not guarantee that we can reproduce every possible $3 \times 3$ matrix.

With rank 1, the resulting matrix has rank at most 1.

Therefore, it can represent only a restricted type of matrix.

In LoRA, we learn a low-rank approximation of the required weight update.

This is the reason LoRA is called Low-Rank Adaptation.

**Remember:**

- The output dimensions are the same as the original matrix.
- The number of trainable parameters is smaller.
- The learned update is constrained by the selected rank.
- A higher rank provides more capacity to represent complex updates.

---

# 7. How Does LoRA Reduce Trainable Parameters?

Let's compare the number of parameters.

Suppose:

$$
W \in \mathbb{R}^{3 \times 3}
$$

For a general matrix, we need:

$$
9 \text{ parameters}
$$

With rank 1:

$$
P = r(m+n)
$$

$$
P = 1(3+3)
$$

$$
P = 6
$$

With rank 2:

$$
P = 2(3+3)
$$

$$
P = 12
$$

With rank 3:

$$
P = 3(3+3)
$$

$$
P = 18
$$

| Rank | Matrix A | Matrix B | Total Parameters |
|---|---|---|---:|
| 1 | 1 × 3 | 3 × 1 | 6 |
| 2 | 2 × 3 | 3 × 2 | 12 |
| 3 | 3 × 3 | 3 × 3 | 18 |

Notice that increasing rank increases the number of trainable parameters.

For a $3 \times 3$ matrix, rank 3 uses more parameters than directly storing the full update matrix.

However, in large Transformer matrices, small ranks can provide substantial parameter savings.

---

# 8. Earlier Parameter-Efficient Techniques

Before LoRA, researchers explored other ways to fine-tune large language models efficiently.

Some techniques mentioned in the lecture are:

## 8.1 Prefix Embedding

Prefix embedding adds trainable embeddings to the input sequence.

Instead of changing all model weights, we learn additional embeddings that guide the model's behavior.

## 8.2 Prefix Layer / Prefix Tuning

Prefix tuning introduces trainable prefix information into the Transformer layers.

The original model parameters remain frozen while the prefix parameters are learned.

## 8.3 Adapter

Adapters add small trainable neural network modules inside Transformer layers.

The original model weights are frozen, and only the adapter parameters are trained.

### Why Was LoRA Useful?

LoRA provides a way to learn weight updates using low-rank matrices.

This can be efficient in terms of:

- Trainable parameter count
- Optimizer memory
- Storage of fine-tuning parameters

The lecture mentions an example of approximately 7.1 million trainable parameters for an adapter configuration at rank 1 on a 175B model.

This is a lecture-specific comparison, not a universal parameter count for every adapter implementation. Adapter parameter counts depend on the architecture and configuration.

---

# 9. Applying LoRA to Transformer Attention Layers

Now let's understand where LoRA is applied in a Transformer.

## 9.1 What Are Q, K and V?

In Transformer architecture, attention uses three important components:

1. Query (Q)
2. Key (K)
3. Value (V)

These are generated using learned weight matrices.

Simplified:

$$
Q = XW_Q
$$

$$
K = XW_K
$$

$$
V = XW_V
$$

Where:

- $X$ = Input representation.
- $W_Q$ = Query weight matrix.
- $W_K$ = Key weight matrix.
- $W_V$ = Value weight matrix.

These matrices help the Transformer determine which parts of the input are important.

## 9.2 How Does LoRA Work on Q, K and V?

Instead of updating the original attention weight matrices, LoRA introduces trainable low-rank updates.

For Query:

$$
W_Q = W_{Q0} + B_QA_Q
$$

For Key:

$$
W_K = W_{K0} + B_KA_K
$$

For Value:

$$
W_V = W_{V0} + B_VA_V
$$

The original matrices remain frozen.

The LoRA matrices are trained.

**Important:** LoRA can be applied to different Transformer modules, not only Q, K and V. The selected target modules depend on the model architecture and fine-tuning objective.

---

# 10. Trainable Parameters Across Different Model Sizes

The lecture provides the following rank-1 comparison:

| Model Size | Trainable Parameters (Rank = 1) | Purpose |
|---|---:|---|
| 7B | 167K | Learn low-rank updates |
| 13B | 228K | Learn low-rank updates |
| 70B | 529K | Learn low-rank updates |
| 180B | 849K | Learn low-rank updates |

The idea is that the number of LoRA parameters can be much smaller than the total number of parameters in the original model.

For example:

A 70B model contains approximately:

$$
70,000,000,000 \text{ parameters}
$$

The lecture's rank-1 example uses:

$$
529,000 \text{ trainable parameters}
$$

This is a very small fraction of the original model.

**Important clarification:** These figures are architecture- and configuration-dependent lecture examples. They are not universal LoRA parameter counts. Actual counts depend on the dimensions of the selected target modules and the number of Transformer layers.

## 10.1 Rank 8 and Rank 64 Example

The lecture also discusses a 175B model and gives approximate trainable parameter counts for different ranks.

| Rank | Approximate Trainable Parameters |
|---|---:|
| 8 | 4.7M |
| 16 | 9.4M |
| 64 | 37.7M |

Notice that increasing rank increases the number of trainable parameters.

However, even millions of trainable parameters can be much smaller than a model containing hundreds of billions of parameters.

The exact values depend on the model architecture and which matrices receive LoRA adapters.

---

# 11. Understanding Rank Selection

This is one of the most important interview questions.

## 11.1 What Is Rank in LoRA?

Rank determines the dimensions of the two smaller matrices A and B.

Remember:

$$
A \in \mathbb{R}^{r \times n}
$$

$$
B \in \mathbb{R}^{m \times r}
$$

The number of trainable parameters is:

$$
P = r(m+n)
$$

Therefore:

**Higher rank = More trainable parameters = More learning capacity.**

**Lower rank = Fewer trainable parameters = Less learning capacity.**

## 11.2 Common Rank Values

Some commonly used rank values are:

- 1
- 2
- 4
- 8
- 16
- 32
- 64

The lecture highlights rank 8 as a successful configuration in the original LoRA research.

However, rank 8 is not always the best choice for every model or task.

## 11.3 When Should We Use a Lower Rank?

A lower rank may be suitable when:

- The task is relatively simple.
- The dataset is small.
- We want fewer trainable parameters.
- GPU memory is limited.
- The model already understands most of the required knowledge.

Example:

We have a model that already understands English and want to adapt its response format for a simple customer support application.

A lower rank may be a reasonable starting point.

## 11.4 When Should We Use a Higher Rank?

A higher rank may be useful when:

- The task requires more complex behavior.
- The model needs to learn substantial new patterns.
- The dataset contains complex domain-specific examples.
- A lower rank does not provide sufficient adaptation.

Example:

We want to adapt a general model for a complex legal document analysis task.

A higher rank may provide additional learning capacity.

However, a higher rank does not automatically guarantee better performance.

It may also:

- Increase GPU memory usage.
- Increase training time.
- Increase the risk of overfitting.
- Provide little improvement if the task does not need additional capacity.

## 11.5 How Should We Select Rank in Practice?

A practical approach:

1. Start with a small or moderate rank, such as 8.
2. Train the model.
3. Evaluate it on validation data.
4. Check whether the model is underfitting.
5. Increase rank if additional capacity improves validation performance.
6. Compare training cost and performance.

### Interview Answer

**Question: How do you choose the rank in LoRA?**

Answer:

Rank controls the capacity of the low-rank weight update. A higher rank provides more trainable parameters and can represent more complex updates, but it also increases memory and computation requirements. I would start with a reasonable value such as 8 and experiment with different ranks using validation performance rather than assuming that a higher rank is always better.

---

# 12. Understanding QLoRA

## 12.1 What Is QLoRA?

QLoRA stands for **Quantized Low-Rank Adaptation**.

It combines two techniques:

1. Quantization
2. LoRA

The main objective is to reduce the memory required for fine-tuning large language models even further.

Remember:

- LoRA reduces the number of trainable parameters.
- QLoRA additionally reduces the memory required to store the frozen base model.

## 12.2 Why Do We Need QLoRA?

Suppose we have a large pre-trained model.

Even if we use LoRA, the original model still needs to be loaded into GPU memory or other available compute memory.

For example, suppose the original model weights are stored in FP16.

Each parameter requires:

$$
16 \text{ bits} = 2 \text{ bytes}
$$

For a model with 7 billion parameters:

$$
7B \times 2 = 14 \text{ GB}
$$

This is only the approximate memory required for the weights. Actual memory usage can be higher because of activations, temporary computation, and other overhead.

What if we reduce the base model's weight precision from 16-bit to 4-bit?

Then the theoretical storage requirement becomes approximately one-fourth.

This is where QLoRA helps.

## 12.3 How Does QLoRA Work?

QLoRA uses a quantized base model and trains LoRA adapters on top of it.

Simplified workflow:

```text
Pre-trained Model
        |
        v
Quantize Base Model
     FP16 to 4-bit
        |
        v
Load Quantized Model
        |
        v
Attach LoRA Adapters
        |
        v
Train LoRA Parameters
        |
        v
Fine-Tuned Model
```

The important point is:

**The quantized base model is kept frozen. The LoRA adapter parameters are trained.**

## 12.4 FP16 vs 4-bit Memory Comparison

Let's compare the storage requirements.

Suppose a model contains 7 billion parameters.

### FP16

Each parameter requires:

$$
16 \text{ bits} = 2 \text{ bytes}
$$

Therefore:

$$
7B \times 2 = 14 \text{ GB}
$$

### 4-bit

Each parameter requires:

$$
4 \text{ bits} = 0.5 \text{ bytes}
$$

Therefore:

$$
7B \times 0.5 = 3.5 \text{ GB}
$$

| Precision | Bytes per Parameter | Approximate Weight Memory for 7B |
|---|---:|---:|
| FP16 | 2 bytes | 14 GB |
| 4-bit | 0.5 bytes | 3.5 GB |

This is a theoretical comparison.

Actual QLoRA memory usage is higher because quantization metadata, adapters, activations, temporary buffers, and other overhead also consume memory.

## 12.5 Quantization and Dequantization in QLoRA

QLoRA uses quantized model weights to save memory.

However, model computations still need to be performed using supported computation formats.

The simplified process is:

```text
4-bit Stored Weights
        |
        v
Dequantization / Computation Handling
        |
        v
Forward and Backward Computation
        |
        v
Update LoRA Parameters
```

A useful distinction:

- The frozen base weights remain stored in quantized form.
- During computation, quantized values are handled using the selected compute precision.
- Gradients update the LoRA parameters, not the frozen base weights.

QLoRA does not simply convert the entire model permanently back to FP16 during every training step.

The implementation uses efficient quantization and computation techniques to avoid that memory cost.

---

# 13. Important QLoRA Concepts: NF4 and bfloat16

The lecture introduces the following configuration:

- 4-bit quantization.
- NF4 quantization type.
- bfloat16 computation.

Let's understand each one.

## 13.1 What Is NF4?

NF4 stands for **4-bit NormalFloat**.

It is a 4-bit data type designed for quantizing normally distributed model weights.

Why do we need it?

Neural network weights often have values distributed around zero, with many values near zero and fewer values far away.

NF4 uses quantization levels designed to represent normally distributed values efficiently.

It is commonly used in QLoRA.

**Remember:**

NF4 is a quantization data type. It is not the same as ordinary 4-bit integer quantization.

## 13.2 What Is bfloat16?

bfloat16 stands for Brain Floating Point 16.

It uses 16 bits to represent floating-point numbers.

Its bit layout is:

| Component | Bits |
|---|---:|
| Sign | 1 |
| Exponent | 8 |
| Fraction / Mantissa | 7 |
| Total | 16 |

bfloat16 has the same exponent width as FP32, which gives it a wide numerical range.

It has fewer fraction bits than FP16, but it is often useful for deep learning computations.

### Why Use bfloat16 in QLoRA?

The base model can be stored in 4-bit NF4 while computations use bfloat16.

This provides a balance between:

- Lower memory usage for stored base weights.
- Efficient numerical computation.
- Hardware support for mixed-precision training.

**Important:** bfloat16 is the computation data type in this example. It does not mean the frozen base model is stored entirely in bfloat16.

---

# 14. Practical Code: QLoRA Configuration Using Google Gemma

Now let's understand the configuration used for fine-tuning a Google Gemma model.

We will use:

- `BitsAndBytesConfig`
- `LoraConfig`
- 4-bit quantization
- NF4
- bfloat16
- Rank 8
- CAUSAL_LM task type

These configurations are commonly used with Hugging Face Transformers, PEFT, and bitsandbytes.

## 14.1 Install Required Libraries

```bash
pip install transformers peft accelerate bitsandbytes datasets trl
```

The exact installation requirements depend on your operating system, GPU, CUDA setup, and library versions.

## 14.2 Import Required Libraries

```python
import torch

from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    BitsAndBytesConfig
)

from peft import (
    LoraConfig,
    get_peft_model,
    TaskType
)
```

## 14.3 Load the Model with 4-bit Quantization

First, we create a quantization configuration.

```python
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16
)
```

Let's understand each parameter.

### `load_in_4bit=True`

This tells the library to load the model's weights using 4-bit quantization.

Instead of storing the base model weights in FP16, we use a 4-bit representation.

### `bnb_4bit_quant_type="nf4"`

This selects NormalFloat 4-bit quantization.

It is designed to work well with the distribution of neural network weights.

### `bnb_4bit_compute_dtype=torch.bfloat16`

This specifies the computation data type.

The quantized base weights are used with bfloat16 computation where supported.

## 14.4 Load the Base Model

```python
model_name = "google/gemma-2b"

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=quantization_config,
    device_map="auto"
)
```

**Note:** `google/gemma-2b` is an illustrative model identifier. Model availability, access permissions, and the correct repository ID depend on the Gemma version you choose. Some Gemma models require accepting Google's model terms before downloading.

`device_map="auto"` allows Transformers and Accelerate to place model components on available supported devices.

## 14.5 Load the Tokenizer

```python
tokenizer = AutoTokenizer.from_pretrained(model_name)
```

A tokenizer converts text into tokens that the model can process.

Example:

```text
Input:
"What is Machine Learning?"

        |
        v

Tokenizer

        |
        v

Token IDs
```

The model processes token IDs rather than raw text directly.

## 14.6 Configure LoRA

Now we create the LoRA configuration.

```python
lora_config = LoraConfig(
    r=8,
    target_modules=["q_proj", "v_proj"],
    task_type=TaskType.CAUSAL_LM
)
```

Let's understand every parameter.

### `r=8`

This sets the LoRA rank to 8.

Rank determines the dimensions of the smaller trainable matrices.

Higher rank means more trainable parameters and more adaptation capacity.

### `target_modules`

```python
target_modules=["q_proj", "v_proj"]
```

This specifies which model layers will receive LoRA adapters.

Here:

- `q_proj` = Query projection layer.
- `v_proj` = Value projection layer.

**Important:** Target module names depend on the model architecture. Some models use different names or support different projection layers. Always inspect the model's layer names before choosing target modules.

The lecture discusses Q, K and V attention matrices. This example applies LoRA specifically to Q and V projections.

### `task_type=TaskType.CAUSAL_LM`

This specifies that the model is being used for causal language modeling.

Causal language models predict the next token using previous tokens.

Example:

```text
Input:
Machine Learning is

Prediction:
interesting
```

This task type is commonly used for decoder-only generative language models.

## 14.7 Attach LoRA Adapters to the Model

```python
model = get_peft_model(
    model,
    lora_config
)
```

This attaches the LoRA adapters to the base model.

The base model weights remain frozen, while the LoRA parameters become trainable.

## 14.8 Check Trainable Parameters

One useful function is:

```python
model.print_trainable_parameters()
```

It displays:

- Trainable parameters.
- Total model parameters.
- Percentage of trainable parameters.

This helps us verify that only a small fraction of the model parameters are being trained.

### Complete Configuration Example

```python
import torch

from transformers import (
    AutoModelForCausalLM,
    AutoTokenizer,
    BitsAndBytesConfig
)

from peft import (
    LoraConfig,
    get_peft_model,
    TaskType
)

# Step 1: Select the model
model_name = "google/gemma-2b"

# Step 2: Configure 4-bit quantization
quantization_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16
)

# Step 3: Load the quantized base model
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=quantization_config,
    device_map="auto"
)

# Step 4: Load tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Step 5: Configure LoRA
lora_config = LoraConfig(
    r=8,
    target_modules=["q_proj", "v_proj"],
    task_type=TaskType.CAUSAL_LM
)

# Step 6: Attach LoRA adapters
model = get_peft_model(
    model,
    lora_config
)

# Step 7: Check trainable parameters
model.print_trainable_parameters()
```

**Important implementation note:**

This code demonstrates the quantization and LoRA configuration. It does not perform the complete fine-tuning process.

A complete QLoRA training pipeline also needs:

- A training dataset.
- A suitable data preparation process.
- A training configuration.
- A Trainer or another training loop.
- Evaluation.
- Adapter saving and loading.

For common 4-bit PEFT training workflows, the model is also prepared for k-bit training using `prepare_model_for_kbit_training()` before attaching LoRA adapters. Training may require additional configuration such as gradient checkpointing and suitable precision settings.

---

# 15. LoRA vs QLoRA

This is an important comparison.

| Feature | LoRA | QLoRA |
|---|---|---|
| Full base model | Loaded in its selected precision | Loaded in quantized form |
| Base model weights | Frozen | Frozen |
| Trainable parameters | LoRA adapters | LoRA adapters |
| Weight quantization | Not required | Commonly 4-bit |
| Memory requirement | Lower than full fine-tuning | Generally lower than LoRA with an unquantized base model |
| Main benefit | Fewer trainable parameters | Fewer trainable parameters plus lower base-weight memory |
| Common use | Parameter-efficient fine-tuning | Memory-efficient fine-tuning of large models |

### Simple Understanding

**LoRA:**

We freeze the original model and train small additional matrices.

**QLoRA:**

We quantize the original model to reduce its memory usage and train small additional LoRA matrices.

---

# 16. Full Fine-Tuning vs LoRA vs QLoRA

| Feature | Full Fine-Tuning | LoRA | QLoRA |
|---|---|---|---|
| Original weights | Updated | Frozen | Frozen |
| Additional trainable matrices | No | Yes | Yes |
| Trainable parameters | All model parameters | Small fraction | Small fraction |
| Quantization required | No | No | Yes, commonly 4-bit |
| Memory requirement | Highest in typical comparable setups | Lower | Often lowest among these approaches |
| Training complexity | High | Lower | Requires quantization support |
| Best use | When full model adaptation is needed and resources are available | Efficient model customization | Fine-tuning large models with limited GPU memory |

---

# 17. Important Formulas for Revision

### 1. LoRA Weight Update

$$
W = W_0 + \Delta W
$$

### 2. Low-Rank Decomposition

$$
\Delta W = BA
$$

### 3. Final LoRA Equation

$$
\boxed{W = W_0 + BA}
$$

### 4. Matrix Dimensions

$$
B \in \mathbb{R}^{m \times r}
$$

$$
A \in \mathbb{R}^{r \times n}
$$

### 5. Trainable Parameters

$$
\boxed{P = r(m+n)}
$$

### 6. FP16 Memory

$$
16 \text{ bits} = 2 \text{ bytes}
$$

### 7. 4-bit Memory

$$
4 \text{ bits} = 0.5 \text{ bytes}
$$

### 8. Approximate Model Weight Memory

$$
\text{Memory} =
\text{Number of Parameters}
\times
\text{Bytes per Parameter}
$$

---

# 18. Interview Questions and Answers

## Q1. What is LoRA?

LoRA stands for Low-Rank Adaptation. It is a parameter-efficient fine-tuning technique that freezes the original model weights and trains small additional matrices to represent weight updates.

## Q2. Why do we need LoRA?

Full fine-tuning updates all model parameters, which requires significant GPU memory and computation. LoRA reduces the number of trainable parameters and makes fine-tuning more efficient.

## Q3. What is the main LoRA equation?

$$
W = W_0 + BA
$$

Here, $W_0$ represents the original weights, and $BA$ represents the learned low-rank weight update.

## Q4. What is matrix decomposition in LoRA?

Instead of directly learning a large update matrix, LoRA represents it using two smaller matrices A and B. Their multiplication produces an update matrix with the same output dimensions.

## Q5. What is rank in LoRA?

Rank determines the dimensions of the smaller matrices used to represent the weight update. It controls the capacity of the LoRA adaptation.

## Q6. What happens when we increase rank?

Increasing rank increases the number of trainable parameters and the capacity to represent more complex updates. It also increases memory and computation requirements.

## Q7. What is the formula for LoRA trainable parameters?

For a weight matrix of dimensions $m \times n$:

$$
P = r(m+n)
$$

## Q8. Does LoRA update the original model weights?

No. The original pre-trained weights remain frozen. LoRA trains separate adapter parameters.

## Q9. Can LoRA reconstruct every possible weight update?

No. A low-rank update represents only a restricted set of matrices. It approximates the required update using fewer trainable parameters.

## Q10. What are Q, K and V in Transformers?

Q, K and V stand for Query, Key and Value. They are learned projections used by the attention mechanism to determine relationships between tokens.

## Q11. Where can LoRA be applied in a Transformer?

LoRA can be applied to selected Transformer modules, such as query, key, value, and output projections. The exact target modules depend on the model architecture.

## Q12. What is QLoRA?

QLoRA stands for Quantized Low-Rank Adaptation. It combines low-rank adaptation with quantization to reduce the memory required for fine-tuning large language models.

## Q13. What is the difference between LoRA and QLoRA?

LoRA freezes the original model and trains additional low-rank matrices. QLoRA does the same but also stores the frozen base model in a quantized representation, commonly 4-bit.

## Q14. What is NF4?

NF4 stands for NormalFloat 4-bit. It is a 4-bit quantization data type designed for values that approximately follow a normal distribution, making it useful for quantizing neural network weights.

## Q15. Why is bfloat16 used in QLoRA?

bfloat16 is used as a computation data type. It provides a wide numerical range and is supported by many modern deep learning accelerators.

## Q16. What is CAUSAL_LM?

CAUSAL_LM represents causal language modeling, where a model predicts the next token based on previously available tokens.

## Q17. What is `target_modules` in LoRA?

`target_modules` specifies which layers or projections should receive LoRA adapters. For example, `q_proj` and `v_proj` refer to query and value projection layers in certain Transformer architectures.

## Q18. Is rank 8 always the best rank?

No. Rank 8 is a common starting point, but the best rank depends on the model, dataset, task complexity, and validation performance.

## Q19. What is the advantage of QLoRA over normal LoRA?

QLoRA reduces the memory required to store the frozen base model through quantization while still training a small number of LoRA parameters.

## Q20. Does QLoRA train all 4-bit base model weights?

No. In the standard QLoRA approach, the quantized base model remains frozen. The LoRA adapter parameters are trained.

---

# 19. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| Base Model | Model already trained on large datasets |
| Fine-Tuning | Further training a pre-trained model on specific data |
| Full Fine-Tuning | Updating all model parameters |
| LoRA | Training small additional low-rank matrices |
| QLoRA | LoRA with a quantized frozen base model |
| Matrix Decomposition | Representing a large matrix using smaller matrices |
| Rank | Controls the size and capacity of LoRA matrices |
| A Matrix | Trainable low-rank matrix with dimensions $r \times n$ |
| B Matrix | Trainable low-rank matrix with dimensions $m \times r$ |
| NF4 | NormalFloat 4-bit quantization |
| bfloat16 | 16-bit floating-point computation format |
| Q, K, V | Query, Key and Value attention projections |
| CAUSAL_LM | Next-token prediction task |
| target_modules | Layers where LoRA adapters are applied |

### Remember These Five Things

1. Full fine-tuning updates all model parameters.
2. LoRA freezes the original weights and trains smaller matrices.
3. Rank controls the capacity and trainable parameter count of LoRA.
4. QLoRA quantizes the frozen base model, commonly to 4-bit.
5. NF4 is used for quantization, while bfloat16 can be used for computation.

---

# 20. Final Understanding: LoRA and QLoRA

Let's summarize the complete lecture with one example.

Suppose we have a pre-trained LLM and want to fine-tune it using our own custom dataset.

### Without LoRA

We update all model parameters.

This requires significant GPU memory and computing resources.

### With LoRA

We freeze the original model weights.

We create two smaller matrices, A and B, and train them.

The learned update is:

$$
\Delta W = BA
$$

The effective weight becomes:

$$
W = W_0 + BA
$$

### With QLoRA

We first quantize the frozen base model to reduce memory usage.

Then we attach LoRA adapters and train only those adapters.

```text
                  Pre-trained LLM
                         |
              +----------+----------+
              |                     |
          Normal LoRA             QLoRA
              |                     |
       Freeze Base Model      Quantize Base Model
              |                     |
       Add A and B Matrices   Freeze Quantized Model
              |                     |
       Train Adapters         Add A and B Matrices
              |                     |
       Fine-Tuned Model       Train Adapters
                                    |
                              Fine-Tuned Model
```

**Final takeaway:**

LoRA reduces the number of trainable parameters.

QLoRA reduces the memory required to store the base model as well.

Together, these techniques make fine-tuning large language models more accessible when GPU resources are limited.

---

# 21. Practical Learning Checklist

Use this checklist to verify your understanding.

- [ ] I understand what a pre-trained model is.
- [ ] I understand the difference between full, domain-specific and task-specific fine-tuning.
- [ ] I understand why full parameter fine-tuning is expensive.
- [ ] I understand the LoRA equation.
- [ ] I understand why LoRA uses two smaller matrices.
- [ ] I can calculate trainable parameters using the rank formula.
- [ ] I understand what rank means.
- [ ] I understand why higher rank increases trainable parameters.
- [ ] I understand how LoRA can be applied to Q, K and V projections.
- [ ] I understand the difference between LoRA and QLoRA.
- [ ] I understand NF4 quantization.
- [ ] I understand why bfloat16 is used for computation.
- [ ] I can explain `BitsAndBytesConfig`.
- [ ] I can explain `LoraConfig`.
- [ ] I understand `target_modules` and `CAUSAL_LM`.

**Next Step:** Practice calculating LoRA trainable parameters for different matrix dimensions and ranks. Then implement a small QLoRA configuration using a supported open-source model.