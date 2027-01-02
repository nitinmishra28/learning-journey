# Longest Common Subsequence (LCS)

## 1. Problem Statement

Given two strings `text1` and `text2`, find the length of their **Longest Common Subsequence**.

A subsequence is a sequence that can be obtained by deleting zero or more characters without changing the relative order of the remaining characters.

**Important:** Characters do not need to be consecutive, but their relative order must remain the same.

**Example 1:**

```python
text1 = "abcde"
text2 = "ace"

Output: 3
```

**Explanation:**

The longest common subsequence is:

```text
text1 = a b c d e
        |   |   |
text2 = a   c   e
```

Common subsequence:

```text
"ace"
```

Length = `3`.

**Example 2:**

```python
text1 = "abc"
text2 = "abc"

Output: 3
```

Both strings are identical, so the entire string is the longest common subsequence.

**Example 3:**

```python
text1 = "abc"
text2 = "def"

Output: 0
```

There are no common characters.

---

## 2. Approach 1: Recursion

### Intuition

We start comparing both strings character by character.

We maintain two pointers:

- `i` → Current index of `text1`.
- `j` → Current index of `text2`.

At every step, we have two possible situations.

**Case 1: Characters Match**

If:

```python
text1[i] == text2[j]
```

We found a common character.

We include it in our subsequence and move both pointers forward.

```python
ans = 1 + solveUsingRec(text1, text2, i + 1, j + 1)
```

We add `1` because we found one matching character.

**Case 2: Characters Do Not Match**

If:

```python
text1[i] != text2[j]
```

We have two choices:

1. Skip the current character of `text1`.
2. Skip the current character of `text2`.

We explore both possibilities and take the maximum result.

```python
ans = max(
    solveUsingRec(text1, text2, i + 1, j),
    solveUsingRec(text1, text2, i, j + 1)
)
```

### Variables Used

| Variable | Meaning |
|---|---|
| `text1` | First input string |
| `text2` | Second input string |
| `i` | Current index of the first string |
| `j` | Current index of the second string |
| `ans` | Maximum LCS length for the current state |

### Base Case

```python
if i >= len(text1) or j >= len(text2):
    return 0
```

If either string is completely processed, no more common characters can be found.

Therefore, we return `0`.

### Code

```python
def solveUsingRec(self, text1, text2, i, j):

    # Base Case
    if i >= len(text1) or j >= len(text2):
        return 0

    ans = 0

    # Case 1: Characters match
    if text1[i] == text2[j]:
        ans = 1 + self.solveUsingRec(
            text1, text2, i + 1, j + 1
        )

    # Case 2: Characters do not match
    else:
        ans = max(
            self.solveUsingRec(text1, text2, i + 1, j),
            self.solveUsingRec(text1, text2, i, j + 1)
        )

    return ans
```

### Understanding the Recursion

Consider:

```python
text1 = "abc"
text2 = "ac"
```

Initially:

```python
i = 0
j = 0

text1[i] = 'a'
text2[j] = 'a'
```

Both characters match.

We add `1` and move both pointers:

```python
1 + solveUsingRec(text1, text2, 1, 1)
```

Now:

```python
text1[1] = 'b'
text2[1] = 'c'
```

Characters do not match.

We explore two possibilities:

```python
# Skip character from text1
solveUsingRec(text1, text2, 2, 1)

# Skip character from text2
solveUsingRec(text1, text2, 1, 2)
```

The first possibility finds `'c'`, while the second reaches the end of `text2`.

Therefore, the maximum LCS length is:

```python
1 + 1 = 2
```

### Recursion Tree

For:

```python
text1 = "abc"
text2 = "ac"
```

The recursion tree looks like:

```text
                  (i=0, j=0)
                     a == a
                       |
                  1 + solve(1,1)
                       |
                  (i=1, j=1)
                     b != c
                    /      \
                   /        \
             solve(2,1)   solve(1,2)
                 |             |
               c == c        End
                 |             |
             1 + solve(3,2)    0
                 |
                 1
```

Final answer:

```python
Output: 2
```

### Complexity Analysis

- **Time Complexity:** Exponential, commonly bounded by `O(2^(m+n))`, where `m` and `n` are the lengths of the two strings.
- **Auxiliary Space:** `O(m+n)` for the recursion stack.

---

## 3. Approach 2: Memoization (Top-Down DP)

