# Maximum Height by Stacking Cuboids

## Problem

**LeetCode 1691 – Maximum Height by Stacking Cuboids**

Given `n` cuboids, each having three dimensions `[width, length, height]`, stack them to obtain the maximum possible height.

A cuboid can be placed on another cuboid if all three dimensions of the bottom cuboid are greater than or equal to the corresponding dimensions of the cuboid above it.

**Important:** We can rotate cuboids, so we can rearrange their dimensions.

## Approach 1: Recursion (Include / Exclude)

### Intuition

This problem follows the **Longest Increasing Subsequence (LIS) pattern**.

At every index, we have two choices:

1. Include the current cuboid if it can be placed on top of the previously selected cuboid.
2. Exclude the current cuboid and move forward.

### State

- `curr`: Index of the current cuboid.
- `prev`: Index of the previously selected cuboid.
- `prev = -1`: No cuboid has been selected yet.

### Base Case

```python
if curr >= len(cuboids):
    return 0
```

### Python Code

```python
def solveUsingRec(self, cuboids, curr, prev):

    if curr >= len(cuboids):
        return 0

    inc = 0

    if prev == -1 or self.isSafeToPlace(cuboids[prev], cuboids[curr]):
        inc = cuboids[curr][2] + self.solveUsingRec(
            cuboids, curr + 1, curr
        )

    exc = self.solveUsingRec(cuboids, curr + 1, prev)

    return max(inc, exc)
```

**Time Complexity:** O(2^N)

**Space Complexity:** O(N) recursion stack.

---

## Approach 2: Recursion + Memoization (Top-Down DP)

### Intuition

The recursive approach repeatedly solves the same `(curr, prev)` states.

We use a 2D DP array to store previously calculated results.

### DP State

```python
dp[curr][prev + 1]
```

We use `prev + 1` because `prev` can be `-1`, and Python arrays cannot use a negative index to represent this state logically.

### Python Code

```python
def solveUsingMem(self, cuboids, curr, prev, dp):

    if curr >= len(cuboids):
        return 0

    if dp[curr][prev + 1] != -1:
        return dp[curr][prev + 1]

    inc = 0

    if prev == -1 or self.isSafeToPlace(cuboids[prev], cuboids[curr]):
        inc = cuboids[curr][2] + self.solveUsingMem(
            cuboids, curr + 1, curr, dp
        )

    exc = self.solveUsingMem(cuboids, curr + 1, prev, dp)

    dp[curr][prev + 1] = max(inc, exc)

    return dp[curr][prev + 1]
```

### DP Initialization

```python
dp = [[-1 for _ in range(n + 1)] for _ in range(n + 1)]
```

**Time Complexity:** O(N²)

**Space Complexity:** O(N²) DP + O(N) recursion stack.

---

## Approach 3: Tabulation (Bottom-Up DP)

### Intuition

We convert recursion into iteration.

Since the recursive function moves from `curr` to `curr + 1`, we process the DP table in reverse order.

### DP State

```python
dp[curr][prev + 1]
```

### Transition

**Include:**

```python
inc = cuboids[curr][2] + dp[curr + 1][curr + 1]
```

Here, the current cuboid becomes the previous selected cuboid.

**Exclude:**

```python
exc = dp[curr + 1][prev + 1]
```

The previous selected cuboid remains unchanged.

### Python Code

```python
def solveUsingTab(self, cuboids):

    n = len(cuboids)

    dp = [[0 for _ in range(n + 1)] for _ in range(n + 1)]

    for curr in range(n - 1, -1, -1):

        for prev in range(curr - 1, -2, -1):

            inc = 0

            if prev == -1 or self.isSafeToPlace(cuboids[prev], cuboids[curr]):
                inc = cuboids[curr][2] + dp[curr + 1][curr + 1]

            exc = dp[curr + 1][prev + 1]

            dp[curr][prev + 1] = max(inc, exc)

    return dp[0][0]
```

**Why `prev` starts from `curr - 1`?**

The previous selected cuboid must always come before the current index because we process the array sequentially.

**Time Complexity:** O(N²)

**Space Complexity:** O(N²)

---

## Approach 4: Space Optimization (SO)

### Intuition

In tabulation, the current row depends only on the next row (`curr + 1`).

Therefore, instead of maintaining the complete 2D DP table, we maintain only two 1D arrays:

