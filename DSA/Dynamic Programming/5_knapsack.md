# 0/1 Knapsack Problem

## 1. Problem Statement

Given `n` items, each having a value `val[i]` and a weight `wt[i]`, and a knapsack with maximum capacity `W`, find the **maximum total value** that can be obtained by selecting items such that their total weight does not exceed `W`.

Each item can either be:
- Included (1)
- Excluded (0)

You cannot break an item or select it more than once.

**Example 1:**

```python
W = 4
val = [1, 2, 3]
wt = [4, 5, 1]

Output: 3
```

**Explanation:**

We can select the item at index `2` because its weight is `1`, which is within the capacity of `4`.

Maximum value = `3`.

**Example 2:**

```python
W = 5
val = [10, 40, 30, 50]
wt = [5, 4, 6, 3]

Output: 50
```

**Explanation:**

We can select the item with weight `3` and value `50`. Selecting any other item along with it would exceed the capacity.

---

## 2. Approach 1: Recursion

### Intuition

At every item `index`, we have two choices:

1. Include the current item in our knapsack.
2. Exclude the current item from our knapsack.

We can include the current item only when:

```python
wt[index] <= capacity
```

We start from the last item (`index = n - 1`) and move backwards towards `index = 0`.

### Variables Used

| Variable | Meaning |
|---|---|
| `capacity` | Remaining weight capacity of the knapsack |
| `index` | Index of the current item being considered |
| `inc` | Maximum value obtained by including the current item |
| `exc` | Maximum value obtained by excluding the current item |

**Important:** At the base case (`index == 0`), only one item is left.

- If `wt[0] <= capacity`, we take `val[0]`.
- Otherwise, we return `0`.

### Code

```python
def solveUsingRec(self, val, wt, capacity, index):

    # Base Case
    if index == 0:
        if wt[0] <= capacity:
            return val[0]
        else:
            return 0

    # Include
    inc = 0
    if wt[index] <= capacity:
        inc = val[index] + self.solveUsingRec(
            val, wt, capacity - wt[index], index - 1
        )

    # Exclude
    exc = 0 + self.solveUsingRec(
        val, wt, capacity, index - 1
    )

    # Return maximum
    finalAns = max(inc, exc)
    return finalAns
```

### Understanding the Include and Exclude Choices

**1. Include the current item**

```python
inc = val[index] + self.solveUsingRec(
    val, wt, capacity - wt[index], index - 1
)
```

When we include an item:

- Add its value to our answer.
- Reduce the remaining capacity by its weight.
- Move to the previous item (`index - 1`).

**2. Exclude the current item**

```python
exc = self.solveUsingRec(
    val, wt, capacity, index - 1
)
```

When we exclude an item:

- Do not add its value.
- Capacity remains unchanged.
- Move to the previous item.

Finally, we return the maximum of both choices.

```python
return max(inc, exc)
```

### Recursion Tree

Consider:

```python
W = 4
val = [1, 2, 3]
wt = [4, 5, 1]

# Starting state:
capacity = 4
index = 2
```

At every index, we explore include and exclude possibilities.

```text
                    (capacity=4, index=2)
                     /                  \
          INC (wt=1 <= 4)               EXC
                 /                        \
        (cap=3, idx=1)              (cap=4, idx=1)
          /         \                 /         \
    Cannot INC      EXC          Cannot INC      EXC
        |             |               |            |
   (cap=3,idx=0) (cap=3,idx=0)  (cap=4,idx=0) (cap=4,idx=0)
        |             |               |            |
      Return 0      Return 0         Return 1    Return 1
```

The best choice is to include the item at index `2`.

Its value is `3`, and the remaining capacity becomes `3`. The remaining items cannot improve the answer.

Therefore:

```python
Answer = 3
```

### Complexity Analysis

- **Time Complexity:** `O(2^N)` approximately, because every item has two choices: include or exclude.
- **Auxiliary Space:** `O(N)` for the recursion stack.

---

## 3. Approach 2: Memoization (Top-Down DP)

### Why Memoization?

In recursion, we may calculate the same subproblem multiple times.

A subproblem is identified by two changing variables:

- `capacity`
- `index`

If the same `(capacity, index)` state is reached again, we do not need to calculate its answer again.

We store the calculated answers in a 2D DP array.

### DP State

```python
dp[capacity][index]
```

**Meaning:**

The maximum value obtainable using items from index `0` to `index` with the given remaining capacity.

### DP Array Creation

