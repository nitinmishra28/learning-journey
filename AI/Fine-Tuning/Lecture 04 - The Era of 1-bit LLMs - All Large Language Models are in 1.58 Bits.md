# Lecture 04 - The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits

## 🎯 1. Lecture Overview

### Topic

In this lecture, we will understand the research paper:

**"The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits"**

The paper introduces **BitNet b1.58**, a new approach to building Large Language Models using ternary weights.

Traditional LLMs generally use floating-point numbers such as FP32, FP16, or BF16 to store their model weights.

BitNet b1.58 takes a different approach.

Instead of storing weights as normal floating-point values, it uses only three possible weight values:

$$
W \in \{-1, 0, 1\}
$$

This significantly reduces the number of bits required to represent model weights.

### What Will We Learn?

1. How to read and understand research papers.
2. Why traditional LLMs require large amounts of memory.
3. What BitNet b1.58 is.
4. Why it is called a 1.58-bit LLM.
5. How ternary weights work.
6. Why multiplication can be replaced with simpler operations.
7. What BitLinear is.
8. How BitNet reduces memory, latency, and energy consumption.
9. What advantages 1-bit LLMs offer.
10. What the future of 1-bit LLMs could look like.

---

# 2. How to Read Research Papers

Before understanding BitNet, we need to understand how to read a research paper.

A research paper usually contains:

- Abstract
- Introduction
- Related Work
- Methodology
- Experiments
- Results
- Conclusion

For beginners, reading a research paper directly can be difficult because it contains mathematical equations, technical terminology, and concepts that may not be familiar.

### Why Is Foundational Knowledge Important?

Suppose you want to understand a research paper about BitNet.

Before reading it, you should understand:

| Concept | Why Is It Important? |
|---|---|
| Neural Networks | To understand how model weights work |
| Transformers | To understand LLM architecture |
| Quantization | To understand reducing numerical precision |
| LoRA | To understand parameter-efficient fine-tuning |
| QLoRA | To understand quantized model fine-tuning |
| Matrix Multiplication | To understand the computation inside neural networks |

For example, if you do not understand quantization, it will be difficult to understand why storing weights using fewer bits is useful.

### A Practical Approach to Reading Research Papers

Follow these steps:

1. Read the title and abstract.
2. Understand the problem the researchers are trying to solve.
3. Identify the main contribution of the paper.
4. Understand the important technical terms.
5. Study the mathematical equations.
6. Understand the architecture or proposed methodology.
7. Look at the experiments and benchmark results.
8. Compare the proposed method with existing approaches.
9. Understand the limitations and future work.

**Important:** Do not try to understand every mathematical equation on your first reading. First understand the problem and the overall idea.

---

# 3. Recap: Why Do We Need Quantization in LLMs?

Before understanding 1-bit LLMs, let's revise standard quantization.

## 3.1 What Are Model Parameters?

An LLM contains millions or billions of parameters.

Parameters are numerical values learned during model training.

These values help the model understand patterns and generate predictions.

For example:

$$
W =
\begin{bmatrix}
0.25 & 0.75 \\
0.12 & 0.90
\end{bmatrix}
$$

The values inside this matrix represent model weights.

During training, the model learns suitable values for these weights.

## 3.2 What Is FP32?

FP32 means 32-bit floating-point representation.

Each parameter requires:

$$
32 \text{ bits} = 4 \text{ bytes}
$$

Suppose we have a model with 7 billion parameters.

The approximate memory required for its weights is:

$$
7B \times 4 = 28 \text{ GB}
$$

This is only the weight storage requirement.

Additional memory is required for activations, gradients, optimizer states, and other operations during training.

## 3.3 What Is FP16?

FP16 means 16-bit floating-point representation.

Each parameter requires:

$$
16 \text{ bits} = 2 \text{ bytes}
$$

For a 7B parameter model:

$$
7B \times 2 = 14 \text{ GB}
$$

Therefore, FP16 requires approximately half the weight storage of FP32.

## 3.4 What Is INT8 Quantization?

INT8 means 8-bit integer representation.

Each parameter requires:

$$
8 \text{ bits} = 1 \text{ byte}
$$

For a 7B parameter model:

$$
7B \times 1 = 7 \text{ GB}
$$

Quantization converts model values from a higher-precision format into a lower-precision format.

For example:

```text
FP32 (32-bit)
      |
      v
FP16 (16-bit)
      |
      v
INT8 (8-bit)
      |
      v
4-bit Quantization
```

