# 01 - Quantization: Understanding LLM Fine-Tuning

## 1. Course Context and Roadmap

In this lecture, Krish Naik explains the theoretical and mathematical intuition behind techniques used in LLM Fine-Tuning.

The objective is to understand what happens internally when we fine-tune a Large Language Model and how we can reduce its memory requirements without losing too much accuracy.

### Topics Covered

1. Model Quantization
2. Full Precision and Half Precision
3. Different Data Types (FP32, FP16, TF32, INT8, UINT8)
4. Memory Storage and Bit-Level Representation
5. Calibration
6. Symmetric Quantization
7. Asymmetric Quantization
8. Post-Training Quantization (PTQ)
9. Quantization-Aware Training (QAT)

### Upcoming Concepts

The next topics in this series include:

- LoRA (Low-Rank Adaptation)
- QLoRA (Quantized Low-Rank Adaptation)

These techniques are important for fine-tuning LLMs with limited GPU memory.

---

# 2. What is Quantization?

Quantization is the process of converting data from a higher-precision format into a lower-precision format.

In simple words:

We reduce the number of bits required to store model weights and other numerical values.

### Example

Suppose a model weight is:

```python
weight = 7.23
```

If we store this value using FP32, it requires 32 bits.

If we convert it into an 8-bit representation, it requires only 8 bits.

Therefore, we reduce the memory required to store that value.

### What Exactly Do We Quantize in an LLM?

An LLM is a Deep Learning model containing neural network layers.

These layers contain:
- Weights
- Biases
- Other model parameters

For example, consider a weight matrix:

\[
W =
\begin{bmatrix}
1.25 & 2.45 & 3.67 \\
4.12 & 5.34 & 6.78 \\
7.23 & 8.45 & 9.12
\end{bmatrix}
\]

Every numerical value in this matrix requires memory.

When we quantize the model, we convert these high-precision numerical values into lower-precision representations.

**Important:** Quantization can be applied to weights and, depending on the technique, activations and other tensors as well.

---

# 3. Why Do We Need Quantization?

Large Language Models require significant memory and computational resources.

Let's understand the main reasons why quantization is important.

## 3.1 Overcoming Memory Limitations

Consider Llama 2 70B.

Here:
- Llama 2 is the model family.
- 70B means approximately 70 billion parameters.

Suppose each parameter is stored using 32 bits (FP32).

Memory required:

\[
70 \text{ billion} \times 32 \text{ bits}
\]

Since:

\[
8 \text{ bits} = 1 \text{ byte}
\]

Therefore:

\[
\frac{70 \times 10^9 \times 32}{8}
\]

\[
= 280 \text{ GB}
\]

So, storing 70 billion parameters using FP32 requires approximately 280 GB of memory for weights alone.

This does not include additional memory required for:
- Activations
- KV Cache
- Gradients
- Optimizer states
- Framework overhead

A normal laptop with 16 GB or 32 GB RAM cannot directly accommodate such a model in FP32.

### How Does Quantization Help?

If we convert FP32 weights into INT8:

\[
70 \times 10^9 \times 1 \text{ byte}
\]

\[
= 70 \text{ GB}
\]

Now, memory consumption is reduced from approximately 280 GB to 70 GB.

If we use 4-bit quantization:

\[
\frac{70 \times 10^9 \times 4}{8}
\]

\[
= 35 \text{ GB}
\]

This is why quantization is extremely useful when working with large models.

## 3.2 Reducing Cloud Infrastructure Costs

Running large models requires powerful GPUs and high-memory machines.

Cloud providers such as AWS offer GPU instances, but these instances can be expensive.

Without quantization:
- We may require larger GPU memory.
- We may need multiple GPUs.
- Infrastructure costs can increase.

With quantization:
- The model requires less memory.
- It may fit on smaller GPUs.
- Infrastructure costs can potentially decrease.

## 3.3 Faster Inference

What is Inference?

Inference means using an already trained model to generate predictions or responses.

Example:

```python
response = model.generate(
    "What is Machine Learning?"
)
```