```python
n = len(val)

dp = [[-1 for _ in range(n)] for _ in range(W + 1)]
```

- Rows represent `capacity` (`0` to `W`).
- Columns represent `index` (`0` to `n - 1`).
- `-1` means the subproblem has not been calculated yet.

### Code

```python
def solveUsingMem(self, val, wt, capacity, index, dp):

    # Base Case
    if index == 0:
        if wt[0] <= capacity:
            return val[0]
        else:
            return 0

    # Step 1: Check if answer already exists
    if dp[capacity][index] != -1:
        return dp[capacity][index]

    # Include
    inc = 0
    if wt[index] <= capacity:
        inc = val[index] + self.solveUsingMem(
            val, wt, capacity - wt[index], index - 1, dp
        )

    # Exclude
    exc = 0 + self.solveUsingMem(
        val, wt, capacity, index - 1, dp
    )

    # Step 2: Store answer and return
    dp[capacity][index] = max(inc, exc)

    return dp[capacity][index]
```

### Why Calculate and Store?

```python
dp[capacity][index] = max(inc, exc)
```

We calculate the best value for the current `(capacity, index)` state and store it.

If the same state is reached again later, we immediately return:

```python
if dp[capacity][index] != -1:
    return dp[capacity][index]
```

This avoids repeated calculations.

### Calling Memoization

```python
def knapsack(self, W, val, wt):

    capacity = W
    n = len(val)
    index = n - 1

    # Step 1: Create DP array
    dp = [[-1 for _ in range(n)] for _ in range(W + 1)]

    # Step 2: Call recursive function
    return self.solveUsingMem(
        val, wt, capacity, index, dp
    )
```

### Complexity Analysis

- **Time Complexity:** `O(N × W)`
- **Space Complexity:** `O(N × W)` for the DP array.
- **Auxiliary Recursion Stack:** `O(N)`.

There are at most `(W + 1) × N` possible states, and each state is calculated at most once.

---

## 4. Approach 3: Tabulation (Bottom-Up DP)

### Why Tabulation?

In Memoization, we start from the original problem:

```python
(capacity=W, index=n-1)
```

Then recursively break it into smaller subproblems.

In Tabulation, we solve the base cases first and iteratively build the DP table.

This removes recursion overhead.

### Step 1: Create DP Array

```python
n = len(val)

if n == 0 or capacity == 0:
    return 0

dp = [[0 for _ in range(n)] for _ in range(capacity + 1)]
```

Here:

- Rows represent capacity from `0` to `W`.
- Columns represent items from `0` to `n - 1`.
- Initially, all values are `0`.

### Step 2: Analyze Base Case

Our recursive base case is:

```python
if index == 0:
    if wt[0] <= capacity:
        return val[0]
    else:
        return 0
```

We convert this into tabulation:

```python
for w in range(wt[0], capacity + 1):
    dp[w][0] = val[0]
```

**Why start from `wt[0]`?**

For the first item (`index = 0`), we can include it only when the available capacity is at least its weight.

For all capacities smaller than `wt[0]`, the value remains `0`.

### Step 3: Fill the DP Table

```python
for weight in range(0, capacity + 1):
    for index in range(1, n):

        # Include
        inc = 0
        if wt[index] <= weight:
            inc = val[index] + dp[weight - wt[index]][index - 1]

        # Exclude
        exc = dp[weight][index - 1]

        # Store maximum
        dp[weight][index] = max(inc, exc)
```

**Include transition:**

```python
inc = val[index] + dp[weight - wt[index]][index - 1]
```

When including the current item:

- Add its value.
- Reduce the available capacity by its weight.
- Use the answer from the previous item (`index - 1`).

**Exclude transition:**

```python
exc = dp[weight][index - 1]
```

When excluding the current item:

- Do not add its value.
- Keep the same capacity.
- Use the answer from the previous item.

Finally:

```python
dp[weight][index] = max(inc, exc)
```

### Complete Code

```python
def solveUsingTab(self, val, wt, capacity):

    n = len(val)

    if n == 0 or capacity == 0:
        return 0

    # Step 1: Create DP array
    dp = [[0 for _ in range(n)] for _ in range(capacity + 1)]

    # Step 2: Analyze base case
    for w in range(wt[0], capacity + 1):
        dp[w][0] = val[0]

    # Step 3: Fill the DP table
    for weight in range(0, capacity + 1):
        for index in range(1, n):

            inc = 0
            if wt[index] <= weight:
                inc = val[index] + dp[weight - wt[index]][index - 1]

            exc = dp[weight][index - 1]

            dp[weight][index] = max(inc, exc)

    return dp[capacity][n - 1]
```