This helps reduce model storage and memory requirements.

### Memory Comparison

Suppose we have a model containing 7 billion parameters.

| Precision | Bits per Parameter | Approximate Weight Memory |
|---|---:|---:|
| FP32 | 32 bits | 28 GB |
| FP16 | 16 bits | 14 GB |
| INT8 | 8 bits | 7 GB |
| 4-bit | 4 bits | 3.5 GB |

These are theoretical weight-storage estimates and do not include quantization metadata or runtime memory.

## 3.5 Connection with LoRA and QLoRA

We have already studied LoRA and QLoRA.

Let's connect them.

**LoRA:**

- Keeps original model weights frozen.
- Adds small trainable matrices.
- Trains only those additional parameters.

**QLoRA:**

- Quantizes the frozen base model.
- Adds LoRA adapters.
- Trains the adapter parameters.

The main purpose is to make fine-tuning more memory-efficient.

However, even 4-bit models can require considerable memory when the model is large.

This leads us to the next idea.

**What if we could represent model weights using even fewer bits?**

This is the idea behind BitNet b1.58.

---

# 4. What Is BitNet b1.58?

## 4.1 Introduction to BitNet

BitNet is a neural network architecture designed around extremely low-bit model weights.

The research paper introduces:

**BitNet b1.58 - The Era of 1-bit LLMs**

The important idea is that model weights are restricted to three possible values:

$$
\boxed{W \in \{-1, 0, 1\}}
$$

These three values are called ternary values.

Let's understand them.

| Weight | Meaning |
|---|---|
| -1 | Negative contribution |
| 0 | No contribution |
| +1 | Positive contribution |

In a traditional neural network, a weight may contain values such as:

```text
0.234
-0.762
1.456
0.003
```

In BitNet b1.58, the weight is represented using one of:

```text
-1
 0
+1
```

This is the main difference.

## 4.2 What Are Ternary Weights?

Ternary means that a value can have three possible states.

For BitNet b1.58:

$$
W \in \{-1, 0, +1\}
$$

Let's understand the three possibilities.

### Case 1: Weight = +1

If the weight is +1:

$$
1 \times x = x
$$

The input remains unchanged.

### Case 2: Weight = -1

If the weight is -1:

$$
-1 \times x = -x
$$

The input changes its sign.

### Case 3: Weight = 0

If the weight is 0:

$$
0 \times x = 0
$$

The input contributes nothing to the output through that weight.

This simple behavior is the foundation of BitNet's computational advantage.

---

# 5. Why Is It Called 1.58 Bits?

This is one of the most important questions in this lecture.

If BitNet uses only three possible values:

$$
\{-1, 0, +1\}
$$

Why is it called 1.58-bit instead of 1-bit?

Let's understand.

## 5.1 Understanding Binary Representation

A normal binary bit can represent two possible values:

$$
0 \quad \text{or} \quad 1
$$

Therefore:

$$
2^1 = 2
$$

One bit can represent two states.

What if we need to represent three different states?

We need enough bits to represent at least three possibilities.

The information required is:

$$
\log_2(3)
$$

Calculating:

$$
\boxed{\log_2(3) \approx 1.585}
$$

Therefore, approximately 1.58 bits are required per ternary value in the information-theoretic sense.

This is why the model is called **BitNet b1.58**.

## 5.2 Why Not Exactly 1 Bit?

One bit can represent only two states.

But BitNet needs three states:

- -1
- 0
- +1

Therefore, one bit is not enough to represent all three possibilities.

The theoretical information required is approximately 1.58 bits.

### Important Clarification

The name 1.58-bit does not mean that every individual weight is physically stored in exactly 1.58 bits in ordinary computer memory.

It describes the theoretical average information required to represent three possible values.

Actual implementation and storage efficiency depend on how ternary weights are packed and processed.

**Remember:**

$$
\log_2(2) = 1
$$

$$
\log_2(3) \approx 1.58
$$

Three possible weight values require approximately 1.58 bits of information per weight.

---

# 6. Main Claims of the BitNet Research Paper

The research paper makes several important claims.

Let's understand them one by one.

## 6.1 Comparable Model Performance

The paper reports that BitNet b1.58 can achieve performance comparable to full-precision Transformer LLMs when comparing models with the same model size and training token budget.

The comparison considers:

- Perplexity
- End-to-end task performance

