# Partition Equal Subset Sum

## 1. Problem Statement

Given an array of positive integers `nums`, determine whether we can divide the array into two subsets such that the sum of both subsets is equal.

Each element can belong to only one subset.

Return `True` if such a partition is possible; otherwise, return `False`.

**Example 1:**

```python
nums = [1, 5, 11, 5]

Output: True
```

**Explanation:**

The total sum is:

```python
Sum = 1 + 5 + 11 + 5 = 22
```

To divide the array into two equal subsets:

```python
target = 22 // 2 = 11
```

We can create two subsets:

```text
Subset 1 = [11]
Subset 2 = [1, 5, 5]

Sum of Subset 1 = 11
Sum of Subset 2 = 11
```

Therefore, the answer is `True`.

**Example 2:**

```python
nums = [1, 2, 3, 5]

Output: False
```

**Explanation:**

```python
Sum = 1 + 2 + 3 + 5 = 11
```

Since the total sum is odd, we cannot divide it into two equal integer sums.

Therefore, the answer is `False`.

---

## 2. Approach 1: Recursion

### Intuition

The main idea is to divide the total sum into two equal parts.

If the total sum is `Sum`, then each subset must have:

\[
target = \frac{Sum}{2}
\]

Instead of finding both subsets, we only need to check whether any subset has a sum equal to `target`.

If one subset has a sum of `target`, the remaining elements will automatically have the same sum.

Now, for every element, we have two choices:

1. Include the current element in our subset.
2. Exclude the current element from our subset.

This follows the **Include / Exclude pattern**.

### Step 1: Check Whether Total Sum Is Even

```python
Sum = sum(nums)

if Sum & 1 == 1:
    return False
```

If the total sum is odd, equal partitioning is impossible.

We use bitwise AND:

```python
Sum & 1
```

- If the result is `1`, the number is odd.
- If the result is `0`, the number is even.

### Step 2: Calculate Target

```python
target = Sum // 2
```

We only need to find whether a subset exists whose sum is equal to `target`.

### Variables Used

| Variable | Meaning |
|---|---|
| `nums` | Input array |
| `target` | Sum we need to achieve |
| `index` | Current element being considered |
| `inc` | Result when including the current element |
| `exc` | Result when excluding the current element |

### Base Cases

**Case 1: Target becomes negative**

```python
if target < 0:
    return False
```

If the target becomes negative, we have exceeded the required sum.

Therefore, this path is invalid.

**Case 2: All elements are processed**

```python
if index == len(nums):
    return False
```

If we have processed all elements and still haven't achieved the target, no valid subset exists along this path.

**Case 3: Target becomes zero**

```python
if target == 0:
    return True
```

If the target becomes zero, we have successfully found a subset with the required sum.

We can immediately return `True`.

### Code

```python
def solve(self, nums, target, index):

    # Base Cases
    if target < 0 or index == len(nums):
        return False

    if target == 0:
        return True

    # Include
    inc = self.solve(
        nums, target - nums[index], index + 1
    )

    # Exclude
    exc = self.solve(
        nums, target, index + 1
    )

    return inc or exc
```

### Understanding Include and Exclude

**1. Include the current element**

```python
inc = self.solve(
    nums, target - nums[index], index + 1
)
```

When we include the current element:

- Subtract its value from the target.
- Move to the next index.
- Check whether the remaining elements can achieve the remaining target.

**2. Exclude the current element**

```python
exc = self.solve(
    nums, target, index + 1
)
```

When we exclude the current element:

- Target remains unchanged.
- Move to the next index.
- Check whether the remaining elements can achieve the same target.

Finally:

```python
return inc or exc
```

If either choice gives a valid subset, we return `True`.

### Recursion Tree

Consider:

```python
nums = [1, 5, 11, 5]
target = 11
```

Starting state:

```python
index = 0
target = 11
```

At every index, we explore Include and Exclude choices.

