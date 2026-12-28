# Painting the Fence (Count Ways to Paint N Posts)

## 1. Problem Statement

Given `n` fence posts and `k` different colors, find the number of ways to paint all the posts such that **no more than two adjacent posts have the same color**.

In other words:
- Two adjacent posts can have the same color.
- Three consecutive posts cannot have the same color.

**Example 1:**

```python
n = 3
k = 2

Output: 6
```

**Explanation:**

We have 3 posts and 2 colors: Red (R) and Blue (B).

Valid combinations:

```text
RRB
RBR
RBB
BRR
BRB
BBR
```

Invalid combinations:

```text
RRR
BBB
```

Three consecutive posts cannot have the same color.

Therefore, the answer is `6`.

---

## 2. Approach 1: Recursion

### Intuition

We need to count all possible ways to paint `n` posts using `k` colors, with the condition that no three consecutive posts have the same color.

Instead of considering every possible color combination directly, we observe the last posts.

For every new post, there are two possible situations:

1. The last two posts have different colors.
2. The last two posts have the same color.

This gives us the following recurrence:

\[
f(n) = (k-1) \times (f(n-1) + f(n-2))
\]

### Base Cases

**Case 1: Only one post**

```python
if n == 1:
    return k
```

We have `k` choices for painting one post.

Therefore:

\[
f(1) = k
\]

**Case 2: Two posts**

```python
if n == 2:
    return k + k * (k - 1)
```

There are two possibilities:

- Both posts have the same color: `k` choices.
- Both posts have different colors: `k * (k - 1)` choices.

Therefore:

\[
f(2) = k + k(k-1)
\]

Simplifying:

\[
f(2) = k^2
\]

### Understanding the Recurrence

For `n` posts, we consider two cases.

**Case 1: Last two posts have different colors**

We can first paint `n-1` posts in any valid way.

For the last post, we have `k-1` choices because its color must be different from the previous post.

```python
case1 = (k - 1) * solveRec(n - 1, k)
```

**Case 2: Last two posts have the same color**

We first paint `n-2` posts in any valid way.

Now, we paint the last two posts with the same color.

Their color must be different from the last existing post. Otherwise, we would create three consecutive posts with the same color.

We have `k-1` choices for this color.

```python
case2 = (k - 1) * solveRec(n - 2, k)
```

Combining both cases:

\[
f(n) = (k-1)f(n-1) + (k-1)f(n-2)
\]

Taking common:

\[
\boxed{f(n) = (k-1)(f(n-1)+f(n-2))}
\]

### Code

```python
def solveRec(self, n, k):

    if n == 1:
        return k

    if n == 2:
        return k + k * (k - 1)

    ans = (k - 1) * (
        self.solveRec(n - 1, k) +
        self.solveRec(n - 2, k)
    )

    return ans
```

### Recursion Tree

Consider:

```python
n = 4
k = 2
```

Our recurrence is:

```python
f(n) = (k - 1) * (f(n - 1) + f(n - 2))
```

Recursion tree:

```text
                  f(4)
                 /    \
              f(3)    f(2)
             /   \
          f(2)   f(1)
```

Base cases:

```python
f(1) = 2
f(2) = 2 + 2 * (2 - 1) = 4
```

Now:

```python
f(3) = (2 - 1) * (4 + 2)
     = 6
```

Finally:

```python
f(4) = (2 - 1) * (6 + 4)
     = 10
```

**Answer:**

```python
Output: 10
```

### Complexity Analysis

- **Time Complexity:** `O(2^N)` approximately, because each recursive call can generate two more calls.
- **Auxiliary Space:** `O(N)` for the recursion stack.

---

## 3. Approach 2: Memoization (Top-Down DP)

### Why Memoization?

In recursion, the same subproblems can be calculated multiple times.

For example:

```text
                  f(5)
                 /    \
              f(4)    f(3)
             /   \    /   \
           f(3) f(2) f(2) f(1)
```

Notice that `f(3)` and `f(2)` are calculated more than once.

We can avoid this repeated work by storing the answers in a DP array.

### DP State

```python
dp[n]
```

**Meaning:**

`dp[n]` stores the number of valid ways to paint `n` posts.

Only one variable changes in our recursive function: `n`.

Therefore, we need a **1D DP array**.

### DP Array Creation

```python
dp = [-1] * (n + 1)
```

- `dp[i]` stores the answer for `i` posts.
- `-1` means that the subproblem has not been calculated yet.

### Code

```python
def solveMem(self, n, k, dp):

    if n == 1:
        return k

    if n == 2:
        return k + k * (k - 1)

    # Check if answer already exists
    if dp[n] != -1:
        return dp[n]

    # Calculate and store answer
    dp[n] = (k - 1) * (
        self.solveMem(n - 1, k, dp) +
        self.solveMem(n - 2, k, dp)
    )

    return dp[n]
```