### Why Memoization?

In recursion, the same subproblems can be calculated multiple times.

A subproblem is identified by two changing variables:

- `i`
- `j`

For example, different recursive paths can reach the same `(i, j)` state.

Instead of calculating the same state repeatedly, we store its answer in a 2D DP array.

### DP State

```python
dp[i][j]
```

**Meaning:**

`dp[i][j]` stores the length of the Longest Common Subsequence between:

```python
text1[i:]
text2[j:]
```

In other words, it stores the LCS length between the remaining portions of both strings starting at indices `i` and `j`.

Since two variables change, we need a **2D DP array**.

### DP Array Creation

```python
dp = [
    [-1 for _ in range(len(text2))]
    for _ in range(len(text1))
]
```

- Rows represent indices of `text1`.
- Columns represent indices of `text2`.
- `-1` means the state has not been calculated yet.

### Code

```python
def solveUsingMem(self, text1, text2, i, j, dp):

    # Base Case
    if i >= len(text1) or j >= len(text2):
        return 0

    # Check if answer already exists
    if dp[i][j] != -1:
        return dp[i][j]

    # Case 1: Characters match
    if text1[i] == text2[j]:
        dp[i][j] = 1 + self.solveUsingMem(
            text1, text2, i + 1, j + 1, dp
        )

    # Case 2: Characters do not match
    else:
        dp[i][j] = max(
            self.solveUsingMem(text1, text2, i + 1, j, dp),
            self.solveUsingMem(text1, text2, i, j + 1, dp)
        )

    return dp[i][j]
```

### Understanding Important Lines

**1. Check whether the answer already exists**

```python
if dp[i][j] != -1:
    return dp[i][j]
```

If the current state has already been calculated, return its stored answer.

**2. Characters match**

```python
dp[i][j] = 1 + self.solveUsingMem(
    text1, text2, i + 1, j + 1, dp
)
```

If characters match:

- Add `1` to the answer.
- Move both indices forward.

**3. Characters do not match**

```python
dp[i][j] = max(
    self.solveUsingMem(text1, text2, i + 1, j, dp),
    self.solveUsingMem(text1, text2, i, j + 1, dp)
)
```

Explore both possibilities and store the maximum result.

### Calling Memoization

```python
def longestCommonSubsequence(self, text1, text2):

    m = len(text1)
    n = len(text2)

    dp = [[-1 for _ in range(n)] for _ in range(m)]

    return self.solveUsingMem(text1, text2, 0, 0, dp)
```

### Complexity Analysis

- **Time Complexity:** `O(m × n)`
- **Space Complexity:** `O(m × n)` for the DP array.
- **Auxiliary Recursion Stack:** `O(m+n)`.

There are at most `m × n` states, and each state is calculated at most once.

---

## 4. Approach 3: Tabulation (Bottom-Up DP)

### Why Tabulation?

In Memoization, we start from the original problem and recursively solve smaller subproblems.

In Tabulation, we initialize the base cases and build the DP table iteratively.

This removes recursion overhead.

### DP State

We use:

```python
dp[i][j]
```

Meaning:

The LCS length between the remaining substrings:

```python
text1[i:]
text2[j:]
```

### Step 1: Create DP Array

```python
m = len(text1)
n = len(text2)

dp = [[0 for _ in range(n + 1)] for _ in range(m + 1)]
```

Why `m + 1` and `n + 1`?

Our recursive base case is:

```python
if i >= len(text1) or j >= len(text2):
    return 0
```

When either string reaches its end, the answer is `0`.

Therefore, we create one extra row and one extra column to represent these base cases.

The last row and last column are already initialized to `0`.

### Step 2: Understand the Recurrence

From recursion:

**When characters match:**

```python
dp[i][j] = 1 + dp[i + 1][j + 1]
```

**When characters do not match:**

```python
dp[i][j] = max(dp[i + 1][j], dp[i][j + 1])
```

### Step 3: Determine Loop Direction

Our recurrence depends on:

```python
dp[i + 1][j + 1]
dp[i + 1][j]
dp[i][j + 1]
```

Therefore, we must calculate the answers for larger indices first.

We iterate both strings backwards:

```python
for i in range(m - 1, -1, -1):
    for j in range(n - 1, -1, -1):
```

This ensures the required future states are already calculated.

### Complete Code