```text
                       (target=11, index=0)
                         /             \
                      INC               EXC
                       /                 \
              (target=10, index=1)   (target=11, index=1)
                  /       \              /       \
                INC       EXC          INC       EXC
                 |         |            |         |
          (target=5)   (target=10)  (target=6)  (target=11)
                 |
                ...
                 |
          Eventually target = 0
                 |
               True
```

One successful path is:

```text
Start: target = 11

Include 1  -> target = 10
Exclude 5  -> target = 10
Include 11 -> target = -1 (invalid)
```

That path fails.

Another successful path is:

```text
Start: target = 11

Exclude 1  -> target = 11
Exclude 5  -> target = 11
Include 11 -> target = 0
```

We have successfully found a subset `[11]`.

Therefore, the answer is `True`.

### Complexity Analysis

- **Time Complexity:** `O(2^N)` because every element has two choices: include or exclude.
- **Auxiliary Space:** `O(N)` for the recursion stack.

---

## 3. Approach 2: Memoization (Top-Down DP)

### Why Memoization?

In recursion, the same subproblems can be calculated multiple times.

A subproblem is identified by two changing variables:

- `target`
- `index`

For example, we might reach the same `(target, index)` state through different Include / Exclude paths.

Instead of calculating that state repeatedly, we store its result in a DP array.

### DP State

```python
dp[target][index]
```

**Meaning:**

`dp[target][index]` tells us whether we can achieve the given `target` using the elements starting from `index`.

Since two variables change, we need a **2D DP array**.

### DP Array Creation

```python
n = len(nums)

dp = [[-1 for _ in range(n + 1)] for _ in range(target + 1)]
```

- Rows represent target values from `0` to `target`.
- Columns represent indices from `0` to `n`.
- `-1` means the state has not been calculated yet.
- `True` means the target can be achieved.
- `False` means the target cannot be achieved.

### Code

```python
def solveMem(self, nums, target, index, dp):

    # Base Cases
    if target < 0 or index == len(nums):
        return False

    if target == 0:
        return True

    # Check if answer already exists
    if dp[target][index] != -1:
        return dp[target][index]

    # Include
    inc = self.solveMem(
        nums, target - nums[index], index + 1, dp
    )

    # Exclude
    exc = self.solveMem(
        nums, target, index + 1, dp
    )

    # Store answer
    dp[target][index] = inc or exc

    return dp[target][index]
```

### Understanding Important Lines

**1. Check whether the answer already exists**

```python
if dp[target][index] != -1:
    return dp[target][index]
```

If we have already calculated this state, return its stored answer.

**2. Calculate Include and Exclude**

```python
inc = self.solveMem(
    nums, target - nums[index], index + 1, dp
)

exc = self.solveMem(
    nums, target, index + 1, dp
)
```

We use the same Include / Exclude logic as normal recursion.

**3. Store the result**

```python
dp[target][index] = inc or exc
```

We store whether either choice can achieve the target.

### Calling Memoization

```python
def canPartition(self, nums):

    Sum = sum(nums)

    if Sum & 1 == 1:
        return False

    target = Sum // 2
    n = len(nums)

    dp = [[-1 for _ in range(n + 1)] for _ in range(target + 1)]

    return self.solveMem(nums, target, 0, dp)
```

### Complexity Analysis

- **Time Complexity:** `O(N × Target)`
- **Space Complexity:** `O(N × Target)` for the DP array.
- **Auxiliary Recursion Stack:** `O(N)`.

There are at most `(Target + 1) × N` meaningful states, and each state is calculated at most once.

---

## 4. Approach 3: Tabulation (Bottom-Up DP)

### Why Tabulation?

In Memoization, we start from the original problem and recursively solve smaller subproblems.

In Tabulation, we start from the base cases and build the DP table iteratively.

This removes recursion overhead.

### DP State

We use:

```python
dp[target][index]
```

Meaning:

Can we achieve the given target using elements from `index` to the end of the array?

### Step 1: Create DP Array

```python
n = len(nums)

dp = [[False for _ in range(n + 1)] for _ in range(target + 1)]
```

Here:

- Rows represent target values from `0` to `target`.
- Columns represent indices from `0` to `n`.
- Initially, all states are `False`.