The model performs calculations using its weights to generate the response.

When weights are stored in a lower-precision format, memory usage and data movement can decrease.

This can improve inference speed, especially on hardware optimized for lower-precision operations.

**Important:** INT8 or 4-bit quantization does not automatically guarantee faster inference. Actual speed depends on hardware support, kernels, memory bandwidth, and implementation.

## 3.4 Deploying Models on Edge Devices

Edge devices are devices that perform computation locally instead of depending entirely on a cloud server.

Examples:
- Smartphones
- Smartwatches
- IoT devices
- Embedded systems
- Small computing devices

Quantization helps reduce model size so that models can run on devices with limited memory and computing resources.

### Real-World Example

Suppose we want to build an image classification application that works directly on a smartphone.

A large FP32 model may require too much memory.

After quantization, the model becomes smaller and may become suitable for mobile deployment.

---

# 4. Precision Formats and Data Types

Before understanding quantization mathematically, we need to understand how computers store numerical values.

Computers store data using bits.

## 4.1 What is a Bit?

A bit is the smallest unit of digital information.

It can have only two possible values:

```text
0 or 1
```

### Important Conversions

| Unit | Equivalent |
|---|---|
| 1 Bit | 0 or 1 |
| 1 Byte | 8 Bits |
| 1 KB | 1024 Bytes |
| 1 MB | 1024 KB |
| 1 GB | 1024 MB |

For model memory calculations, we commonly use:

\[
\text{Memory in Bytes}
=
\frac{\text{Number of Parameters} \times \text{Bits per Parameter}}{8}
\]

## 4.2 What is Floating Point?

Floating-point numbers are used to represent decimal values.

Examples:

```python
a = 7.23
b = 10.56
c = -15.75
```

Floating-point formats allow computers to represent both very small and very large numbers.

Different floating-point formats use different numbers of bits.

---

# 5. FP32 - Full Precision / Single Precision

FP32 stands for 32-bit Floating Point.

It uses 32 bits to represent a numerical value.

### Bit-Level Structure

FP32 contains three components:

| Component | Bits | Purpose |
|---|---:|---|
| Sign | 1 | Represents positive or negative |
| Exponent | 8 | Represents the scale or magnitude |
| Mantissa (Fraction) | 23 | Represents significant digits |
| **Total** | **32** | |

Visual representation:

```text
 ------------------------------------------------
| Sign (1 bit) | Exponent (8 bits) | Mantissa (23)|
 ------------------------------------------------
```

### 1. Sign Bit

The sign bit determines whether the number is positive or negative.

```text
0 = Positive
1 = Negative
```

### 2. Exponent

The exponent represents the magnitude or scale of the number.

It uses 8 bits.

FP32 uses an exponent bias of 127.

### 3. Mantissa

The mantissa, also called the significand, represents the significant digits of the number.

It uses 23 explicitly stored fraction bits.

### Example

Consider:

```python
weight = 7.23
```

If stored in FP32, the computer uses:
- 1 bit for sign
- 8 bits for exponent
- 23 bits for mantissa

Total:

\[
1 + 8 + 23 = 32 \text{ bits}
\]

### Memory Calculation

Suppose an LLM contains 1 billion parameters.

If each parameter uses FP32:

\[
1,000,000,000 \times 4 \text{ bytes}
\]

\[
= 4 \text{ GB}
\]

Therefore, approximately 4 GB is required just to store the weights.

### Key Points

- FP32 provides relatively high numerical precision.
- It requires 4 bytes per parameter.
- It is commonly used in traditional Deep Learning training.
- It consumes more memory compared with FP16 and INT8.

---

# 6. FP16 - Half Precision

FP16 stands for 16-bit Floating Point.

It uses 16 bits instead of 32 bits.

### Bit-Level Structure

| Component | Bits |
|---|---:|
| Sign | 1 |
| Exponent | 5 |
| Mantissa | 10 |
| **Total** | **16** |

Visual representation:

```text
 -------------------------------------
| Sign (1) | Exponent (5) | Mantissa (10) |
 -------------------------------------
```