```python
def solveUsingTab(self, text1, text2, i, j):

    m = len(text1)
    n = len(text2)

    # Step 1: Create DP array
    dp = [[0 for _ in range(n + 1)] for _ in range(m + 1)]

    # Step 2: Fill DP table
    for i in range(m - 1, -1, -1):

        for j in range(n - 1, -1, -1):

            # Characters match
            if text1[i] == text2[j]:
                dp[i][j] = 1 + dp[i + 1][j + 1]

            # Characters do not match
            else:
                dp[i][j] = max(
                    dp[i + 1][j],
                    dp[i][j + 1]
                )

    return dp[0][0]
```

### Dry Run

Consider:

```python
text1 = "abc"
text2 = "ac"
```

DP dimensions:

```python
m = 3
n = 2

dp = [[0 for _ in range(3)] for _ in range(4)]
```

Initially:

```text
       j=0  j=1  j=2
        a    c    -
i=0 a   0    0    0
i=1 b   0    0    0
i=2 c   0    0    0
i=3 -   0    0    0
```

The extra row and column represent the base case.

**Iteration 1: `i = 2`, `text1[i] = 'c'`**

- `j = 1`: `'c' == 'c'`

```python
dp[2][1] = 1 + dp[3][2]
         = 1
```

- `j = 0`: `'c' != 'a'`

```python
dp[2][0] = max(dp[3][0], dp[2][1])
         = max(0, 1)
         = 1
```

**Iteration 2: `i = 1`, `text1[i] = 'b'`**

- `j = 1`: `'b' != 'c'`

```python
dp[1][1] = max(dp[2][1], dp[1][2])
         = max(1, 0)
         = 1
```

- `j = 0`: `'b' != 'a'`

```python
dp[1][0] = max(dp[2][0], dp[1][1])
         = max(1, 1)
         = 1
```

**Iteration 3: `i = 0`, `text1[i] = 'a'`**

- `j = 1`: `'a' != 'c'`

```python
dp[0][1] = max(dp[1][1], dp[0][2])
         = max(1, 0)
         = 1
```

- `j = 0`: `'a' == 'a'`

```python
dp[0][0] = 1 + dp[1][1]
         = 1 + 1
         = 2
```

Final DP table:

```text
       a    c    -
    ----------------
a |   2    1    0
b |   1    1    0
c |   1    1    0
- |   0    0    0
```

### Final Answer

```python
return dp[0][0]

Output: 2
```

The longest common subsequence is `"ac"`.

### Why Return `dp[0][0]`?

Our original problem asks for the LCS between both complete strings.

Therefore:

- `i = 0` means we start from the first character of `text1`.
- `j = 0` means we start from the first character of `text2`.

So the final answer is:

```python
dp[0][0]
```

### Complexity Analysis

- **Time Complexity:** `O(m × n)`
- **Space Complexity:** `O(m × n)`
- No recursion stack is required.

---

## 5. Approach 4: Space Optimization (Active Solution)

### Intuition

Look closely at our Tabulation transitions:

```python
dp[i][j] = 1 + dp[i + 1][j + 1]
```

or:

```python
dp[i][j] = max(dp[i + 1][j], dp[i][j + 1])
```

To calculate the current row `i`, we only need:

- The next row (`i + 1`).
- The current row's next column (`j + 1`).

We do not need the entire 2D DP table.

Therefore, we can replace it with two 1D arrays:

- `prev`
- `curr`

### Variables Used

| Variable | Meaning |
|---|---|
| `prev` | Stores the results of the next row (`i + 1`) |
| `curr` | Stores the results of the current row (`i`) |
| `i` | Current index of `text1` |
| `j` | Current index of `text2` |

### Code

```python
def solveUsingTabSO(self, text1, text2, i, j):

    prev = [0] * (len(text2) + 1)
    curr = [0] * (len(text2) + 1)

    for i in range(len(text1) - 1, -1, -1):

        for j in range(len(text2) - 1, -1, -1):

            if text1[i] == text2[j]:
                curr[j] = 1 + prev[j + 1]

            else:
                curr[j] = max(prev[j], curr[j + 1])

        prev = curr[:]

    return prev[0]
```

### Understanding the Important Parts

**1. Create two 1D arrays**

```python
prev = [0] * (len(text2) + 1)
curr = [0] * (len(text2) + 1)
```