### Step 2: Analyze Base Case

From recursion:

```python
if target == 0:
    return True
```

If the target is zero, we have successfully found the required subset.

We convert this into tabulation:

```python
for col in range(n + 1):
    dp[0][col] = True
```

**Why?**

For every index, if the required target is zero, we can achieve it by selecting no additional elements.

Therefore, the entire first row is `True`.

The last column represents `index == n`, meaning no elements are left.

For positive targets, the answer must be `False`. Since the DP array is already initialized with `False`, we do not need to initialize that column separately.

### Step 3: Fill the DP Table

```python
for t in range(1, target + 1):

    for i in range(n - 1, -1, -1):

        inc = False

        if t - nums[i] >= 0:
            inc = dp[t - nums[i]][i + 1]

        exc = dp[t][i + 1]

        dp[t][i] = inc or exc
```

We iterate:

- `t` from `1` to `target`.
- `i` from `n-1` to `0`.

**Include transition:**

```python
if t - nums[i] >= 0:
    inc = dp[t - nums[i]][i + 1]
```

If the current element does not exceed the target:

- Subtract its value from the target.
- Move to the next index.
- Check whether the remaining target can be achieved.

**Exclude transition:**

```python
exc = dp[t][i + 1]
```

If we exclude the current element:

- Target remains unchanged.
- Move to the next index.

**Store the result:**

```python
dp[t][i] = inc or exc
```

If either choice is successful, the current state is `True`.

### Complete Code

```python
def solveTab(self, nums, target):

    n = len(nums)

    # Step 1: Create DP array
    dp = [[False for _ in range(n + 1)] for _ in range(target + 1)]

    # Step 2: Analyze base case
    for col in range(n + 1):
        dp[0][col] = True

    # Step 3: Fill DP table
    for t in range(1, target + 1):

        for i in range(n - 1, -1, -1):

            inc = False

            if t - nums[i] >= 0:
                inc = dp[t - nums[i]][i + 1]

            exc = dp[t][i + 1]

            dp[t][i] = inc or exc

    return dp[target][0]
```

### Why Return `dp[target][0]`?

Our original problem asks whether we can achieve the target using the entire array.

Therefore:

- `target` represents the required subset sum.
- `0` represents the first index, meaning all array elements are available.

So the final answer is:

```python
return dp[target][0]
```

### Complexity Analysis

- **Time Complexity:** `O(N × Target)`
- **Space Complexity:** `O(N × Target)`
- No recursion stack is required.

---

## 5. Approach 4: Space Optimization (Active Solution)

### Intuition

Look closely at our Tabulation transitions:

```python
inc = dp[t - nums[i]][i + 1]

exc = dp[t][i + 1]

dp[t][i] = inc or exc
```

To calculate the current index `i`, we only need the results from the next index `i + 1`.

We do not need the entire 2D DP table.

Therefore, we can replace it with two 1D arrays:

- `next`
- `curr`

### Variables Used

| Variable | Meaning |
|---|---|
| `next` | Stores answers for the next index (`i + 1`) |
| `curr` | Stores answers for the current index (`i`) |
| `t` | Current target value |
| `inc` | Result when including the current element |
| `exc` | Result when excluding the current element |

### Code

```python
def solveTabSO(self, nums, target):

    n = len(nums)

    # Step 1: Create two 1D arrays
    curr = [False] * (target + 1)
    next = [False] * (target + 1)

    # Step 2: Analyze base case
    next[0] = True

    # Step 3: Fill DP arrays
    for i in range(n - 1, -1, -1):

        for t in range(1, target + 1):

            # Include
            inc = False

            if t - nums[i] >= 0:
                inc = next[t - nums[i]]

            # Exclude
            exc = next[t]

            curr[t] = inc or exc

        # Shift current array into next array
        next = curr[:]

    return next[target]
```

### Understanding the Important Parts

**1. Create two arrays**

```python
curr = [False] * (target + 1)
next = [False] * (target + 1)
```

Both arrays store Boolean answers for different target values.

**2. Initialize the base case**

```python
next[0] = True
```