### Why is FP16 Important?

FP16 requires half the memory of FP32.

Memory comparison:

| Format | Bits per Parameter | Memory per Parameter |
|---|---:|---:|
| FP32 | 32 | 4 Bytes |
| FP16 | 16 | 2 Bytes |

### Example

Suppose a model contains 1 billion parameters.

FP32:

\[
1B \times 4 = 4 \text{ GB}
\]

FP16:

\[
1B \times 2 = 2 \text{ GB}
\]

Therefore, FP16 reduces weight storage by approximately 50%.

### Advantages

- Lower memory consumption.
- Can improve training and inference speed on supported GPUs.
- Useful for large Deep Learning models.

### Disadvantages

- Lower numerical precision than FP32.
- Smaller representable range.
- More susceptible to numerical overflow and underflow.

### Interview Question

**Q. What is the difference between FP32 and FP16?**

Answer:

FP32 uses 32 bits, including 1 sign bit, 8 exponent bits, and 23 fraction bits. FP16 uses 16 bits, including 1 sign bit, 5 exponent bits, and 10 fraction bits. FP16 requires approximately half the storage of FP32 but offers lower precision and a smaller numerical range.

---

# 7. TF32 - TensorFloat-32

TF32 stands for TensorFloat-32.

It is a numerical format designed by NVIDIA for accelerating certain Deep Learning calculations on supported GPUs.

It uses a 32-bit representation with:

| Component | Bits |
|---|---:|
| Sign | 1 |
| Exponent | 8 |
| Mantissa | 10 |
| **Total** | **19 significant format bits** |

The important difference is that TF32 uses:
- The same exponent width as FP32.
- A smaller mantissa precision.

### Why Do We Need TF32?

Deep Learning models perform a huge number of matrix multiplication operations.

TF32 allows supported NVIDIA GPUs to perform certain calculations faster while retaining the FP32-like exponent range.

### Important Difference

TF32 should not be confused with a conventional 32-bit storage format.

It is primarily a computation format used by supported hardware for certain operations.

It does not mean every FP32 model weight automatically gets stored in 19 bits.

---

# 8. INT8 and UINT8

These are 8-bit integer formats.

Unlike FP32 and FP16, they represent integer values rather than directly storing arbitrary floating-point decimal values.

## 8.1 UINT8 - Unsigned 8-bit Integer

UINT8 stands for Unsigned 8-bit Integer.

It uses 8 bits and does not support negative numbers.

Its range is:

\[
0 \text{ to } 255
\]

Why 255?

An 8-bit value has:

\[
2^8 = 256
\]

possible combinations.

Therefore:

\[
0 \text{ to } 255
\]

Total number of values = 256.

### Example

```python
value = 100
```

100 can be represented using UINT8.

However:

```python
value = -10
```

Cannot be represented directly using UINT8.

## 8.2 INT8 - Signed 8-bit Integer

INT8 is a signed 8-bit integer format.

It supports both positive and negative values.

Its range is:

\[
-128 \text{ to } 127
\]

Total possible values:

\[
2^8 = 256
\]

### Difference Between INT8 and UINT8

| Feature | INT8 | UINT8 |
|---|---|---|
| Bits | 8 | 8 |
| Signed | Yes | No |
| Minimum | -128 | 0 |
| Maximum | 127 | 255 |
| Possible Values | 256 | 256 |

### Why Are INT8 and UINT8 Important?

They are commonly used in quantization because they require only one byte per value.

This significantly reduces memory consumption compared with FP32.

---

# 9. Memory Comparison of Different Data Types

Let's compare how much memory is required for 1 billion model parameters.

| Data Type | Bits per Parameter | Memory |
|---|---:|---:|
| FP32 | 32 | 4 GB |
| FP16 | 16 | 2 GB |
| INT8 | 8 | 1 GB |
| UINT8 | 8 | 1 GB |
| 4-bit | 4 | 0.5 GB |

These are approximate decimal GB calculations and represent weight storage only.

### Important Observation

As we decrease the number of bits per parameter:

