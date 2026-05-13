## What is Time Complexity?

Time complexity tells us **how the running time of a program grows when the input size grows**.

In simple words:

- If you give a program **more data**, how much **extra work** will it do?
- It helps us compare algorithms and choose the faster one for large inputs.

---

# Why Do We Need Time Complexity?

Imagine searching for a name in:

- a notebook with **10 names**
- a database with **10 million names**

A method that feels fast for small data may become extremely slow for large data.

Time complexity helps us predict performance **before running the code**.

---

# Input Size (`n`)

We usually use:

- `n` = number of elements in input

Example:

```python
arr = [1,2,3,4,5]
```

Here:

- `n = 5`

---

# Big-O Notation

We represent time complexity using **Big-O notation**.

Examples:

- `O(1)`
- `O(n)`
- `O(log n)`
- `O(n²)`

Big-O describes the **worst-case growth** of runtime.

---

# Common Time Complexities

---

## 1. Constant Time — `O(1)`

The operation takes the same time no matter how large the input is.

### Example

```python
arr = [10,20,30,40]

print(arr[2])
```

Accessing an array index is instant.

Even if array has:

- 4 elements
- 4 million elements

Accessing one index still takes almost the same time.

### Growth

| n       | Operations |
| ------- | ---------- |
| 10      | 1          |
| 1000    | 1          |
| 1000000 | 1          |

Very fast.

---

## 2. Linear Time — `O(n)`

Runtime grows directly with input size.

### Example

```python
arr = [1,2,3,4,5]

for x in arr:
    print(x)
```

If array size doubles, work doubles.

### Growth

| n    | Operations |
| ---- | ---------- |
| 10   | 10         |
| 100  | 100        |
| 1000 | 1000       |

---

## 3. Quadratic Time — `O(n²)`

Usually happens with **nested loops**.

### Example

```python
for i in range(n):
    for j in range(n):
        print(i, j)
```

For every element, we loop through all elements again.

### Growth

| n    | Operations |
| ---- | ---------- |
| 10   | 100        |
| 100  | 10000      |
| 1000 | 1000000    |

Gets slow quickly.

---

## 4. Logarithmic Time — `O(log n)`

Very efficient.

The problem size keeps getting divided.

### Example: Binary Search

Instead of checking every number:

```text
1 2 3 4 5 6 7 8 9
```

We check the middle first.

If target is larger:

- ignore left half

If smaller:

- ignore right half

Each step cuts data in half.

### Visualization

f(n)=\log_2 n

### Growth

| n    | Steps |
| ---- | ----- |
| 8    | 3     |
| 16   | 4     |
| 1024 | 10    |

Very powerful for large data.

---

## 5. Linearithmic Time — `O(n log n)`

Common in efficient sorting algorithms.

Examples:

- Merge Sort
- Heap Sort
- Quick Sort (average case)

### Example Idea

Split array repeatedly and merge results.

Efficient for large datasets.

---

## 6. Exponential Time — `O(2^n)`

Very slow.

Usually appears in brute-force recursion.

### Example

Finding all subsets:

```python
def subsets(arr):
    # every element can be chosen or not chosen
```

### Growth

| n   | Operations |
| --- | ---------- |
| 10  | 1024       |
| 20  | 1048576    |
| 30  | huge       |

Becomes impossible quickly.

---

# Visual Comparison

From fastest to slowest:

```text
O(1)
O(log n)
O(n)
O(n log n)
O(n²)
O(2^n)
O(n!)
```

---

# Example: Finding a Number

Suppose:

```python
arr = [1,2,3,4,5,6,7,8]
```

---

## Method 1: Linear Search — `O(n)`

```python
for x in arr:
    if x == 8:
        return True
```

Worst case:
check every element.

---

## Method 2: Binary Search — `O(log n)`

Check middle:

```text
middle = 4
```

Target larger?

Ignore half instantly.

Much faster for big arrays.

---

# Best Case, Worst Case, Average Case

---

## Best Case

Fastest possible scenario.

Example:

```python
find first element
```

Found immediately.

---

## Worst Case

Slowest possible scenario.

Example:

```python
find last element
```

Need to scan entire array.

Big-O usually discusses worst case.

---

## Average Case

Typical runtime over many inputs.

---

# How to Calculate Time Complexity

---

## Rule 1: Count Loops

### Single loop

```python
for i in range(n):
```

→ `O(n)`

---

### Nested loop

```python
for i in range(n):
    for j in range(n):
```

→ `O(n²)`

---

## Rule 2: Ignore Constants

```python
for i in range(n):
```

and

```python
for i in range(2*n):
```

Both are:

```text
O(n)
```

Because Big-O focuses on growth, not exact time.

---

## Rule 3: Keep Highest Growing Term

```text
O(n² + n + 5)
```

becomes:

```text
O(n²)
```

Because `n²` dominates for large `n`.

---

# Real-Life Analogy

Imagine finding a word in a dictionary.

---

## Linear Search — `O(n)`

Start from page 1 and turn pages one by one.

Slow.

---

## Binary Search — `O(log n)`

Open near the middle.

Based on alphabet:

- go left
- or go right

Much faster.

---

# Time Complexity of Common Operations

| Operation     | Complexity   |
| ------------- | ------------ |
| Array access  | `O(1)`       |
| Linear search | `O(n)`       |
| Binary search | `O(log n)`   |
| Bubble sort   | `O(n²)`      |
| Merge sort    | `O(n log n)` |

---

# Important Note

Time complexity does **not** measure exact seconds.

It measures:

> how runtime grows as input size grows.

Different computers may run code at different speeds, but time complexity stays useful for comparison.

---

# Simple Interview Example

### Question

Find largest element in array.

```python
def largest(arr):
    max_val = arr[0]

    for x in arr:
        if x > max_val:
            max_val = x

    return max_val
```

### Analysis

Loop runs `n` times.

So complexity is:

```text
O(n)
```

---

# Quick Memory Trick

| Complexity | Meaning              |
| ---------- | -------------------- |
| `O(1)`     | constant             |
| `O(log n)` | divide problem       |
| `O(n)`     | visit every item     |
| `O(n²)`    | nested loops         |
| `O(2^n)`   | try all combinations |

---

# Final Summary

Time complexity helps us understand:

- how efficient an algorithm is
- how it scales with large inputs
- which solution is better

Key idea:

> As input grows, efficient algorithms become extremely important.

For small data:

- almost anything works

For huge data:

- algorithm choice matters a lot.