### Why Return `dp[capacity][n - 1]`?

Our original problem asks for the maximum value using all available items with the full knapsack capacity.

Therefore:

- `capacity` represents the full available capacity.
- `n - 1` represents the last item, meaning all items have been considered.

So the final answer is:

```python
return dp[capacity][n - 1]
```

### Complexity Analysis

- **Time Complexity:** `O(N × W)`
- **Space Complexity:** `O(N × W)`
- No recursion stack is required in Tabulation.

---

## 5. Approach 4: Space Optimization (Active Solution)

### Intuition

Look closely at the transition in Tabulation:

```python
inc = val[index] + dp[weight - wt[index]][index - 1]

exc = dp[weight][index - 1]

dp[weight][index] = max(inc, exc)
```

To calculate the values for the current item (`index`), we only depend on the previous item (`index - 1`).

We do not need the entire 2D DP table.

Instead, we can use two 1D arrays of size `capacity + 1`.

### Arrays Used

| Array | Meaning |
|---|---|
| `prev` | Best values for the previous item (`index - 1`) |
| `curr` | Best values being calculated for the current item (`index`) |

### Code

```python
def solveUsingSO(self, val, wt, capacity):

    n = len(val)

    if n == 0 or capacity == 0:
        return 0

    # Step 1: Create 1D DP arrays
    prev = [0] * (capacity + 1)
    curr = [0] * (capacity + 1)

    # Step 2: Analyze base case
    for w in range(wt[0], capacity + 1):
        prev[w] = val[0]

    # Step 3: Fill the DP arrays
    for index in range(1, n):

        for weight in range(0, capacity + 1):

            # Include
            inc = 0
            if wt[index] <= weight:
                inc = val[index] + prev[weight - wt[index]]

            # Exclude
            exc = prev[weight]

            curr[weight] = max(inc, exc)

        # Shift current array into previous array
        prev = curr[:]

    return prev[capacity]
```

### Understanding the Important Parts

**1. Creating two arrays**

```python
prev = [0] * (capacity + 1)
curr = [0] * (capacity + 1)
```

Both arrays store the best possible values for different capacities.

**2. Include condition**

```python
inc = val[index] + prev[weight - wt[index]]
```

We use `prev` because the current item can only be combined with the result from previously considered items.

**3. Exclude condition**

```python
exc = prev[weight]
```

If we exclude the current item, we simply use the previous item's answer for the same capacity.

**4. Store maximum**

```python
curr[weight] = max(inc, exc)
```

We store the best answer for the current item and current capacity.

**5. Shift arrays**

```python
prev = curr[:]
```

After processing the current item, its results become the previous results for the next iteration.

We use `curr[:]` to create a copy of the list.

This prevents both variables from pointing to the same list in memory.

### Complexity Analysis

- **Time Complexity:** `O(N × W)`
- **Space Complexity:** `O(W)`

We reduced space from `O(N × W)` to `O(W)`.

---

## 6. Dry Run: Space Optimization

Consider:

```python
W = 4
val = [1, 2, 3]
wt = [4, 5, 1]
```

Initially:

```python
prev = [0, 0, 0, 0, 0]
curr = [0, 0, 0, 0, 0]
```

### After Base Case

First item:

```python
index = 0
wt[0] = 4
val[0] = 1
```

We can include this item only when capacity is at least `4`.

```python
prev = [0, 0, 0, 0, 1]
```

### Iteration 1: `index = 1`

Current item:

```python
wt[1] = 5
val[1] = 2
```

Since the item's weight is greater than the available capacity for every capacity from `0` to `4`, we cannot include it.

We can only exclude it.

```python
curr = [0, 0, 0, 0, 1]
prev = [0, 0, 0, 0, 1]
```

### Iteration 2: `index = 2`

Current item:

```python
wt[2] = 1
val[2] = 3
```

Now we calculate the answer for every capacity.

**Weight = 0**

The item cannot be included.

```python
exc = prev[0] = 0
curr[0] = 0
```

**Weight = 1**

```python
inc = 3 + prev[0] = 3
exc = prev[1] = 0

curr[1] = max(3, 0) = 3
```

**Weight = 2**

```python
inc = 3 + prev[1] = 3
exc = prev[2] = 0

curr[2] = max(3, 0) = 3
```

**Weight = 3**

```python
inc = 3 + prev[2] = 3
exc = prev[3] = 0

curr[3] = max(3, 0) = 3
```