- Memory consumption decreases.
- Model storage requirements decrease.
- Numerical precision may decrease.
- Model accuracy may be affected.

This is the main motivation behind quantization.

---

# 10. What is Calibration in Quantization?

Calibration is the process of determining how floating-point values should be mapped into a lower-precision numerical range.

For example:

Suppose we have FP32 values:

```python
values = [0.0, 250.0, 500.0, 750.0, 1000.0]
```

We want to convert these values into UINT8.

UINT8 supports only:

\[
0 \text{ to } 255
\]

But our original values range from:

\[
0 \text{ to } 1000
\]

Therefore, we need a mathematical mapping between these two ranges.

This is where calibration becomes important.

### Two Important Parameters

Quantization generally uses two important parameters:

1. Scale Factor (S)
2. Zero Point (Z)

## 10.1 Scale Factor

Scale determines how much the original floating-point range is compressed or expanded to fit the target integer range.

Formula:

\[
S =
\frac{X_{\max}-X_{\min}}
{Q_{\max}-Q_{\min}}
\]

Where:

- \(S\) = Scale Factor
- \(X_{\max}\) = Maximum original value
- \(X_{\min}\) = Minimum original value
- \(Q_{\max}\) = Maximum quantized value
- \(Q_{\min}\) = Minimum quantized value

## 10.2 Zero Point

Zero Point determines which integer value represents the original floating-point zero.

It helps map the original floating-point range into the target integer range.

For example, if the original values include negative numbers but the target format is UINT8, we need an offset to represent negative values.

---

# 11. Symmetric Quantization

Symmetric quantization is a quantization approach in which the quantized range is centered around zero.

For signed integer formats, the range is generally selected to represent positive and negative values around zero.

For example:

```text
       0
       |
 -127  |  +127
```

### When Do We Use It?

Symmetric quantization is particularly useful when the original values are distributed around zero.

For example:

```python
weights = [-5.0, -2.0, 0.0, 2.0, 5.0]
```

The values are distributed approximately symmetrically around zero.

### Symmetric Quantization Formula

For a signed integer range with maximum magnitude \(Q_{\max}\):

\[
S = \frac{\max(|X_{\min}|, |X_{\max}|)}{Q_{\max}}
\]

The zero point is:

\[
Z = 0
\]

Quantization:

\[
q = \text{round}\left(\frac{x}{S}\right)
\]

Dequantization:

\[
\hat{x} = q \times S
\]

Here:

- \(x\) = Original floating-point value
- \(q\) = Quantized integer value
- \(\hat{x}\) = Reconstructed floating-point approximation

## 11.1 Worked Example: Symmetric Quantization

Consider the following original range:

\[
X_{\min}=0
\]

\[
X_{\max}=1000
\]

Target range:

\[
Q_{\min}=0
\]

\[
Q_{\max}=255
\]

This example maps a non-negative range into UINT8.

### Step 1: Calculate Scale

\[
S =
\frac{1000-0}{255-0}
\]

\[
S = \frac{1000}{255}
\]

\[
S \approx 3.92
\]

### Step 2: Calculate Zero Point

Since the minimum original value is zero and the target minimum is zero:

\[
Z=0
\]

### Step 3: Quantize a Value

Suppose:

\[
x=250
\]

Formula:

\[
q = \text{round}\left(\frac{x}{S}\right)
\]

Putting the values:

\[
q = \text{round}\left(\frac{250}{3.92}\right)
\]

\[
q = \text{round}(63.77)
\]

\[
\boxed{q=64}
\]

Therefore:

```text
Original Value = 250
Quantized Value = 64
```

### Step 4: Dequantization

To approximately recover the original value:

\[
\hat{x}=q \times S
\]

\[
\hat{x}=64 \times 3.92
\]

\[
\hat{x}=250.88
\]

Original value:

```text
250
```

Reconstructed value:

```text
250.88
```

There is a small difference because quantization introduces rounding error.

**Important clarification:** The lecture's numerical example uses a zero-based UINT8 range. Strictly speaking, this is an affine range-mapping example rather than the usual signed, zero-centered symmetric quantization used for neural-network weights.