A target of zero is always achievable by selecting no elements.

We initialize `next` because it represents the state after the last element has been processed.

**3. Include condition**

```python
if t - nums[i] >= 0:
    inc = next[t - nums[i]]
```

When including the current element:

- Reduce the target by its value.
- Use the result from the next index.

**4. Exclude condition**

```python
exc = next[t]
```

When excluding the current element:

- Target remains unchanged.
- We use the result from the next index.

**5. Store the result**

```python
curr[t] = inc or exc
```

If either Include or Exclude gives a valid answer, the current target is achievable.

**6. Shift arrays**

```python
next = curr[:]
```

After processing the current index, its answers become the next array for the following iteration.

We use `curr[:]` to create a copy of the list.

This prevents both variables from pointing to the same list.

### Why Does `next[0] = True` Work?

In the 2D DP table, we initialized:

```python
for col in range(n + 1):
    dp[0][col] = True
```

This means every index has a `True` answer when the target is zero.

In the space-optimized version, we only need to initialize:

```python
next[0] = True
```

This is enough because after every iteration:

```python
next = curr[:]
```

The `curr[0]` value remains `False` in the original implementation because the loop starts from `t = 1`.

**Important correction:** To preserve the entire base-case row during every iteration, initialize `curr[0] = True` before processing each index. Otherwise, after the first shift, `next[0]` becomes `False`, and the optimized implementation can produce incorrect results for some inputs.

The corrected implementation is:

```python
def solveTabSO(self, nums, target):

    n = len(nums)

    curr = [False] * (target + 1)
    next = [False] * (target + 1)

    # Base case: target 0 is always achievable
    next[0] = True

    for i in range(n - 1, -1, -1):

        # Preserve the base case for the current index
        curr[0] = True

        for t in range(1, target + 1):

            inc = False

            if t - nums[i] >= 0:
                inc = next[t - nums[i]]

            exc = next[t]

            curr[t] = inc or exc

        next = curr[:]

    return next[target]
```

### Dry Run

Consider:

```python
nums = [1, 5, 11, 5]
target = 11
```

Initially:

```python
curr = [False] * 12
next = [False] * 12

next[0] = True
```

We process the array backwards.

### Iteration 1: `i = 3`

```python
nums[i] = 5
```

We can achieve target `5` by including this element.

After processing:

```python
next = [
    True, False, False, False, False, True,
    False, False, False, False, False, False
]
```

### Iteration 2: `i = 2`

```python
nums[i] = 11
```

We can achieve target `11` by including this element.

We can also achieve target `5` using the previous result.

After processing:

```python
next[5] = True
next[11] = True
```

### Iteration 3: `i = 1`

```python
nums[i] = 5
```

Now we can achieve:

- Target `5` using the current element.
- Target `10` using the current element and the previous available `5`.
- Target `11` using the previously available `11`.

### Iteration 4: `i = 0`

```python
nums[i] = 1
```

We can still achieve target `11` using the existing subset `[11]`.

Therefore:

```python
next[11] = True
```

### Final Answer

```python
return next[target]

Output: True
```

### Complexity Analysis

- **Time Complexity:** `O(N × Target)`
- **Space Complexity:** `O(Target)`

We reduced space from `O(N × Target)` to `O(Target)`.

---

## 6. Comparison of All Four Approaches

| Approach | Method | Time Complexity | Space Complexity |
|---|---|---|---|
| Recursion | `solve` | `O(2^N)` | `O(N)` stack |
| Memoization | `solveMem` | `O(N × Target)` | `O(N × Target)` + `O(N)` stack |
| Tabulation | `solveTab` | `O(N × Target)` | `O(N × Target)` |
| **Space Optimization** | **`solveTabSO`** | **`O(N × Target)`** | **`O(Target)`** |

---

## 7. Important Interview Concepts