### What Is Perplexity?

Perplexity is a metric used to evaluate language models.

It measures how well a language model predicts the next token.

In simple language:

**Perplexity tells us how uncertain a language model is when predicting the next token.**

Lower perplexity generally indicates better next-token prediction on the evaluated dataset.

A simplified formula is:

$$
PP(W) = \exp\left(
-\frac{1}{N}
\sum_{i=1}^{N}
\log P(w_i \mid w_{<i})
\right)
$$

Where:

- $PP(W)$ = Perplexity.
- $N$ = Number of tokens.
- $w_i$ = Current token.
- $w_{<i}$ = Previous tokens.
- $P(w_i \mid w_{<i})$ = Probability assigned to the current token.

### Simple Example

Suppose two models are evaluated on the same dataset.

| Model | Perplexity |
|---|---:|
| Model A | 10 |
| Model B | 15 |

Model A has lower perplexity, which generally means it predicts the evaluated text more confidently and accurately.

However, perplexity alone does not tell us everything about a model's capabilities.

That is why the paper also considers end-to-end task performance.

## 6.2 Lower Memory Consumption

Traditional models store their weights using floating-point values.

BitNet uses ternary weights.

Therefore, the amount of information needed to represent the weights is significantly reduced.

This can reduce model memory requirements.

## 6.3 Lower Latency

Latency means the time taken to perform an operation or produce a response.

For LLM inference, latency can refer to the time required to process input and generate output tokens.

Lower latency means the model can respond faster under comparable conditions.

## 6.4 Higher Throughput

Throughput means the amount of work a system can complete in a given amount of time.

For LLMs, it can be measured using tokens generated per second.

Higher throughput means more tokens can be processed or generated during a given period.

## 6.5 Lower Energy Consumption

Large models require significant computational resources.

Reducing expensive arithmetic operations can reduce energy consumption.

The paper reports improvements in energy efficiency for BitNet b1.58.

## 6.6 Pareto Improvement

The lecture describes BitNet b1.58 as a Pareto improvement or Pareto solution.

Let's understand this term.

A solution is Pareto-improving when it makes at least one objective better without making another objective worse.

In this context, the paper aims to improve efficiency while maintaining competitive model quality.

The objectives include:

- Model performance
- Memory usage
- Latency
- Throughput
- Energy consumption

**Simple understanding:**

We want a model that gives comparable results while requiring fewer resources.

That is the main motivation behind BitNet.

**Important:** A Pareto improvement is a comparison under defined evaluation conditions. It does not mean that every possible hardware setup or task will always see improvements in every metric.

---

# 7. Mathematical Intuition: Why Ternary Weights Reduce Computation

Now let's understand the mathematical reason behind BitNet's efficiency.

## 7.1 Basic Neural Network Computation

A basic neuron performs multiplication, addition, and bias addition.

The mathematical equation is:

$$
y = \sum_{i=1}^{n} w_i x_i + b
$$

Where:

- $y$ = Output.
- $w_i$ = Weight.
- $x_i$ = Input.
- $b$ = Bias.
- $n$ = Number of input values.

Let's take a simple example.

Suppose:

$$
x = [2, 3, 4]
$$

And:

$$
w = [0.5, 0.8, 0.2]
$$

The output before adding bias is:

$$
y = (0.5 \times 2) + (0.8 \times 3) + (0.2 \times 4)
$$

$$
y = 1 + 2.4 + 0.8
$$

$$
y = 4.2
$$

If bias is:

$$
b = 1
$$

Then:

$$
y = 4.2 + 1 = 5.2
$$

This is a simple example of a weighted sum.

In Transformer models, these operations happen across large matrices containing millions or billions of weights.

## 7.2 Computation in Traditional FP16 Models

In traditional FP16 models, weights are represented using 16-bit floating-point values.

For example:

$$
W =
\begin{bmatrix}
0.5 & 0.8 \\
0.2 & 0.9
\end{bmatrix}
$$

The model performs matrix multiplication.

For example:

$$
Y = WX
$$

The operations involve floating-point multiplication and addition.

At large model scales, these operations require significant computational resources.

## 7.3 Computation in BitNet b1.58

BitNet uses ternary weights:

$$
W \in \{-1, 0, +1\}
$$

Let's use the same input:

$$
x = [2, 3, 4]
$$

Suppose the weights are:

$$
w = [1, -1, 0]
$$

The output is:

$$
y = (1 \times 2) + (-1 \times 3) + (0 \times 4)
$$

$$
y = 2 - 3 + 0
$$

$$
\boxed{y = -1}
$$

Notice something important.

We did not need general floating-point multiplication.

The operations are simple:

| Weight | Operation |
|---|---|
| +1 | Keep the input unchanged |
| -1 | Change the sign |
| 0 | Ignore the input contribution |

Therefore, the computation can be implemented using simpler operations such as additions, subtractions, and skipping zero-weight contributions.

### Important Clarification

The statement that BitNet removes floating-point multiplication refers to the special handling of ternary weights in its linear operations.

It does not mean that the entire Transformer performs only integer addition.

Other operations, such as normalization, attention-related calculations, activation functions, and parts of the output computation, still require numerical operations.

---

# 8. Why Does Removing Multiplication Help?

Let's understand the hardware impact.

## 8.1 Traditional Computation

Traditional matrix multiplication requires many operations:

- Floating-point multiplication.
- Floating-point addition.
- Data movement.
- Memory access.

For very large models, these operations consume significant computational resources and energy.

## 8.2 Ternary Computation

With ternary weights:

- Multiplication by +1 becomes an unchanged value.
- Multiplication by -1 becomes sign negation.
- Multiplication by 0 can be skipped.

Therefore, specialized hardware can perform these operations more efficiently.

## 8.3 Why Is Power Consumption Important?

Modern computing hardware has limited power and thermal budgets.

More computational work generally requires more energy.

If a model can perform its computations using simpler operations, it may reduce energy consumption.

This can help improve:

- Inference speed.
- Hardware efficiency.
- Energy consumption.
- Deployment cost.

### Important Point

The full benefit depends on hardware implementation.

Traditional GPUs are optimized for floating-point and other matrix operations. To achieve the full potential of ternary models, hardware and software need to support their specialized operations efficiently.

This is why the research paper also discusses the need for new hardware optimizations designed specifically for 1-bit LLMs.

---

# 9. Two Additional Advantages of BitNet b1.58

The lecture discusses two additional advantages.

## 9.1 Feature Filtering Using Zero

One important advantage of ternary weights is the inclusion of zero.

Remember:

$$
W \in \{-1, 0, +1\}
$$

When the weight is zero:

$$
0 \times x = 0
$$

The input contributes nothing through that connection.

This provides a form of feature filtering.

### Example

Suppose:

$$
x = [5, 10, 15, 20]
$$

And:

$$
w = [1, 0, -1, 0]
$$

Then:

$$
y = (1 \times 5) + (0 \times 10)
+ (-1 \times 15) + (0 \times 20)
$$

$$
y = 5 + 0 - 15 + 0
$$

$$
y = -10
$$

The second and fourth inputs do not contribute to this weighted sum.

### Why Is This Useful?

Zero weights allow the model to ignore certain connections in a particular operation.

This can help the model represent information efficiently.

The paper identifies the inclusion of zero as an important part of the ternary-weight design.

## 9.2 Comparable Performance Starting at 3B Parameters

The lecture highlights that experiments show BitNet b1.58 can match full-precision baselines in end-to-end task performance starting from approximately 3B parameters.

This is important because it suggests that ternary-weight models can remain competitive at meaningful model sizes.

**Remember:** This is an experimental result reported under the paper's evaluation setup. It should not be interpreted as a guarantee that every 3B BitNet model will outperform or match every full-precision model.

---

# 10. Quantization Mechanism in BitNet b1.58

Now let's understand how standard model weights are converted into ternary values.

## 10.1 What Is Quantization?

Quantization means representing numerical values using a smaller set of possible values.

For example, a normal floating-point weight might be:

$$
W = 0.73
$$

After ternary quantization, it can become:

$$
W_q = 1
$$

Another example:

$$
W = -0.62
$$

Can become:

$$
W_q = -1
$$

A value close to zero may become:

$$
W_q = 0
$$

The goal is to represent the model using only three possible weight values.

## 10.2 Absolute Mean Quantization

The paper uses an absolute-mean-based quantization function.

Let's understand the intuition.

First, calculate the average absolute value of the weights.

For a weight vector:

$$
W = [w_1, w_2, ..., w_n]
$$

The mean absolute value is:

$$
\alpha =
\frac{1}{n}
\sum_{i=1}^{n}|w_i|
$$

Here:

- $n$ = Number of weights.
- $w_i$ = Individual weight.
- $\alpha$ = Mean absolute value.

Next, the weights are scaled and mapped to ternary values.

A simplified representation of the quantization function is:

$$
Q(w_i) =
\begin{cases}
+1 & \text{if } w_i > \Delta \\
0 & \text{if } -\Delta \leq w_i \leq \Delta \\
-1 & \text{if } w_i < -\Delta
\end{cases}
$$

Where:

- $Q(w_i)$ = Quantized weight.
- $\Delta$ = Quantization threshold.

For the BitNet b1.58 weight quantization described in the paper, the threshold is based on the mean absolute weight.

The exact scaling and threshold details depend on the quantization operation being applied.

### Simple Worked Example

Suppose:

$$
W = [-0.8, -0.2, 0.1, 0.5, 1.0]
$$

First, calculate the absolute values:

$$
|W| = [0.8, 0.2, 0.1, 0.5, 1.0]
$$

Calculate the mean absolute value:

$$
\alpha =
\frac{0.8 + 0.2 + 0.1 + 0.5 + 1.0}{5}
$$

$$
\alpha = \frac{2.6}{5}
$$

$$
\alpha = 0.52
$$

Using a simplified threshold of 0.52:

| Original Weight | Quantized Weight |
|---:|---:|
| -0.8 | -1 |
| -0.2 | 0 |
| 0.1 | 0 |
| 0.5 | 0 |
| 1.0 | +1 |

Therefore:

$$
W_q = [-1, 0, 0, 0, 1]
$$

This example demonstrates the basic intuition of threshold-based ternary quantization.

**Important:** This is a simplified illustration of the mapping process, not a complete reproduction of every scaling and quantization detail in the BitNet paper.

---

# 11. BitLinear: Replacing Standard Linear Layers

One of the important architectural changes discussed in the paper is the replacement of standard linear layers with BitLinear layers.

## 11.1 What Is nn.Linear?

In PyTorch, `nn.Linear` is a commonly used neural network layer.

It performs a linear transformation.

Mathematically:

$$
Y = XW^T + b
$$

Where:

- $X$ = Input.
- $W$ = Weight matrix.
- $b$ = Bias.
- $Y$ = Output.

Example:

```python
import torch
import torch.nn as nn

linear = nn.Linear(4, 3)

x = torch.randn(2, 4)

output = linear(x)

print(output.shape)
```

Output shape:

```text
torch.Size([2, 3])
```

The layer transforms an input with 4 features into an output with 3 features.

## 11.2 What Is BitLinear?

BitLinear is a specialized linear layer designed for BitNet.

Instead of using normal floating-point weights like a standard linear layer, it uses ternary weight quantization.

The main idea is:

```text
Traditional Transformer
          |
          v
      nn.Linear
          |
          v
   Floating-Point Weights


BitNet Transformer
          |
          v
       BitLinear
          |
          v
     Ternary Weights
```

BitLinear is designed to work with:

- Ternary weights.
- Quantized activations.
- Specialized normalization and scaling operations.

It is not simply a normal `nn.Linear` layer with its weights replaced by -1, 0 and 1. The BitLinear design also includes specific quantization and scaling operations.

---

# 12. Training Precision in BitNet b1.58

The lecture highlights the following training setup:

| Component | Precision |
|---|---|
| Model Weights | 1.58-bit ternary |
| Activations | 8-bit |

Let's understand these terms.

## 12.1 What Are Weights?

Weights are the learned parameters of a neural network.

They determine how input information is transformed.

In BitNet b1.58, the weights are represented using:

$$
\{-1, 0, +1\}
$$

## 12.2 What Are Activations?

Activations are the intermediate values generated as data passes through the neural network.

For example:

```text
Input
  |
  v
Linear Layer
  |
  v
Activation Values
  |
  v
Next Layer
```

Weights are learned parameters.

Activations are values generated during forward propagation.

These are two different things.

## 12.3 Why Use 8-bit Activations?

The paper uses 8-bit activations in its BitNet b1.58 design.

This reduces the precision and memory requirements of intermediate activation values compared with higher-precision representations.

**Remember:**

- Weights use ternary values.
- Activations use 8-bit values.

The 1.58-bit name refers to the theoretical information required for the ternary weights, not the entire model computation.

---

# 13. Performance Benchmarks: Llama vs BitNet

The research paper compares Llama and BitNet models at similar parameter counts.