---

# 12. Asymmetric Quantization

Asymmetric quantization is useful when the original values are not distributed evenly around zero.

For example:

```python
values = [-20, 100, 300, 600, 1000]
```

Here:

- Minimum = -20
- Maximum = 1000

The range is not centered around zero.

If we directly use a zero-centered mapping, we may waste part of the available integer range.

Therefore, asymmetric quantization uses a Zero Point to shift the range.

### Why Do We Need Asymmetric Quantization?

Suppose we want to map:

\[
[-20,1000]
\]

Into:

\[
[0,255]
\]

UINT8 cannot directly store negative values.

Therefore, we shift the original range so that the minimum value maps to zero.

## 12.1 Asymmetric Quantization Formula

Scale:

\[
S =
\frac{X_{\max}-X_{\min}}
{Q_{\max}-Q_{\min}}
\]

Zero Point:

\[
Z =
\text{round}\left(
Q_{\min}-\frac{X_{\min}}{S}
\right)
\]

The Zero Point is then constrained to the valid quantized range.

Quantization:

\[
q =
\text{clip}
\left(
\text{round}\left(\frac{x}{S}\right)+Z,
Q_{\min},
Q_{\max}
\right)
\]

Dequantization:

\[
\hat{x} = S(q-Z)
\]

Here, `clip` ensures that the quantized value stays inside the valid integer range.

## 12.2 Worked Example: Asymmetric Quantization

Original range:

\[
X_{\min}=-20
\]

\[
X_{\max}=1000
\]

Target UINT8 range:

\[
Q_{\min}=0
\]

\[
Q_{\max}=255
\]

### Step 1: Calculate Scale

\[
S =
\frac{1000-(-20)}{255-0}
\]

\[
S=\frac{1020}{255}
\]

\[
\boxed{S=4}
\]

### Step 2: Calculate Zero Point

Formula:

\[
Z =
Q_{\min}-\frac{X_{\min}}{S}
\]

Putting the values:

\[
Z=0-\frac{-20}{4}
\]

\[
Z=0+5
\]

\[
\boxed{Z=5}
\]

This means:

```text
Original Value -20 maps to UINT8 value 0.
Original Value 0 maps to UINT8 value 5.
Original Value 1000 maps to UINT8 value 255.
```

### Step 3: Quantize a Value

Suppose:

\[
x=100
\]

Formula:

\[
q =
\text{round}\left(\frac{x}{S}\right)+Z
\]

\[
q =
\text{round}\left(\frac{100}{4}\right)+5
\]

\[
q=25+5
\]

\[
\boxed{q=30}
\]

### Step 4: Dequantization

\[
\hat{x}=S(q-Z)
\]

\[
\hat{x}=4(30-5)
\]

\[
\hat{x}=100
\]

The original value is recovered exactly in this particular example.

### Important Note

The Zero Point is calculated using the mapping formula.

It is not simply an arbitrary number added to the original value.

---

# 13. Symmetric vs Asymmetric Quantization

| Feature | Symmetric Quantization | Asymmetric Quantization |
|---|---|---|
| Distribution | Typically centered around zero | Can be shifted away from zero |
| Zero Point | Usually 0 for signed symmetric formats | Can be non-zero |
| Scale | Based on maximum absolute value | Based on minimum and maximum values |
| Common Use | Neural network weights | Activations with shifted distributions |
| Complexity | Generally simpler | Requires Zero Point handling |

### Which One Should We Use?

It depends on the distribution of the original values and the hardware/kernel implementation.

- Symmetric quantization is commonly used for weights.
- Asymmetric quantization can be useful for activations that are not centered around zero.

### Important: Batch Normalization

Batch Normalization is a technique used in Deep Learning to normalize activations during training.

It helps stabilize training by normalizing values using batch statistics.

However:

**Batch Normalization is not itself a symmetric quantization technique.**

It can help produce activation distributions that are more suitable for certain quantization schemes, but it does not perform quantization.

---