### Understanding Important Lines

**1. Check whether the answer is already calculated**

```python
if dp[n] != -1:
    return dp[n]
```

If the answer is already available, return it directly instead of calculating it again.

**2. Calculate the answer**

```python
dp[n] = (k - 1) * (
    self.solveMem(n - 1, k, dp) +
    self.solveMem(n - 2, k, dp)
)
```

We use the same recurrence as recursion.

**3. Store and return the answer**

```python
return dp[n]
```

Now, whenever the same state is requested again, we can reuse its stored answer.

### Calling Memoization

```python
def countWays(self, n, k):

    dp = [-1] * (n + 1)

    return self.solveMem(n, k, dp)
```

### Complexity Analysis

- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(N)` for the DP array.
- **Auxiliary Recursion Stack:** `O(N)`.

Every state is calculated at most once.

---

## 4. Approach 3: Tabulation (Bottom-Up DP)

### Why Tabulation?

In Memoization, we start from the original problem and recursively solve smaller subproblems.

In Tabulation, we solve the smaller subproblems first and use their results to calculate bigger subproblems.

This removes recursion overhead.

### Step 1: Create DP Array

```python
dp = [-1] * (n + 1)
```

We create a 1D DP array because only `n` changes in our recurrence.

### Step 2: Initialize Base Cases

From recursion:

```python
if n == 1:
    return k

if n == 2:
    return k + k * (k - 1)
```

We convert these base cases into DP initialization:

```python
dp[1] = k
dp[2] = k + k * (k - 1)
```

### Step 3: Apply the Recurrence

Our recurrence is:

\[
dp[i] = (k-1)(dp[i-1]+dp[i-2])
\]

We start the loop from `3` because the answers for `1` and `2` are already initialized.

```python
for i in range(3, n + 1):
    dp[i] = (k - 1) * (dp[i - 1] + dp[i - 2])
```

### Complete Code

```python
def solveTab(self, n, k):

    if n == 1:
        return k

    dp = [-1] * (n + 1)

    # Base cases
    dp[1] = k
    dp[2] = k + k * (k - 1)

    # Build DP table
    for i in range(3, n + 1):
        dp[i] = (k - 1) * (dp[i - 1] + dp[i - 2])

    return dp[n]
```

### Dry Run

Consider:

```python
n = 4
k = 2
```

**Step 1: Initialize DP**

```python
dp = [-1, 2, 4, -1, -1]
```

Because:

```python
dp[1] = 2

dp[2] = 2 + 2 * (2 - 1)
      = 4
```

**Step 2: Calculate `dp[3]`**

```python
dp[3] = (2 - 1) * (dp[2] + dp[1])

dp[3] = 1 * (4 + 2)

dp[3] = 6
```

DP:

```python
dp = [-1, 2, 4, 6, -1]
```

**Step 3: Calculate `dp[4]`**

```python
dp[4] = (2 - 1) * (dp[3] + dp[2])

dp[4] = 1 * (6 + 4)

dp[4] = 10
```

Final DP:

```python
dp = [-1, 2, 4, 6, 10]
```

### Final Answer

```python
return dp[n]

Output: 10
```

### Complexity Analysis

- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(N)`
- No recursion stack is required.

---

## 5. Approach 4: Space Optimization

### Intuition

Look at our Tabulation recurrence:

```python
dp[i] = (k - 1) * (dp[i - 1] + dp[i - 2])
```

To calculate the current answer, we only need:

- `dp[i - 1]`
- `dp[i - 2]`

We do not need the entire DP array.

Therefore, we can replace the DP array with two variables.

### Variables Used

| Variable | Meaning |
|---|---|
| `prev2` | Stores the answer for `i - 2` |
| `prev1` | Stores the answer for `i - 1` |
| `curr` | Stores the answer for the current `i` |

### Code

```python
def solveSP(self, n, k):

    if n == 1:
        return k

    # Base cases
    prev2 = k
    prev1 = k + k * (k - 1)

    # Calculate answers from 3 to n
    for i in range(3, n + 1):

        curr = (k - 1) * (prev1 + prev2)

        # Shift variables
        prev2 = prev1
        prev1 = curr

    return prev1
```

### Understanding the Important Parts

**1. Initialize previous two answers**

```python
prev2 = k
prev1 = k + k * (k - 1)
```

These represent our base cases:

```python
prev2 = f(1)
prev1 = f(2)
```

**2. Calculate the current answer**

```python
curr = (k - 1) * (prev1 + prev2)
```

This is the same recurrence:

\[
f(i) = (k-1)(f(i-1)+f(i-2))
\]

**3. Shift the variables**

