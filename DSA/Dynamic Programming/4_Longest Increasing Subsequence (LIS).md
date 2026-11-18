# Longest Increasing Subsequence (LIS)

## 1. Problem Statement

Given an integer array `nums`, find the length of the longest strictly increasing subsequence.

A subsequence is a sequence that can be derived from an array by deleting some or no elements without changing the order of the remaining elements.

**Example 1:**

```python
Input: nums = [10, 9, 2, 5, 3, 7, 101, 18]

Output: 4
```

**Explanation:**

The longest increasing subsequence is:

```python
[2, 3, 7, 101]
```

Length = `4`

**Example 2:**

```python
Input: nums = [0, 1, 0, 3, 2, 3]

Output: 4
```

One LIS is:

```python
[0, 1, 2, 3]
```

---

## 2. Approach 1: Recursion

### Intuition

At every index, we have two choices:

1. Include the current element in our subsequence.
2. Exclude the current element from our subsequence.

However, we can include the current element only when:

- There is no previous selected element (`prev == -1`).
- OR the current element is greater than the previously selected element.

### Variables Used

| Variable | Meaning |
|---|---|
| `curr` | Index of the current element |
| `prev` | Index of the previously selected element |
| `inc` | Length obtained by including the current element |
| `exc` | Length obtained by excluding the current element |

**Important:** We use `prev = -1` to represent that no element has been selected yet.

### Code

```python
def solveRec(self, nums, curr, prev):

    # Base Case
    if curr >= len(nums):
        return 0

    # Include
    inc = 0

    if prev == -1 or nums[curr] > nums[prev]:
        inc = 1 + self.solveRec(nums, curr + 1, curr)

    # Exclude
    exc = self.solveRec(nums, curr + 1, prev)

    # Return maximum
    return max(inc, exc)
```

### Recursion Tree

For:

```python
nums = [1, 2, 3]
```

At every index, we explore include and exclude possibilities.

```text
                    (curr=0, prev=-1)
                     /             \
                  INC               EXC
                   /                 \
          (1, 0, 0)              (1, 0, -1)
           /      \               /      \
         INC      EXC            INC      EXC
          |        |              |        |
       (2,1,1)  (2,1,0)        (2,1,-1) (2,1,-1)
```

The recursion explores all possible subsequences and returns the maximum length.

### Complexity Analysis

- Time Complexity: `O(2^N)` approximately, because every element has two choices.
- Auxiliary Space: `O(N)` recursion stack.

---

## 3. Approach 2: Memoization (Top-Down DP)

### Why Memoization?

In recursion, we may calculate the same subproblem multiple times.

For example, the same combination of `curr` and `prev` can be reached through different recursive paths.

To avoid repeated calculations, we store the answers in a DP array.

### DP State

```python
dp[curr][prev + 1]
```

Meaning:

The maximum LIS length starting from index `curr`, considering the previously selected index `prev`.

### Why `prev + 1`?

The value of `prev` can be `-1`.

Python supports negative indexing, but we want to use a separate valid DP column for `prev = -1`.

Therefore, we shift the index by one.

| Previous Index | DP Column |
|---|---|
| -1 | 0 |
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |

This is why we create the DP array with `N + 1` columns.

### DP Array Creation

```python
n = len(nums)

dp = [[-1 for _ in range(n+1)] for _ in range(n+1)]
```

- Rows represent `curr`.
- Columns represent `prev + 1`.
- `-1` means the subproblem has not been calculated yet.

### Code

```python
def solveMem(self, nums, curr, prev, dp):

    # Base Case
    if curr >= len(nums):
        return 0

    # Check if already calculated
    if dp[curr][prev + 1] != -1:
        return dp[curr][prev + 1]

    # Include
    inc = 0

    if prev == -1 or nums[curr] > nums[prev]:
        inc = 1 + self.solveMem(
            nums, curr + 1, curr, dp
        )

    # Exclude
    exc = self.solveMem(
        nums, curr + 1, prev, dp
    )

    # Calculate and Store
    dp[curr][prev + 1] = max(inc, exc)

    return dp[curr][prev + 1]
```