# 14. What is Post-Training Quantization (PTQ)?

PTQ stands for Post-Training Quantization.

It means applying quantization to an already trained model without performing another training process to update its weights.

### Workflow

```text
Pretrained Model
       |
       v
Analyze Model Weights / Activations
       |
       v
Calibration
       |
       v
Calculate Scale and Zero Point
       |
       v
Convert to Lower Precision
       |
       v
Quantized Model
```

### Step-by-Step Explanation

**Step 1: Train the Model**

First, we have an already trained model.

For example:

```text
Pretrained Llama Model
```

**Step 2: Analyze the Values**

We examine the numerical ranges of the model weights and, depending on the method, activations.

**Step 3: Calibration**

We determine suitable quantization parameters such as:
- Scale
- Zero Point

For activation calibration, representative input data is often used to observe activation ranges.

**Step 4: Quantization**

We convert the original higher-precision values into lower-precision representations.

**Step 5: Quantized Model**

Now we have a model that requires less memory.

### Advantages

- Easy to apply.
- Does not require full model retraining.
- Reduces model memory requirements.
- Useful for inference deployment.

### Disadvantages

- Can reduce model accuracy.
- Rounding introduces numerical errors.
- Some models may be sensitive to quantization.

### When Do We Use PTQ?

PTQ is useful when:
- We already have a trained model.
- We want to reduce inference memory.
- We do not want to perform another training process.
- We want to deploy models efficiently.

---

# 15. What is Quantization-Aware Training (QAT)?

QAT stands for Quantization-Aware Training.

It is a training approach in which the model is trained or fine-tuned while accounting for the effects of quantization.

Unlike basic PTQ, QAT allows the model to adapt to the numerical errors introduced by quantization.

### Why Do We Need QAT?

When we convert FP32 values into INT8 or another lower-precision format, some information is lost.

This can affect model accuracy.

QAT helps the model learn to handle these quantization effects during training.

### Workflow

```text
Pretrained Model
       |
       v
Insert Simulated Quantization
       |
       v
Fine-Tune / Train Model
       |
       v
Learn to Handle Quantization Errors
       |
       v
Convert to Actual Quantized Representation
       |
       v
Quantized Model
```

### Step-by-Step Explanation

**Step 1: Start with a Trained Model**

We take an already trained model.

**Step 2: Simulate Quantization**

We introduce operations that simulate lower-precision numerical behavior.

These are commonly called Fake Quantization operations.

**Step 3: Fine-Tuning**

We train or fine-tune the model using representative training data.

The model learns to reduce the impact of quantization errors.

**Step 4: Final Quantization**

After training, we convert the model into its intended lower-precision representation.

### Advantages

- Can preserve accuracy better than basic PTQ.
- Model can adapt to quantization errors.
- Useful when accuracy is important.

### Disadvantages

- Requires additional training.
- Requires training data.
- More computationally expensive than basic PTQ.
- More complicated to implement.

### Interview Question

**Q. What is the difference between PTQ and QAT?**

Answer:

PTQ applies quantization after model training without updating the original model weights through another training process. QAT simulates quantization during training or fine-tuning so that the model can learn to handle quantization errors before being converted into its final quantized representation.

---

# 16. PTQ vs QAT - Complete Comparison

| Feature | PTQ | QAT |
|---|---|---|
| Full Form | Post-Training Quantization | Quantization-Aware Training |
| When Applied | After training | During training or fine-tuning |
| Additional Training | Not required | Required |
| Calibration | Commonly used | Also used as part of quantization setup |
| Accuracy | May experience accuracy loss | Can better preserve accuracy |
| Complexity | Lower | Higher |
| Training Data | Not required for basic weight-only PTQ; often needed for activation calibration | Requires representative training data |
| Main Purpose | Reduce model size and inference cost | Improve accuracy under quantization |

---

# 17. Understanding Quantization Error

Quantization converts a continuous floating-point value into a limited set of discrete integer values.

Because of rounding, the reconstructed value may differ from the original value.

This difference is called Quantization Error.

Formula:

\[
\text{Quantization Error}=x-\hat{x}
\]

Where:

- \(x\) = Original value
- \(\hat{x}\) = Reconstructed value

### Example

Original value:

\[
x=250
\]

Quantized value:

\[
q=64
\]

Scale:

\[
S=3.92
\]

Reconstructed value:

\[
\hat{x}=64 \times 3.92
\]

\[
\hat{x}=250.88
\]

Quantization error:

\[
250-250.88=-0.88
\]

Absolute quantization error:

\[
|-0.88|=0.88
\]

Therefore, the reconstructed value is slightly different from the original value.

This is one of the reasons quantization can affect model accuracy.

---

# 18. Practical Python Example: Quantization

Let's implement a simple asymmetric quantization example.

```python
import numpy as np

# Original floating-point values
values = np.array(
    [-20, 100, 300, 600, 1000],
    dtype=np.float32
)

# UINT8 range
q_min = 0
q_max = 255

# Original value range
x_min = values.min()
x_max = values.max()

# Calculate scale
scale = (x_max - x_min) / (q_max - q_min)

# Calculate zero point
zero_point = round(q_min - x_min / scale)

# Quantization
quantized_values = np.clip(
    np.round(values / scale) + zero_point,
    q_min,
    q_max
).astype(np.uint8)

# Dequantization
dequantized_values = (
    quantized_values.astype(np.float32) - zero_point
) * scale

print("Original Values:", values)
print("Scale:", scale)
print("Zero Point:", zero_point)
print("Quantized Values:", quantized_values)
print("Dequantized Values:", dequantized_values)
```

### Expected Output

```text
Original Values: [-20. 100. 300. 600. 1000.]
Scale: 4.0
Zero Point: 5
Quantized Values: [  0  30  80 155 255]
Dequantized Values: [-20. 100. 300. 600. 1000.]
```

This example works without reconstruction error because all the selected values align with the scale of 4.

Real-world quantization usually introduces rounding errors.

---

# 19. Important Interview Questions and Answers

## Q1. What is Quantization?

Quantization is the process of converting higher-precision numerical values into lower-precision representations to reduce memory usage and potentially improve computational efficiency.

## Q2. Why is quantization important in LLMs?

LLMs contain billions of parameters. Storing all parameters in FP32 requires significant memory. Quantization reduces the number of bits used to represent model values, making large models easier to deploy.

## Q3. How much memory does one billion FP32 parameters require?

FP32 uses 32 bits or 4 bytes per parameter.

\[
1B \times 4 = 4GB
\]

Approximately 4 GB of weight storage is required.

## Q4. What is the difference between FP32 and FP16?

FP32 uses 32 bits with 1 sign bit, 8 exponent bits, and 23 fraction bits.

FP16 uses 16 bits with 1 sign bit, 5 exponent bits, and 10 fraction bits.

FP16 requires approximately half the storage of FP32.

## Q5. What is the difference between INT8 and UINT8?

INT8 is a signed 8-bit integer with a range of -128 to 127.

UINT8 is an unsigned 8-bit integer with a range of 0 to 255.

Both support 256 possible values.

## Q6. What is Calibration?

Calibration is the process of determining the appropriate scale and zero point to map floating-point values into a lower-precision numerical range.

## Q7. What is a Scale Factor?

Scale Factor determines the relationship between the original floating-point range and the quantized integer range.

\[
S =
\frac{X_{\max}-X_{\min}}
{Q_{\max}-Q_{\min}}
\]

## Q8. What is a Zero Point?

Zero Point determines which integer value represents zero in the original floating-point range.

It is particularly important in asymmetric quantization.

## Q9. What is Symmetric Quantization?

Symmetric quantization uses a range centered around zero. In the common signed symmetric case, the zero point is zero.

## Q10. What is Asymmetric Quantization?

Asymmetric quantization uses a non-zero zero point when necessary to map an arbitrary floating-point range into an integer range.

## Q11. Why do we use Asymmetric Quantization?

It is useful when values are not centered around zero. It allows the quantized range to use the available integer values more efficiently.