The purpose is to evaluate whether BitNet can reduce resource requirements while maintaining competitive language-model performance.

The lecture highlights improvements in:

- Memory.
- Latency.
- Perplexity.
- Scaling efficiency.

## 13.1 700M Parameter Comparison

The lecture provides the following values:

| Metric | Llama | BitNet |
|---|---:|---:|
| Memory | 2.08 | 1.18 |
| Latency | 12.33 | 8.96 |
| Perplexity | Around 12.87 for the comparison |

### Memory Comparison

Llama:

$$
2.08
$$

BitNet:

$$
1.18
$$

Percentage reduction:

$$
\frac{2.08 - 1.18}{2.08} \times 100
$$

$$
\approx 43.27\%
$$

Based on these lecture values, BitNet uses approximately 43.27% less memory.

### Latency Comparison

Llama:

$$
12.33
$$

BitNet:

$$
8.96
$$

Percentage reduction:

$$
\frac{12.33 - 8.96}{12.33} \times 100
$$

$$
\approx 27.33\%
$$

Based on these values, BitNet has approximately 27.33% lower latency.

**Note:** The units and exact experimental setup must be checked against the original paper's benchmark table before treating these numbers as general performance claims.

## 13.2 1.3B Parameter Comparison

The lecture also highlights the 1.3B model comparison.

It mentions values such as:

- Memory around 1.14.
- Latency around 97.
- Perplexity around 11.29.

These values are transcribed from the lecture.

**Important:** The exact column alignment and units are not fully clear from the transcript alone. Check the original paper's table before using these numbers in a technical report or interview.

Do not assume that 97 is a percentage or that all three numbers represent the same metric.

## 13.3 Scaling Curves

The lecture also discusses scaling graphs comparing:

- Llama models in blue.
- BitNet models in orange.

As the model size increases, the difference in memory and latency becomes more significant.

The main message is:

**Traditional models require increasing resources as their parameter count grows, while BitNet aims to make that growth more resource-efficient.**

This is particularly important for models with billions or hundreds of billions of parameters.

---

# 14. Why Is BitNet Important for Large-Scale LLMs?

Let's understand the practical impact.

Suppose we want to deploy a very large language model.

Traditional models may require:

- High-memory GPUs.
- Large RAM.
- Significant storage.
- High electricity consumption.
- Expensive infrastructure.

BitNet aims to reduce these requirements through ternary weights and specialized computation.

### Potential Benefits

| Area | Potential Benefit |
|---|---|
| Memory | Smaller model weight storage |
| Inference | Lower computational cost |
| Latency | Faster operations on suitable hardware |
| Energy | Lower power consumption |
| Throughput | More efficient processing |
| Deployment | Potentially lighter hardware requirements |

### Example Use Cases

**1. Edge Devices**

Running language models on devices with limited memory and compute resources.

**2. Local AI Applications**

Running models locally rather than depending entirely on cloud infrastructure.

**3. Cost-Efficient AI Infrastructure**

Reducing hardware and energy requirements for large-scale model serving.

**4. On-Device Assistants**

Building AI assistants that can operate on devices with fewer resources, provided the hardware supports the required operations efficiently.

---

# 15. Future Outlook of 1-bit LLMs

The lecture discusses the future potential of BitNet b1.58.

The main idea is that if 1-bit LLM implementations become widely available, developers may be able to build generative AI applications using lighter hardware.

Potential future developments include:

1. More open-source 1-bit models.
2. Better hardware support.
3. Faster inference engines.
4. Improved quantization techniques.
5. More efficient fine-tuning methods.
6. Local LLM applications using fewer resources.

### Why Is Hardware Optimization Important?

Traditional GPUs are designed to handle operations such as floating-point matrix multiplication efficiently.

BitNet uses ternary weights and specialized computation.

To get the maximum benefit, hardware needs to efficiently support:

- Ternary weight storage.
- Efficient data movement.
- Addition and subtraction operations.
- Skipping zero-weight contributions.
- Quantized activation processing.

This creates an opportunity for specialized hardware and optimized inference engines.

### Important Research Context

The lecture presents BitNet b1.58 as a newly published research direction at the time of recording.

Research availability, model implementations, and hardware support can change over time.

The paper's efficiency results should also be distinguished from the performance of any particular third-party implementation.

---

# 16. Comparison: FP32 vs FP16 vs INT8 vs 4-bit vs BitNet b1.58

