# 🚀 NumPy: Vectorization, Broadcasting & Data Reshaping

> 🌟 **Explore the power of NumPy through efficient numerical computation, array operations, and flexible data manipulation.**

---

## 📌 1. Vectorization in NumPy

### 🔹 Introduction
Vectorization is the process of performing operations on entire arrays instead of using explicit Python loops. NumPy executes these operations efficiently, making code shorter, cleaner, and faster.

### 🔹 Why Vectorization?
- ⚡ Improves computational performance.
- 📉 Reduces the need for traditional loops.
- ✨ Makes code more readable and concise.
- 🔢 Simplifies mathematical operations on arrays.

### 🔹 Key Concepts
- Element-wise arithmetic operations
- Mathematical functions on arrays
- Comparison and logical operations
- Aggregation operations

### 🔹 Example
```python
import numpy as np

arr = np.array([10, 20, 30, 40, 50])

result = arr * 2

print(result)
```

**Output:**
```text
[ 20  40  60  80 100]
```

---

## 📌 2. Broadcasting in NumPy

### 🔹 Introduction
Broadcasting is a powerful NumPy mechanism that allows arithmetic operations between arrays of different shapes without explicitly replicating their data.

It automatically adjusts compatible array dimensions to perform element-wise operations.

### 🔹 Broadcasting Rules

NumPy compares array dimensions from right to left. Two dimensions are compatible when:

1. They are equal.
2. One of them is equal to 1.
3. If one array has fewer dimensions, missing dimensions are treated as 1 on the left.

### 🔹 Example
```python
import numpy as np

arr = np.array([10, 20, 30])

result = arr + 5

print(result)
```

**Output:**
```text
[15 25 35]
```

### 🔹 Applications
- Mathematical calculations
- Normalization of datasets
- Adding constants to arrays
- Performing operations on multidimensional arrays
- Efficient numerical computation

---

## 📌 3. Data Reshaping in NumPy

### 🔹 Introduction
Data reshaping refers to changing the dimensions or structure of an array without changing its underlying elements.

NumPy provides several functions to reorganize arrays according to computational requirements.

### 🔹 Important Reshaping Functions

| Function | Description |
|---|---|
| `reshape()` | Changes the shape of an array |
| `flatten()` | Converts an array into a one-dimensional copy |
| `ravel()` | Returns a flattened array, usually as a view when possible |
| `transpose()` | Interchanges array dimensions |
| `resize()` | Changes the size and shape of an array |
| `expand_dims()` | Adds a new dimension |
| `squeeze()` | Removes dimensions of size one |
| `concatenate()` | Joins arrays along an existing axis |
| `vstack()` | Stacks arrays vertically |
| `hstack()` | Stacks arrays horizontally |
| `split()` | Divides an array into multiple subarrays |

### 🔹 Example
```python
import numpy as np

arr = np.array([1, 2, 3, 4, 5, 6])

result = arr.reshape(2, 3)

print(result)
```

**Output:**
```text
[[1 2 3]
 [4 5 6]]
```

### 🔹 Applications
- Preparing datasets for machine learning.
- Converting one-dimensional data into multidimensional arrays.
- Organizing image data.
- Combining and splitting datasets.
- Changing data structures for mathematical operations.

---

## 🎯 Learning Objectives

After completing this practice, you should be able to:

- Understand and implement vectorized operations.
- Perform calculations without relying on explicit loops.
- Apply broadcasting rules to arrays of different shapes.
- Understand array dimension compatibility.
- Reshape and reorganize NumPy arrays.
- Combine, split, flatten, and transpose arrays.
- Prepare structured numerical data for further analysis.

---

## 💡 Key Takeaway

> **Vectorization makes operations faster, Broadcasting makes operations flexible, and Reshaping makes data organized.**

Together, these concepts form an essential foundation for efficient numerical computing and data manipulation using NumPy.

---

<div align="center">

### 🌐 DIGITAL PATHSALA

**Learn • Practice • Build • Grow**

*Turning concepts into practical skills, one step at a time.* 🚀

</div>