1. This problem follows the **Subset Sum / Include-Exclude pattern**.
2. First calculate the total sum of the array.
3. If the total sum is odd, equal partitioning is impossible.
4. Otherwise, our target becomes `Sum // 2`.
5. We only need to find whether a subset with this target sum exists.
6. Two variables change in recursion: `target` and `index`.
7. Therefore, Memoization initially requires a 2D DP array.
8. The base case `target == 0` returns `True`.
9. In Tabulation, `dp[0][i] = True` for every index.
10. In Space Optimization, we only need the next index's results, so we use two 1D arrays.
11. Space Optimization reduces space from `O(N × Target)` to `O(Target)`.

---

## 8. Common Mistakes

### Mistake 1: Not Checking Whether the Total Sum Is Even

Incorrect:

```python
target = sum(nums) // 2
```

Correct:

```python
Sum = sum(nums)

if Sum & 1 == 1:
    return False

target = Sum // 2
```

An odd total sum can never be divided into two equal integer sums.

### Mistake 2: Forgetting the Target Zero Base Case

```python
if target == 0:
    return True
```

A target of zero means we have successfully found the required subset.

### Mistake 3: Not Checking Negative Target

```python
if target < 0:
    return False
```

With positive numbers, once the target becomes negative, that path cannot produce a valid subset.

### Mistake 4: Incorrect DP Dimensions

For Memoization and Tabulation:

```python
dp = [[False for _ in range(n + 1)] for _ in range(target + 1)]
```

We need:

- `target + 1` rows.
- `n + 1` columns.

### Mistake 5: Forgetting the Base Case During Space Optimization

Incorrect:

```python
next[0] = True

for i in range(n - 1, -1, -1):
    for t in range(1, target + 1):
        ...
    next = curr[:]
```

The first shift can overwrite `next[0]` with `False` because `curr[0]` was never set to `True`.

Correct:

```python
for i in range(n - 1, -1, -1):

    curr[0] = True

    for t in range(1, target + 1):
        ...

    next = curr[:]
```

### Mistake 6: Confusing 0/1 Knapsack with Unbounded Knapsack

In this problem, every element can be selected at most once.

Therefore, after including an element, we move to the next index:

```python
index + 1
```

In a 1D space-optimized implementation, this is usually represented by iterating the target backwards. The backwards iteration prevents using the same element multiple times.

---

## 9. Final Implementation

This is the corrected space-optimized solution:

```python
class Solution:

    def solveTabSO(self, nums, target):

        n = len(nums)

        curr = [False] * (target + 1)
        next = [False] * (target + 1)

        # Base case
        next[0] = True

        for i in range(n - 1, -1, -1):

            curr[0] = True

            for t in range(1, target + 1):

                inc = False

                if t - nums[i] >= 0:
                    inc = next[t - nums[i]]

                exc = next[t]

                curr[t] = inc or exc

            next = curr[:]

        return next[target]

    def canPartition(self, nums: list[int]) -> bool:

        Sum = sum(nums)

        if Sum & 1 == 1:
            return False

        target = Sum // 2

        return self.solveTabSO(nums, target)
```

**Note:** This solution assumes non-negative integers, as in the standard problem constraints.

---

## 10. Revision Summary

| Concept | Remember |
|---|---|
| Problem Pattern | Subset Sum / Include-Exclude |
| Problem Type | Boolean DP |
| Changing Variables | `target`, `index` |
| First Check | Total sum must be even |
| Target | `Sum // 2` |
| Base Case 1 | `target == 0` → `True` |
| Base Case 2 | `index == n` → `False` if target is still positive |
| Include Transition | `dp[target - nums[index]][index + 1]` |
| Exclude Transition | `dp[target][index + 1]` |
| Final Answer (Tabulation) | `dp[target][0]` |
| Final Answer (Space Optimization) | `next[target]` |
| Optimized Time | `O(N × Target)` |
| Optimized Space | `O(Target)` |

**Pattern Recognition:**

Whenever a problem asks whether we can select some elements from an array to achieve a particular sum, think about the **Subset Sum pattern**.

For each element, we have two choices:

- Include it.
- Exclude it.

If the problem asks to divide an array into two equal-sum subsets, first check whether the total sum is even, then convert it into a Subset Sum problem with `target = Sum // 2`.