### Why Calculate and Store?

This is one of the most important concepts in DP.

```python
dp[curr][prev + 1] = max(inc, exc)
```

We calculate the answer for the current state and store it.

If the same state occurs again, we directly return its stored answer instead of calculating it again.

### Calling Memoization

```python
def lengthOfLIS(self, nums):

    n = len(nums)

    dp = [[-1 for _ in range(n+1)] for _ in range(n+1)]

    return self.solveMem(nums, 0, -1, dp)
```

### Complexity Analysis

- Time Complexity: `O(N²)`
- Space Complexity: `O(N²)` for DP array.
- Auxiliary Recursion Stack: `O(N)`.

There are approximately `N × (N+1)` possible states, and each state is calculated only once.

---

## 4. Approach 3: Tabulation (Bottom-Up DP)

### Why Tabulation?

In Memoization, we start from the original problem and recursively solve smaller subproblems.

In Tabulation, we solve smaller subproblems first and use their answers to solve bigger problems.

### Step 1: Understand the DP State

We use the same DP state:

```python
dp[curr][prev + 1]
```

It represents the maximum increasing subsequence length starting from `curr`, given the previous selected index `prev`.

### Step 2: Create DP Array

```python
n = len(nums)

dp = [[0 for _ in range(n+1)] for _ in range(n+1)]
```

**Why initialize with 0?**

Because when `curr >= n`, no elements are left to select.

Therefore, the answer is zero.

This initialization handles our base case.

### Step 3: Understand Loop Direction

```python
for curr in range(n-1, -1, -1):
```

We iterate backwards because our recursive calls move forward:

```python
curr + 1
```

Therefore, when calculating the current row, the next row must already be calculated.

### Step 4: Understand Previous Index Loop

```python
for prev in range(curr-1, -2, -1):
```

Why?

The previous selected element must always be before the current element.

Therefore:

```python
prev = curr - 1, curr - 2, ..., 0, -1
```

We also include `-1` because initially no element is selected.

### Step 5: Include and Exclude

**Include:**

```python
inc = 0

if prev == -1 or nums[curr] > nums[prev]:
    inc = 1 + dp[curr+1][curr+1]
```

Why `dp[curr+1][curr+1]`?

When we include the current element:

- Move to the next index: `curr + 1`.
- The current index becomes the previous selected index: `curr`.
- DP column = `curr + 1`.

**Exclude:**

```python
exc = dp[curr+1][prev+1]
```

Why?

When we exclude the current element:

- Move to the next index.
- Previous selected element remains unchanged.

### Step 6: Store Maximum Answer

```python
dp[curr][prev+1] = max(inc, exc)
```

We select the maximum result from including and excluding the current element.

### Complete Code

```python
def solveTab(self, nums):

    n = len(nums)

    dp = [[0 for _ in range(n+1)] for _ in range(n+1)]

    for curr in range(n-1, -1, -1):

        for prev in range(curr-1, -2, -1):

            # Include
            inc = 0

            if prev == -1 or nums[curr] > nums[prev]:
                inc = 1 + dp[curr+1][curr+1]

            # Exclude
            exc = dp[curr+1][prev+1]

            # Store maximum
            dp[curr][prev+1] = max(inc, exc)

    return dp[0][0]
```

### Why Return `dp[0][0]`?

Our original function call is:

```python
solve(nums, 0, -1)
```

Here:

- `curr = 0`
- `prev = -1`

Our DP state is:

```python
dp[curr][prev+1]
```

Therefore:

```python
dp[0][-1+1]

dp[0][0]
```

Hence, our final answer is:

```python
return dp[0][0]
```

### Complexity Analysis

- Time Complexity: `O(N²)`
- Space Complexity: `O(N²)`

No recursion stack is required in Tabulation.

---

## 5. Dry Run: Tabulation

Consider:

```python
nums = [1, 2, 3]
```

Initially:

```python
dp = [
    [0, 0, 0, 0],
    [0, 0, 0, 0],
    [0, 0, 0, 0],
    [0, 0, 0, 0]
]
```

We process `curr` from right to left.

**Iteration 1: curr = 2**

`nums[2] = 3`

- `prev = 1`: 3 > 2, include = 1, exclude = 0. Store 1.
- `prev = 0`: 3 > 1, include = 1, exclude = 0. Store 1.
- `prev = -1`: include = 1, exclude = 0. Store 1.

**Iteration 2: curr = 1**

`nums[1] = 2`

- `prev = 0`: 2 > 1, include = 1 + dp[2][2] = 2.
- `prev = -1`: include = 1 + dp[2][2] = 2.

**Iteration 3: curr = 0**

`nums[0] = 1`

- `prev = -1`: include = 1 + dp[1][1] = 3.

Final DP answer:

```python
dp[0][0] = 3
```

Output:

```python
3
```

---

## 6. Comparison of All Three Approaches

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Recursion | O(2^N) | O(N) stack |
| Memoization | O(N²) | O(N²) + O(N) stack |
| Tabulation | O(N²) | O(N²) |

---

## 7. Important Interview Concepts

1. LIS is solved using the Include/Exclude pattern.
2. `curr` represents the current index.
3. `prev` represents the index of the previously selected element.
4. `prev = -1` means no element has been selected.
5. We use `prev + 1` to convert the negative index into a valid DP column.
6. In Memoization, we check whether a state is already calculated.
7. In Tabulation, we start from the last index because our recursive calls move forward.
8. When including an element, `prev` becomes `curr`.
9. When excluding an element, `prev` remains unchanged.
10. The final answer is `dp[0][0]`.

## 8. Common Mistakes

**Mistake 1: Forgetting `prev + 1`**

Incorrect:

```python
dp[curr][prev]
```

Correct:

```python
dp[curr][prev+1]
```

**Mistake 2: Wrong Include Transition**

Incorrect:

```python
inc = 1 + dp[curr+1][prev+1]
```

Correct:

```python
inc = 1 + dp[curr+1][curr+1]
```

Because the current element becomes the previously selected element.

**Mistake 3: Wrong Exclude Transition**

Incorrect:

```python
exc = dp[curr+1][curr+1]
```

Correct:

```python
exc = dp[curr+1][prev+1]
```

Because excluding the current element does not change the previous selected element.

**Mistake 4: Wrong Loop Direction**

Incorrect:

```python
for curr in range(n):
```

For this bottom-up implementation, we need:

```python
for curr in range(n-1, -1, -1):
```

---

## 9. Final Optimized Approach: LIS Using Binary Search

There is another approach that solves LIS in:

- Time Complexity: `O(N log N)`
- Space Complexity: `O(N)`

It uses a separate array called `tails`.

Important: `tails` does not necessarily store the actual LIS. It stores the smallest possible tail for increasing subsequences of different lengths.

```python
from bisect import bisect_left

def lengthOfLIS(self, nums):

    tails = []

    for num in nums:

        index = bisect_left(tails, num)

        if index == len(tails):
            tails.append(num)
        else:
            tails[index] = num

    return len(tails)
```

**Why use `bisect_left`?**

Because LIS requires a strictly increasing subsequence. We replace an existing element when it is greater than or equal to the current element.

---

## 10. Revision Summary

| Concept | Remember |
|---|---|
| Problem pattern | Include / Exclude |
| Current index | `curr` |
| Previous index | `prev` |
| No previous element | `prev = -1` |
| DP state | `dp[curr][prev+1]` |
| Include transition | `1 + dp[curr+1][curr+1]` |
| Exclude transition | `dp[curr+1][prev+1]` |
| Final answer | `dp[0][0]` |
| Tabulation direction | Right to Left |
| Optimized solution | Binary Search |
| Optimized complexity | `O(N log N)` |

**Most Important Learning:** Whenever you convert an Include/Exclude recursive solution into DP, identify which variables are changing. Here, both `curr` and `prev` change, so we need a 2D DP array.