Let's compare all the precision formats we have studied.

| Format | Representation | Bits per Parameter | Main Idea |
|---|---|---:|---|
| FP32 | Floating-point | 32 | High precision |
| FP16 | Floating-point | 16 | Reduced floating-point precision |
| INT8 | Integer | 8 | Lower-bit integer representation |
| 4-bit | Quantized representation | 4 | Very compact weight representation |
| BitNet b1.58 | Ternary values | 1.58 theoretical average | Uses -1, 0 and +1 |

### Approximate Weight Storage Comparison for 7B Parameters

FP32:

$$
7B \times 4 = 28 \text{ GB}
$$

FP16:

$$
7B \times 2 = 14 \text{ GB}
$$

INT8:

$$
7B \times 1 = 7 \text{ GB}
$$

4-bit:

$$
7B \times 0.5 = 3.5 \text{ GB}
$$

BitNet b1.58:

$$
7B \times \frac{1.58}{8}
$$

$$
\approx 1.38 \text{ GB}
$$

### Important Clarification About BitNet Memory

The 1.38 GB figure is a theoretical estimate based on 1.58 bits of information per parameter.

It is not necessarily the exact physical memory occupied by a real implementation.

Actual storage depends on:

- Ternary weight packing.
- Scaling values.
- Quantization metadata.
- Model architecture.
- Runtime representation.
- Hardware implementation.

---

# 17. Important Concepts: Quick Revision

| Concept | Meaning |
|---|---|
| Quantization | Representing numerical values using fewer bits |
| FP32 | 32-bit floating-point representation |
| FP16 | 16-bit floating-point representation |
| INT8 | 8-bit integer representation |
| BitNet | Neural network architecture using low-bit weights |
| BitNet b1.58 | BitNet variant using ternary weights |
| Ternary Weights | Weights restricted to -1, 0 and +1 |
| 1.58 Bits | Theoretical information required to represent three states |
| Perplexity | Measures uncertainty in next-token prediction |
| Latency | Time taken to perform an operation |
| Throughput | Amount of work completed per unit time |
| Feature Filtering | Zero weights remove a connection's contribution |
| Absolute Mean Quantization | Quantization based on the mean absolute weight |
| nn.Linear | Standard PyTorch linear transformation layer |
| BitLinear | Specialized linear layer for BitNet |
| Activations | Intermediate values generated during model computation |
| Pareto Improvement | Improving one or more objectives without worsening others under the comparison conditions |

---

# 18. Interview Questions and Answers

## Q1. What is BitNet b1.58?

BitNet b1.58 is a low-bit neural network architecture that uses ternary weights. Each weight is restricted to one of three values: -1, 0, or +1.

## Q2. Why is BitNet called 1.58-bit?

Because three possible values require approximately:

$$
\log_2(3) \approx 1.58
$$

bits of information per weight.

## Q3. What are ternary weights?

Ternary weights are weights that can take only three possible values:

$$
-1,\ 0,\ +1
$$

## Q4. What is the main advantage of BitNet?

It reduces the amount of information required to represent model weights and enables more efficient computation using specialized operations.

## Q5. How is BitNet different from traditional FP16 models?

Traditional FP16 models use 16-bit floating-point weights. BitNet b1.58 uses ternary weights represented by -1, 0 and +1.

## Q6. Why does BitNet reduce multiplication operations?

Multiplying by +1 keeps the value unchanged, multiplying by -1 changes its sign, and multiplying by 0 produces zero. Therefore, specialized implementations can replace general weight multiplication with simpler operations.

## Q7. Does BitNet perform only integer addition?

No. The ternary linear operations can use simpler addition, subtraction, and zero-skipping operations. Other Transformer computations still require numerical operations.

## Q8. What is perplexity?

Perplexity is a metric used to evaluate how well a language model predicts the next token. Lower perplexity generally indicates better next-token prediction on the evaluated dataset.

## Q9. What is the difference between latency and throughput?

Latency measures how long an operation takes. Throughput measures how much work can be completed in a given amount of time.

## Q10. What is Pareto improvement?

A Pareto improvement makes at least one objective better without making another objective worse under the defined comparison conditions.

## Q11. What is absolute mean quantization?

It is a quantization approach that uses the mean absolute value of weights to determine scaling and map weights into a limited set of values.

## Q12. What is BitLinear?

BitLinear is a specialized linear layer designed for BitNet. It uses ternary weight quantization and associated scaling and quantization operations.