**Weight = 4**

```python
inc = 3 + prev[3] = 3
exc = prev[4] = 1

curr[4] = max(3, 1) = 3
```

After this iteration:

```python
curr = [0, 3, 3, 3, 3]
prev = [0, 3, 3, 3, 3]
```

### Final Answer

```python
return prev[4]

Output: 3
```

The maximum value we can obtain is `3`.

---

## 7. Comparison of All Four Approaches

| Approach | Method Name | Time Complexity | Space Complexity |
|---|---|---|---|
| Recursion | `solveUsingRec` | `O(2^N)` | `O(N)` stack |
| Memoization | `solveUsingMem` | `O(N × W)` | `O(N × W)` + `O(N)` stack |
| Tabulation | `solveUsingTab` | `O(N × W)` | `O(N × W)` |
| **Space Optimization** | **`solveUsingSO`** | **`O(N × W)`** | **`O(W)`** |

---

## 8. Important Interview Concepts

1. 0/1 Knapsack follows the **Include / Exclude** pattern.
2. Two variables change in recursion: `capacity` and `index`.
3. Since two variables change, we initially need a 2D DP table.
4. Base case is `index == 0`: take `val[0]` only if `wt[0] <= capacity`.
5. Always check `if wt[index] <= capacity` before including an item.
6. In Memoization, check `dp[capacity][index] != -1` before recomputing.
7. In Tabulation, initialize column `0` for all capacities greater than or equal to `wt[0]`.
8. In Space Optimization, we only need the previous item's results, reducing space from `O(N × W)` to `O(W)`.
9. When updating `prev` from `curr`, use a copy: `prev = curr[:]`.
10. In 0/1 Knapsack, we move to `index - 1` after including an item. This ensures that the same item is not selected again.

---

## 9. Common Mistakes

### Mistake 1: Missing the Weight Check Before Including

**Incorrect:**

```python
inc = val[index] + self.solveUsingRec(
    val, wt, capacity - wt[index], index - 1
)
```

**Correct:**

```python
inc = 0

if wt[index] <= capacity:
    inc = val[index] + self.solveUsingRec(
        val, wt, capacity - wt[index], index - 1
    )
```

Always check whether the item fits before including it.

### Mistake 2: Assigning `prev = curr` Instead of Copying

**Incorrect:**

```python
prev = curr
```

Both variables now refer to the same list.

**Correct:**

```python
prev = curr[:]
```

This creates a separate copy of the list.

### Mistake 3: Forgetting the Empty Input Check

```python
if n == 0 or capacity == 0:
    return 0
```

Without checking `n == 0`, accessing `wt[0]` or `val[0]` will raise an `IndexError`.

**Note:** The early return for `capacity == 0` assumes item weights are positive. If zero-weight items are allowed, they may still contribute value even when capacity is zero.

### Mistake 4: Wrong Base Case Loop Start

**Incorrect:**

```python
for w in range(0, capacity + 1):
    dp[w][0] = val[0]
```

This incorrectly includes the first item even when its weight exceeds the available capacity.

**Correct:**

```python
for w in range(wt[0], capacity + 1):
    dp[w][0] = val[0]
```

We include the first item only when it fits.

### Mistake 5: Using the Current Item Again

In 0/1 Knapsack, after including an item, we must move to the previous item.

**Correct:**

```python
inc = val[index] + dp[weight - wt[index]][index - 1]
```

Using the same item index again can turn the problem into an Unbounded Knapsack pattern.

---

## 10. Revision Summary

| Concept | Remember |
|---|---|
| Problem Pattern | Include / Exclude |
| Changing Variables | `capacity`, `index` |
| Base Case | `index == 0`: `val[0]` if `wt[0] <= capacity`, otherwise `0` |
| DP State | `dp[capacity][index]` |
| Include Transition | `val[index] + dp[weight - wt[index]][index - 1]` |
| Exclude Transition | `dp[weight][index - 1]` |
| Final Answer (Tabulation) | `dp[capacity][n - 1]` |
| Final Answer (Space Optimization) | `prev[capacity]` |
| Optimized Space | `O(W)` using two 1D arrays |
| DP Time Complexity | `O(N × W)` |

**Most Important Learning:**

Whenever an Include/Exclude recursive solution has two changing variables (`capacity` and `index`), start with a 2D DP array.

Once you identify that the current item only depends on the previous item's results (`index - 1`), you can optimize the space from `O(N × W)` to `O(W)` using two 1D arrays.