- `prevRow`: Stores results of the next row.
- `currRow`: Stores results of the current row.

### Python Code

```python
def solveUsingTabSO(self, cuboids):

    n = len(cuboids)

    prevRow = [0] * (n + 1)
    currRow = [0] * (n + 1)

    for curr in range(n - 1, -1, -1):

        for prev in range(curr - 1, -2, -1):

            inc = 0

            if prev == -1 or self.isSafeToPlace(cuboids[prev], cuboids[curr]):
                inc = cuboids[curr][2] + prevRow[curr + 1]

            exc = prevRow[prev + 1]

            currRow[prev + 1] = max(inc, exc)

        prevRow = currRow[:]

    return prevRow[0]
```

### Important Points

- `prevRow[curr + 1]` represents the include condition.
- `prevRow[prev + 1]` represents the exclude condition.
- `currRow` is copied into `prevRow` after completing each iteration.
- Copying using `[:]` prevents both variables from referencing the same list.

**Time Complexity:** O(N²)

**Space Complexity:** O(N)

---

## Approach 5: Space Optimization 2 (SO2) – LIS Pattern

### Intuition

We can eliminate the `prev` state completely by recognizing that this problem is a variation of the Longest Increasing Subsequence (LIS).

After sorting all three dimensions of every cuboid and sorting the cuboids lexicographically, we can calculate the maximum stack height ending at each cuboid.

### Steps

1. Sort the three dimensions of every cuboid.
2. Sort all cuboids lexicographically.
3. Create a 1D DP array.
4. Initially, each cuboid contributes its own height.
5. For every previous cuboid, check whether it can support the current cuboid.
6. If valid, update the maximum height.

### Python Code

```python
def solveUsingTabSO2(self, cuboids):

    n = len(cuboids)

    dp = [0] * n

    for curr in range(n):

        dp[curr] = cuboids[curr][2]

        for prev in range(curr):

            if self.isSafeToPlace(cuboids[prev], cuboids[curr]):

                dp[curr] = max(
                    dp[curr],
                    cuboids[curr][2] + dp[prev]
                )

    return max(dp)
```

### Understanding the Transition

```python
dp[curr] = max(dp[curr], cuboids[curr][2] + dp[prev])
```

- `dp[prev]`: Maximum height of a stack ending at the previous cuboid.
- `cuboids[curr][2]`: Height contributed by the current cuboid.
- We update only when the previous cuboid can support the current cuboid.

**Time Complexity:** O(N²)

**Space Complexity:** O(N)

---

## Important Helper Function

```python
def isSafeToPlace(self, c1, c2):

    if (c1[0] <= c2[0] and
        c1[1] <= c2[1] and
        c1[2] <= c2[2]):

        return True

    return False
```

This checks whether `c1` can be placed below `c2`.

All three dimensions must satisfy the condition.

---

## Main Function

```python
def maxHeight(self, cuboids):

    for cuboid in cuboids:
        cuboid.sort()

    cuboids.sort()

    return self.solveUsingTabSO2(cuboids)
```

### Why do we sort the dimensions?

Since rotation is allowed, we sort every cuboid's dimensions so that:

- First dimension = smallest
- Second dimension = middle
- Third dimension = largest

This gives us a consistent orientation for comparing cuboids.

### Why do we sort the cuboids?

Lexicographical sorting ensures that potential supporting cuboids appear before the cuboids they can support.

This allows us to apply the LIS-style DP transition.

---

## Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Recursion | O(2^N) | O(N) |
| Memoization | O(N²) | O(N²) |
| Tabulation | O(N²) | O(N²) |
| Space Optimization (SO) | O(N²) | O(N) |
| Space Optimization 2 (SO2) | O(N²) | O(N) |

*Space complexities exclude the input array. SO2 uses one DP array and no recursion stack.*

---

## Key Takeaways

1. This problem is a variation of the LIS pattern.
2. Include / Exclude recursion can be converted into 2D DP using `(curr, prev)` states.
3. `prev + 1` is used to handle the `prev = -1` state.
4. Tabulation processes `curr` in reverse order.
5. Space Optimization reduces the 2D DP table to two 1D arrays.
6. SO2 removes the `prev` state by calculating the maximum stack height ending at each cuboid.
7. Sorting dimensions is essential because rotation is allowed.

**Pattern:** 2D DP (Include / Exclude) → Space Optimization → LIS (1D DP)