Both arrays have a size of `len(text2) + 1`.

The extra position represents the base case when `j` reaches the end of `text2`.

**2. Iterate `text1` backwards**

```python
for i in range(len(text1) - 1, -1, -1):
```

We process the rows from bottom to top.

**3. Iterate `text2` backwards**

```python
for j in range(len(text2) - 1, -1, -1):
```

We process the columns from right to left.

This is important because the current row depends on `curr[j + 1]`, which must already be calculated.

**4. When characters match**

```python
curr[j] = 1 + prev[j + 1]
```

We add `1` and use the diagonal value from the previous row.

**5. When characters do not match**

```python
curr[j] = max(prev[j], curr[j + 1])
```

We choose the maximum between:

- `prev[j]`: Skip the current character from `text1`.
- `curr[j + 1]`: Skip the current character from `text2`.

**6. Shift arrays**

```python
prev = curr[:]
```

After processing the current row, its results become the previous row for the next iteration.

We use `curr[:]` to create a copy of the list.

### Why Do We Not Need `curr` Initialization Inside Every Iteration?

The last column represents the base case:

```python
dp[i][len(text2)] = 0
```

Our `curr` array is initially filled with zeros.

The inner loop processes only indices from `len(text2) - 1` down to `0`.

Therefore, `curr[len(text2)]` remains `0`.

All other positions are overwritten during every iteration.

So we do not need to recreate or reset `curr` in each outer iteration.

### Dry Run

Consider:

```python
text1 = "abc"
text2 = "ac"
```

Initially:

```python
prev = [0, 0, 0]
curr = [0, 0, 0]
```

**Iteration 1: `i = 2`**

```python
text1[i] = 'c'
```

- `j = 1`: `'c' == 'c'`

```python
curr[1] = 1 + prev[2]
        = 1
```

- `j = 0`: `'c' != 'a'`

```python
curr[0] = max(prev[0], curr[1])
        = max(0, 1)
        = 1
```

After shifting:

```python
prev = [1, 1, 0]
```

**Iteration 2: `i = 1`**

```python
text1[i] = 'b'
```

- `j = 1`: `'b' != 'c'`

```python
curr[1] = max(prev[1], curr[2])
        = max(1, 0)
        = 1
```

- `j = 0`: `'b' != 'a'`

```python
curr[0] = max(prev[0], curr[1])
        = max(1, 1)
        = 1
```

After shifting:

```python
prev = [1, 1, 0]
```

**Iteration 3: `i = 0`**

```python
text1[i] = 'a'
```

- `j = 1`: `'a' != 'c'`

```python
curr[1] = max(prev[1], curr[2])
        = max(1, 0)
        = 1
```

- `j = 0`: `'a' == 'a'`

```python
curr[0] = 1 + prev[1]
        = 1 + 1
        = 2
```

After shifting:

```python
prev = [2, 1, 0]
```

### Final Answer

```python
return prev[0]

Output: 2
```

### Complexity Analysis

- **Time Complexity:** `O(m × n)`
- **Space Complexity:** `O(n)`, where `n` is the length of `text2`.

We reduced space from `O(m × n)` to `O(n)`.

---

## 6. Comparison of All Four Approaches

Let:

```python
m = len(text1)
n = len(text2)
```

| Approach | Method | Time Complexity | Space Complexity |
|---|---|---|---|
| Recursion | `solveUsingRec` | Exponential, `O(2^(m+n))` upper bound | `O(m+n)` stack |
| Memoization | `solveUsingMem` | `O(m × n)` | `O(m × n)` + `O(m+n)` stack |
| Tabulation | `solveUsingTab` | `O(m × n)` | `O(m × n)` |
| **Space Optimization** | **`solveUsingTabSO`** | **`O(m × n)`** | **`O(n)`** |

---

## 7. Important Interview Concepts

1. LCS stands for **Longest Common Subsequence**.
2. A subsequence does not need to be continuous, but relative character order must be maintained.
3. This problem follows the **Two Strings DP / String Matching pattern**.
4. Two variables change in recursion: `i` and `j`.
5. Therefore, Memoization initially requires a 2D DP array.
6. If characters match, add `1` and move both pointers.
7. If characters do not match, explore both possibilities and take the maximum.
8. The recursive base case returns `0` when either string ends.
9. In Tabulation, we use an extra row and column to represent the base cases.
10. We iterate backwards because the current state depends on future indices.
11. In Space Optimization, we only need the next row and the current row's next column.
12. Space Optimization reduces space from `O(m × n)` to `O(n)`.

