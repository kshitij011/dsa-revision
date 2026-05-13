# What is Space Complexity?

Space complexity tells us:

> **How much memory (RAM) an algorithm needs as the input size grows.**

In simple words:

- If input becomes larger,
- how much **extra storage space** will the program use?

---

# Why Space Complexity Matters

A program may be fast but use huge memory.

Example:

- A mobile app with low RAM
- Large datasets
- AI/ML systems
- Competitive programming

Efficient memory usage is important.

---

# Input Size (`n`)

Again:

- `n` = number of input elements

Example:

```python id="42v72z"
arr = [1,2,3,4,5]
```

Here:

```text id="eyw1mx"
n = 5
```

---

# Space Complexity Includes

Memory used by:

- variables
- arrays
- function calls
- recursion stack
- extra data structures

---

# Important Concept

## Input Space vs Extra Space

Suppose input array already exists:

```python id="qzw09y"
arr = [1,2,3,4,5]
```

Usually, we **do not count input memory**.

We mainly measure:

> **extra memory used by the algorithm**

This is also called **Auxiliary Space**.

---

# Common Space Complexities

---

# 1. Constant Space — `O(1)`

Algorithm uses fixed memory regardless of input size.

### Example

```python id="p52q0u"
def sum_array(arr):
    total = 0

    for x in arr:
        total += x

    return total
```

Extra variables:

- `total`
- `x`

Only a few variables are used.

Even if array size becomes huge, memory stays nearly same.

---

## Growth

| n       | Extra Memory |
| ------- | ------------ |
| 10      | constant     |
| 1000    | constant     |
| 1000000 | constant     |

Very efficient.

---

# 2. Linear Space — `O(n)`

Memory grows with input size.

### Example

```python id="7j2s9r"
def copy_array(arr):
    new_arr = []

    for x in arr:
        new_arr.append(x)

    return new_arr
```

If input has `n` elements:

- new array also stores `n` elements.

So memory grows linearly.

---

## Growth

| n    | Extra Memory |
| ---- | ------------ |
| 10   | 10           |
| 100  | 100          |
| 1000 | 1000         |

---

# 3. Quadratic Space — `O(n²)`

Usually happens with matrices or 2D structures.

### Example

```python id="vw0z6x"
matrix = [[0 for j in range(n)] for i in range(n)]
```

Creates an `n × n` matrix.

---

## Growth

| n    | Memory  |
| ---- | ------- |
| 10   | 100     |
| 100  | 10000   |
| 1000 | 1000000 |

Uses large memory quickly.

---

# Understanding with Real-Life Analogy

Imagine storing books.

---

## `O(1)` Space

You only use:

- one bookmark
- one pen

Memory doesn't grow.

---

## `O(n)` Space

For every book, you create:

- one notebook page

More books → more pages.

---

## `O(n²)` Space

For every book, you create notes about every other book.

Memory explodes.

---

# Space Complexity in Loops

---

## Single Loop Doesn't Always Mean `O(n)` Space

### Example

```python id="5bmx3u"
for i in range(n):
    print(i)
```

Loop runs `n` times, BUT:

- only one variable `i`

So:

```text id="0nuy03"
Space Complexity = O(1)
```

Important:

> Loops mainly affect **time**, not always space.

---

# Arrays Increase Space

### Example

```python id="uk3dbd"
result = []

for i in range(n):
    result.append(i)
```

Now array stores `n` elements.

So:

```text id="rks5bn"
Space Complexity = O(n)
```

---

# Space Complexity in Recursion

Recursion is very important in space complexity.

Each recursive call uses memory in the **call stack**.

---

# Example: Recursive Countdown

```python id="67s52i"
def countdown(n):
    if n == 0:
        return

    countdown(n - 1)
```

Calls:

```text id="8j1tfa"
countdown(5)
countdown(4)
countdown(3)
...
```

Each call waits for next call to finish.

Memory stack grows.

---

## Recursive Stack Visualization

f(n)=n

So:

```text id="lq53j0"
Space Complexity = O(n)
```

---

# Iterative vs Recursive

---

## Iterative Version

```python id="w4ljie"
for i in range(n):
    print(i)
```

Space:

```text id="0d4b7s"
O(1)
```

---

## Recursive Version

```python id="wx0m0n"
def func(n):
    if n == 0:
        return

    func(n-1)
```

Space:

```text id="yk01n5"
O(n)
```

Because of recursion stack.

---

# In-Place Algorithms

An algorithm is called **in-place** if it uses very little extra memory.

Usually:

```text id="9h25e7"
O(1) extra space
```

---

## Example: Reverse Array In-Place

```python id="is9qea"
arr = [1,2,3,4]

left = 0
right = len(arr)-1

while left < right:
    arr[left], arr[right] = arr[right], arr[left]

    left += 1
    right -= 1
```

No extra array created.

Very memory efficient.

---

# Comparing Time vs Space

Sometimes we trade one for another.

---

## Example

### Faster but more memory

Use hash table:

```python id="q4jszr"
seen = set()
```

Extra memory:

```text id="82v2h3"
O(n)
```

But operations become faster.

---

## Less memory but slower

Avoid extra storage.

May require more computation.

---

# Common Examples

| Algorithm     | Time         | Space  |
| ------------- | ------------ | ------ |
| Linear Search | `O(n)`       | `O(1)` |
| Binary Search | `O(log n)`   | `O(1)` |
| Merge Sort    | `O(n log n)` | `O(n)` |
| Bubble Sort   | `O(n²)`      | `O(1)` |

---

# How to Calculate Space Complexity

---

# Rule 1: Count Extra Variables

```python id="z71j6s"
a = 5
b = 10
c = a + b
```

Only few variables.

So:

```text id="nkhgcr"
O(1)
```

---

# Rule 2: Count Extra Arrays/Data Structures

```python id="v7bmtw"
new_arr = [0] * n
```

Stores `n` elements.

So:

```text id="6gs8zl"
O(n)
```

---

# Rule 3: Count Recursive Stack

If recursion depth is `n`:

```text id="v2dris"
O(n)
```

stack memory.

---

# Important Interview Insight

Sometimes interviewers ask:

> "Can you optimize space complexity?"

Example:

Instead of:

```python id="ot9nx5"
new_arr = []
```

modify original array directly.

This reduces memory usage.

---

# Real-Life Example

Suppose you want to sort photos.

---

## Method 1

Create another folder and copy photos.

Extra storage needed.

```text id="2kyd5h"
O(n)
```

---

## Method 2

Rearrange inside same folder.

Minimal extra storage.

```text id="vl7vlh"
O(1)
```

---

# Quick Memory Trick

| Space Complexity    | Meaning               |
| ------------------- | --------------------- |
| `O(1)`              | fixed memory          |
| `O(n)`              | memory grows linearly |
| `O(n²)`             | matrix/grid memory    |
| Recursive depth `n` | stack uses `O(n)`     |

---

# Final Summary

Space complexity measures:

> how much extra memory an algorithm needs.

Important ideas:

- Variables use small memory
- Arrays/lists increase memory
- Recursion uses stack memory
- In-place algorithms are memory efficient

Key insight:

> Good algorithms balance both time and space efficiently.