## Q13. What is the difference between nn.Linear and BitLinear?

`nn.Linear` performs a standard linear transformation using its weight matrix. BitLinear is designed to use low-bit ternary weights and specialized quantized computation.

## Q14. What are activations?

Activations are intermediate numerical values generated as input data passes through neural network layers.

## Q15. What is the difference between weights and activations?

Weights are learned parameters stored in the model. Activations are intermediate values calculated during forward propagation.

## Q16. Why does BitNet use 8-bit activations?

The 8-bit activation representation helps reduce the memory and computation requirements of intermediate values while supporting efficient model operations.

## Q17. Can BitNet run on any normal CPU or GPU with its full theoretical efficiency?

Not necessarily. Its full performance benefits depend on optimized software and hardware support for ternary weights and the associated operations.

## Q18. Does 1.58-bit mean the model always occupies exactly 1.58 bits per weight in memory?

No. It is the theoretical information requirement for representing three possible values. Actual storage depends on packing and implementation.

## Q19. What is the benefit of including zero in ternary weights?

Zero allows a weight to remove its contribution from a computation. This provides an explicit way to filter certain connections.

## Q20. Why is BitNet important for the future of LLMs?

It offers a way to reduce memory, computation, latency, and energy requirements while aiming to maintain competitive model quality.

---

# 19. Final Summary: What Did We Learn?

Let's connect the complete lecture.

### Step 1: Traditional LLMs

Traditional LLMs use floating-point weights such as FP32 and FP16.

These formats can require significant memory for large models.

### Step 2: Quantization

Quantization reduces the number of bits used to represent model weights.

For example:

```text
FP32 -> FP16 -> INT8 -> 4-bit
```

This reduces model storage requirements.

### Step 3: BitNet b1.58

BitNet uses ternary weights:

$$
W \in \{-1, 0, +1\}
$$

This requires approximately 1.58 bits of information per weight.

### Step 4: Efficient Computation

Because the weights are limited to three possible values:

- +1 keeps the input unchanged.
- -1 changes the sign.
- 0 removes the contribution.

This can reduce expensive multiplication operations in specialized implementations.

### Step 5: BitLinear

BitNet replaces standard linear layers with specialized BitLinear layers designed for ternary weights and quantized computation.

### Step 6: Performance

The research reports improvements in:

- Memory consumption.
- Latency.
- Throughput.
- Energy efficiency.

While maintaining competitive model quality under the paper's experimental conditions.

---

# 20. Final Takeaways

Remember these points:

1. Traditional LLMs use floating-point weights such as FP32 and FP16.
2. Quantization reduces the number of bits required to represent weights.
3. BitNet b1.58 uses three possible weight values: -1, 0 and +1.
4. Three possible states require approximately 1.58 bits of information.
5. Multiplication by ternary weights can be implemented using simpler operations.
6. Zero weights can remove certain contributions from computation.
7. BitLinear is a specialized replacement for standard linear layers.
8. The paper uses ternary weights and 8-bit activations.
9. The research reports improvements in memory, latency, and energy efficiency.
10. Specialized hardware and software are important for achieving the full potential of 1-bit LLMs.

**The biggest idea of this lecture:**

Instead of making LLMs faster only by using more powerful hardware, researchers are also trying to redesign how models represent information and perform computation.

BitNet b1.58 is an example of this direction.

---

# 21. Practical Learning Checklist

- [ ] I understand why large LLMs require significant memory.
- [ ] I understand FP32, FP16, INT8 and 4-bit quantization.
- [ ] I understand the purpose of BitNet b1.58.
- [ ] I understand ternary weights.
- [ ] I can explain why three states require approximately 1.58 bits.
- [ ] I understand perplexity.
- [ ] I understand latency and throughput.
- [ ] I understand the basic weighted-sum equation.
- [ ] I understand how ternary weights simplify multiplication.
- [ ] I understand the role of zero in feature filtering.
- [ ] I understand absolute mean quantization.
- [ ] I understand the difference between nn.Linear and BitLinear.
- [ ] I understand weights versus activations.
- [ ] I understand why the paper discusses hardware optimization.
- [ ] I can explain the difference between FP16 LLMs and BitNet b1.58.

**Next Step:** Revisit the ternary-weight example and calculate a few weighted sums manually. Once the mathematics is clear, study how BitLinear performs quantization and computation inside the Transformer.