---

## 8. Common Mistakes

### Mistake 1: Confusing Subsequence with Substring

**Substring:**

Characters must be continuous.

Example:

```text
text = "abcde"

"bcd" is a substring.
"ace" is not a substring.
```

**Subsequence:**

Characters do not need to be continuous, but their order must remain the same.

```text
"ace" is a valid subsequence of "abcde".
```

### Mistake 2: Moving Only One Pointer When Characters Match

Incorrect:

```python
if text1[i] == text2[j]:
    ans = 1 + solve(text1, text2, i + 1, j)
```

Correct:

```python
if text1[i] == text2[j]:
    ans = 1 + solve(text1, text2, i + 1, j + 1)
```

When characters match, both pointers must move forward.

### Mistake 3: Taking Only One Choice When Characters Do Not Match

Incorrect:

```python
ans = solve(text1, text2, i + 1, j)
```

Correct:

```python
ans = max(
    solve(text1, text2, i + 1, j),
    solve(text1, text2, i, j + 1)
)
```

We must explore both possibilities and choose the maximum.

### Mistake 4: Incorrect DP Array Dimensions

Incorrect:

```python
dp = [[0 for _ in range(n)] for _ in range(m)]
```

For Tabulation, we need an extra row and column.

Correct:

```python
dp = [[0 for _ in range(n + 1)] for _ in range(m + 1)]
```

These extra positions represent the base cases when either string is exhausted.

### Mistake 5: Using the Wrong Loop Direction

Our transition depends on:

```python
dp[i + 1][j + 1]
dp[i + 1][j]
dp[i][j + 1]
```

Therefore, we iterate backwards:

```python
for i in range(m - 1, -1, -1):
    for j in range(n - 1, -1, -1):
```

### Mistake 6: Incorrect Space Optimization Transition

When characters do not match:

```python
curr[j] = max(prev[j], curr[j + 1])
```

Remember:

- `prev[j]` represents skipping a character from `text1`.
- `curr[j + 1]` represents skipping a character from `text2`.

Also, iterate `j` backwards because `curr[j + 1]` must already be calculated.

---

## 9. Final Implementation

This is the space-optimized approach used in the submitted solution:

```python
class Solution:

    def solveUsingTabSO(self, text1, text2):

        prev = [0] * (len(text2) + 1)
        curr = [0] * (len(text2) + 1)

        for i in range(len(text1) - 1, -1, -1):

            for j in range(len(text2) - 1, -1, -1):

                if text1[i] == text2[j]:
                    curr[j] = 1 + prev[j + 1]

                else:
                    curr[j] = max(prev[j], curr[j + 1])

            prev = curr[:]

        return prev[0]

    def longestCommonSubsequence(self, text1: str, text2: str) -> int:

        return self.solveUsingTabSO(text1, text2)
```

**Note:** The original helper function accepts `i` and `j` as parameters, but the iterative implementation does not use them because its loops manage the indices directly. They can be removed from the helper function.

---

## 10. Revision Summary

| Concept | Remember |
|---|---|
| Problem Pattern | Two Strings DP / LCS |
| Problem Type | String Matching |
| Changing Variables | `i`, `j` |
| Base Case | If either string ends, return `0` |
| Matching Characters | `1 + dp[i+1][j+1]` |
| Non-Matching Characters | `max(dp[i+1][j], dp[i][j+1])` |
| DP State | `dp[i][j]` |
| Tabulation Direction | Both loops run backwards |
| Final Answer (Tabulation) | `dp[0][0]` |
| Final Answer (Space Optimization) | `prev[0]` |
| Optimized Time | `O(m × n)` |
| Optimized Space | `O(n)` |

**Pattern Recognition:**

Whenever a problem involves comparing two strings and finding a common sequence, think about the **LCS / Two Strings DP pattern**.

At every pair of indices:

- If characters match, include the character and move both pointers.
- If characters do not match, try skipping either character and take the maximum result.

This same LCS foundation is useful for understanding problems like:

- Shortest Common Supersequence.
- Minimum Insertions and Deletions to Convert Strings.
- Longest Palindromic Subsequence.
- Longest Common Substring (a related but different DP problem).