## Q12. What is PTQ?

Post-Training Quantization is the process of quantizing an already trained model without additional weight training.

## Q13. What is QAT?

Quantization-Aware Training simulates quantization effects during training or fine-tuning so the model can adapt to the errors introduced by lower precision.

## Q14. What is the difference between PTQ and QAT?

PTQ applies quantization after training, while QAT includes simulated quantization during training so the model can adapt to quantization errors.

## Q15. Does quantization affect model accuracy?

It can. Reducing numerical precision introduces rounding and representation errors. These errors may affect model predictions, although carefully selected quantization techniques can preserve accuracy well.

## Q16. Does quantization always improve inference speed?

No. It can improve speed when the hardware and inference kernels support efficient lower-precision operations. Actual performance depends on implementation and hardware.

## Q17. What is the difference between Quantization and Fine-Tuning?

Quantization reduces the precision used to represent model values, mainly to reduce memory and improve efficiency.

Fine-tuning trains an existing model further on additional data to adapt it to a particular task.

They solve different problems and can be combined.

## Q18. What is the difference between Quantization and Compression?

Compression is a broad concept that reduces the storage size of data or models.

Quantization is one technique used for model compression by reducing numerical precision.

---

# 20. Quick Revision Cheat Sheet

| Concept | Important Point |
|---|---|
| Quantization | Converting high precision to low precision |
| FP32 | 32 bits, 4 bytes |
| FP16 | 16 bits, 2 bytes |
| TF32 | 32-bit representation with reduced mantissa precision for supported computations |
| INT8 | 8 bits, -128 to 127 |
| UINT8 | 8 bits, 0 to 255 |
| Calibration | Determines quantization parameters |
| Scale | Maps original range to quantized range |
| Zero Point | Integer representation of original zero |
| Symmetric Quantization | Commonly uses zero point = 0 |
| Asymmetric Quantization | Uses a potentially non-zero zero point |
| PTQ | Quantization after training |
| QAT | Simulated quantization during training |
| Quantization Error | Difference between original and reconstructed values |

### Important Formulas

**Memory Calculation**

\[
\text{Memory (Bytes)}
=
\frac{\text{Parameters} \times \text{Bits per Parameter}}{8}
\]

**Scale Factor**

\[
S =
\frac{X_{\max}-X_{\min}}
{Q_{\max}-Q_{\min}}
\]

**Symmetric Quantization**

\[
q=\text{round}\left(\frac{x}{S}\right)
\]

**Asymmetric Zero Point**

\[
Z =
\text{round}\left(
Q_{\min}-\frac{X_{\min}}{S}
\right)
\]

**Asymmetric Quantization**

\[
q =
\text{clip}\left(
\text{round}\left(\frac{x}{S}\right)+Z,
Q_{\min},
Q_{\max}
\right)
\]

**Dequantization**

\[
\hat{x}=S(q-Z)
\]

**Quantization Error**

\[
\text{Error}=x-\hat{x}
\]

---

# 21. Final Key Takeaways

1. LLMs contain billions of parameters, so memory optimization is important.
2. Quantization reduces the number of bits used to represent model values.
3. FP32 requires 4 bytes per parameter, while FP16 requires 2 bytes.
4. INT8 and UINT8 require only 1 byte per parameter.
5. Calibration determines the scale and zero point used for quantization.
6. Symmetric quantization commonly uses a zero point of zero.
7. Asymmetric quantization uses an offset to represent values that are not centered around zero.
8. PTQ quantizes an already trained model without additional weight training.
9. QAT simulates quantization during training so the model can adapt to quantization errors.
10. Quantization reduces memory requirements but may introduce accuracy loss.
11. Quantization and Fine-Tuning are different techniques, but they can be used together.

## Main Concept to Remember

**Quantization = Lower Precision + Lower Memory Consumption + Potentially Faster Inference**

The main trade-off is between model efficiency and numerical precision.

---

**Next Topic:** LoRA (Low-Rank Adaptation) - Understanding how we can fine-tune large language models efficiently without updating all model parameters.