```python
prev2 = prev1
prev1 = curr
```

After calculating the current answer:

- The old `prev1` becomes the new `prev2`.
- The new `curr` becomes the new `prev1`.

This allows us to calculate the next state without storing the complete DP array.

### Dry Run

Consider:

```python
n = 4
k = 2
```

Initially:

```python
prev2 = 2
prev1 = 4
```

**Iteration 1: `i = 3`**

```python
curr = (2 - 1) * (4 + 2)

curr = 6
```

Shift:

```python
prev2 = 4
prev1 = 6
```

**Iteration 2: `i = 4`**

```python
curr = (2 - 1) * (6 + 4)

curr = 10
```

Shift:

```python
prev2 = 6
prev1 = 10
```

Final answer:

```python
return prev1

Output: 10
```

### Complexity Analysis

- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(1)`

We reduced space from `O(N)` to `O(1)`.

---

## 6. Comparison of All Four Approaches

| Approach | Method | Time Complexity | Space Complexity |
|---|---|---|---|
| Recursion | `solveRec` | `O(2^N)` | `O(N)` stack |
| Memoization | `solveMem` | `O(N)` | `O(N)` + `O(N)` stack |
| Tabulation | `solveTab` | `O(N)` | `O(N)` |
| **Space Optimization** | **`solveSP`** | **`O(N)`** | **`O(1)`** |

---

## 7. Important Interview Concepts

1. This problem follows a **1D DP pattern**.
2. We have only one changing variable: `n`.
3. The problem can be divided into two cases based on the last two posts.
4. The recurrence is:

   ```python
   dp[n] = (k - 1) * (dp[n - 1] + dp[n - 2])
   ```

5. Base cases:

   ```python
   dp[1] = k
   dp[2] = k + k * (k - 1)
   ```

6. In Memoization, we store answers in `dp[n]`.
7. In Tabulation, we calculate answers from smaller values of `n` to larger values.
8. In Space Optimization, only the previous two answers are required.
9. Space Optimization reduces auxiliary space from `O(N)` to `O(1)`.

---

## 8. Common Mistakes

### Mistake 1: Forgetting the `k - 1` Factor

Incorrect:

```python
ans = k * (solve(n - 1, k) + solve(n - 2, k))
```

Correct:

```python
ans = (k - 1) * (solve(n - 1, k) + solve(n - 2, k))
```

We use `k - 1` because the newly selected color must be different from the adjacent existing color in each of the two cases.

### Mistake 2: Wrong Base Case for Two Posts

Incorrect:

```python
if n == 2:
    return k
```

Correct:

```python
if n == 2:
    return k + k * (k - 1)
```

For two posts, both same-color and different-color combinations are valid.

### Mistake 3: Starting Tabulation from the Wrong Index

Incorrect:

```python
for i in range(2, n + 1):
```

Correct:

```python
for i in range(3, n + 1):
```

Because `dp[1]` and `dp[2]` are already initialized.

### Mistake 4: Incorrect Variable Shifting

Correct:

```python
prev2 = prev1
prev1 = curr
```

The previous two answers must shift forward after every iteration.

---

## 9. Final Implementation

This is the space-optimized approach used in the submitted solution:

```python
class Solution:

    def solveSP(self, n, k):

        if n == 1:
            return k

        prev2 = k
        prev1 = k + k * (k - 1)

        for i in range(3, n + 1):

            curr = (k - 1) * (prev1 + prev2)

            prev2 = prev1
            prev1 = curr

        return prev1

    def countWays(self, n, k):

        return self.solveSP(n, k)
```

**Note:** The original `countWays()` code creates a `dp` array even though the active solution uses Space Optimization. That array is unnecessary and has been removed.

Also, this implementation assumes `n >= 1`. If the problem requires handling `n = 0`, that case should be defined separately. Some platforms also require the answer modulo a given number; apply the required modulo to the recurrence if specified.

---

## 10. Revision Summary

| Concept | Remember |
|---|---|
| Problem Pattern | 1D DP |
| Problem Type | Counting Ways |
| Changing Variable | `n` |
| Base Case 1 | `f(1) = k` |
| Base Case 2 | `f(2) = k + k(k-1)` |
| Recurrence | `f(n) = (k-1)(f(n-1)+f(n-2))` |
| Memoization State | `dp[n]` |
| Tabulation Direction | `i = 3` to `n` |
| Space Optimization | `prev1`, `prev2` |
| Optimized Time | `O(N)` |
| Optimized Space | `O(1)` |

**Pattern Recognition:**

Whenever a counting problem can be divided into two cases based on the last one or two elements, check whether the answer can be expressed using previous states like `dp[n-1]` and `dp[n-2]`.

Here, the recurrence depends only on the previous two states, so we can optimize the 1D DP array into two variables.