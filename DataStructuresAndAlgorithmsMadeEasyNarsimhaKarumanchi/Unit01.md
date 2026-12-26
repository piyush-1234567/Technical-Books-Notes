# Chapter 1: Analysis of Algorithms

## 1.1 Variables

- A variable is a named placeholder used to store data.
- Similar to mathematical variables such as `x` and `y`.
- Variables allow programs to store and manipulate values.

### Example

```cpp
int x = 10;
```

---

## 1.2 Data Types

A data type defines the set of values a variable can hold.

### Types of Data Types

1. Primitive Data Types
2. User-Defined Data Types

### 1. Primitive Data Types

Predefined data types provided by programming languages.

| Data Type | Purpose |
|-----------|---------|
| `int` | Integer numbers |
| `float` | Decimal numbers |
| `double` | Higher-precision decimal numbers |
| `char` | Single character |
| `bool` | True or False |

### Memory and Data Types

- Computer memory stores data in binary (0s and 1s).
- Data types simplify programming.
- Memory size depends on the language and implementation.
- The range of values depends on the number of allocated bits.

### Signed Integer Range

**Formula:**

\[
-2^{n-1} \text{ to } 2^{n-1}-1
\]

Where `n` is the number of bits.

| Size | Range |
|------|-------|
| 16-bit | -32,768 to 32,767 |
| 32-bit | -2,147,483,648 to 2,147,483,647 |

### 2. User-Defined Data Types

Data types created by programmers using existing data types.

**Examples:**
- Structures
- Classes
- Enums

### Example

```cpp
struct Student {
    int age;
    float marks;
};
```

---

## Key Takeaways

- **Variable:** A named placeholder for storing data.
- **Data Type:** Defines the possible values and operations.
- **Primitive Data Type:** Predefined by the language.
- **User-Defined Data Type:** Created by the programmer.
- **Memory:** Ultimately stores data in binary.

# Chapter 1: Analysis of Algorithms

## 1.3 Data Structures

A data structure is a way of organizing and storing data efficiently.

### Types of Data Structures

- **Linear:** Elements are accessed sequentially.
  - Examples: Arrays, Linked Lists, Stacks, Queues.
- **Non-Linear:** Elements are organized hierarchically or as networks.
  - Examples: Trees, Graphs.

---

## 1.4 Abstract Data Types (ADTs)

An ADT defines data and its supported operations without specifying implementation details.

### Components

1. Declaration of data.
2. Declaration of operations.

### Example: Stack

Follows **LIFO (Last In, First Out)**.

- `push()` – Insert an element.
- `pop()` – Remove the top element.
- `top()` – Return the top element.
- `size()` – Return the number of elements.

### Common ADTs

- Stack
- Queue
- Priority Queue
- Linked List
- Dictionary
- Graph
- Binary Tree
- Disjoint Set

---

## 1.5 What is an Algorithm?

An algorithm is a finite sequence of unambiguous, step-by-step instructions to solve a problem.

### Two Main Criteria

- **Correctness:** Produces the correct result in finite steps.
- **Efficiency:** Uses time and memory effectively.

---

## 1.6 Why Analysis of Algorithms?

- Multiple algorithms can solve the same problem.
- Analysis helps identify the most efficient algorithm.
- Compares algorithms based on time and space requirements.

---

## 1.7 Goal of Algorithm Analysis

To compare algorithms based on:

- Running time.
- Memory consumption.
- Implementation effort.

---

## 1.8 Running Time Analysis

Running time analysis determines how execution time increases with input size.

### Examples of Input Size

| Problem | Input Size |
|---|---|
| Array | Number of elements |
| Polynomial | Degree |
| Matrix | Number of elements |
| Integer | Number of bits |
| Graph | Vertices and edges |

---

## 1.9 How to Compare Algorithms

### Ineffective Methods

- Actual execution time depends on hardware.
- Statement count depends on programming language and coding style.

### Effective Method

Represent running time as a mathematical function of input size:

$$
T(n)=f(n)
$$

Where:

- `n` = Input size.
- `T(n)` = Running time function.

This enables machine-independent comparison.

---

## 1.10 Rate of Growth

The rate at which an algorithm's running time increases with input size.

### Example

$$
T(n)=n^4+2n^2+100n+500
$$

For sufficiently large `n`, the highest-order term dominates.

$$
T(n)=\Theta(n^4)
$$

### Rules

- Ignore lower-order terms.
- Ignore constant factors.
- Consider the dominant term.

---

## 1.11 Commonly Used Rates of Growth

| Complexity | Name |
|---|---|
| O(1) | Constant |
| O(log n) | Logarithmic |
| O(n) | Linear |
| O(n log n) | Linearithmic |
| O(n²) | Quadratic |
| O(n³) | Cubic |
| O(2ⁿ) | Exponential |
| O(n!) | Factorial |

### Order of Growth (Best to Worst)

$$
1<\log n<n<n\log n<n^2<n^3<2^n<n!
$$

---

## Key Takeaways

- **Data Structure:** Organization of data.
- **ADT:** Data and its operations, independent of implementation.
- **Algorithm:** Step-by-step problem-solving procedure.
- **Time Complexity:** Growth of computational time.
- **Space Complexity:** Growth of memory usage.
- **Rate of Growth:** How running time scales with input size.
## 1.12 Types of Analysis

There are three types of algorithm analysis for a given input size `n`:

- **Best Case:** Minimum time taken by an algorithm.
- **Worst Case:** Maximum time taken by an algorithm.
- **Average Case:** Expected running time over a given input distribution.

### Example: Linear Search

| Case | Condition | Complexity |
|------|-----------|------------|
| Best | Element at first position | O(1) |
| Average | Uniformly distributed target position | O(n) |
| Worst | Element at last position or absent | O(n) |

### Relationship

$$
T_{best}(n) \leq T_{avg}(n) \leq T_{worst}(n)
$$

---

## 1.13 Asymptotic Notation

Asymptotic notation describes the growth of an algorithm's running time for sufficiently large input sizes.

### Types of Asymptotic Notations

| Notation | Meaning |
|----------|---------|
| Big-O (O) | Upper Bound |
| Big-Omega (Ω) | Lower Bound |
| Big-Theta (Θ) | Tight Bound |

---

## 1.14 Big-O Notation (Upper Bound)

Big-O notation represents an asymptotic upper bound on a function's growth rate.

### Mathematical Definition

$$
f(n) = O(g(n))
$$

If there exist positive constants `c` and `n₀` such that:

$$
0 \leq f(n) \leq c \cdot g(n)
$$

For all $n \geq n_0$.

### Terminology

- `f(n)` – Actual running time function.
- `g(n)` – Upper bounding function.
- `c` – Positive constant.
- `n₀` – Threshold input size.

### Example

$$
f(n) = n^4 + 100n^2 + 10n + 50
$$

The dominant term is $n^4$.

$$
\boxed{f(n) = O(n^4)}
$$

### Rules of Big-O

- Ignore constant factors.
- Ignore lower-order terms.
- Consider sufficiently large input sizes.
- Focus on the dominant term.

### Examples

| Function | Big-O |
|----------|-------|
| 5 | O(1) |
| 3n + 10 | O(n) |
| 5n² + 2n + 1 | O(n²) |
| 4n³ + 10n² | O(n³) |
| 2log(n) + 5 | O(log n) |

### Important Points

- Big-O is an upper bound, not necessarily a tight upper bound.
- O(n²) includes functions with growth rates such as O(1), O(n), and O(n log n).
- Big-O does not necessarily represent the worst case; it can describe any case.
- Prefer the tightest valid upper bound.

---

## Key Takeaways

- **Best Case:** Minimum running time.
- **Worst Case:** Maximum running time.
- **Average Case:** Expected running time.
- **Big-O:** Asymptotic upper bound.
- **Threshold (n₀):** Input size beyond which the bound holds.


## 1.15 Omega (Ω) Notation – Lower Bound

Omega notation represents the **asymptotic lower bound** of a function.

It describes the minimum rate of growth of an algorithm's running time for sufficiently large input sizes.

### Definition

A function f(n) is Ω(g(n)) if there exist positive constants c and n₀ such that:

$$
0 \leq c \cdot g(n) \leq f(n)
$$

For every n ≥ n₀.

### Example

Given:

$$
f(n)=100n^2+10n+50
$$

The highest-degree term is n².

Choose c = 100.

$$
100n^2 \leq 100n^2+10n+50
$$

The inequality holds for every n ≥ 1.

### Final Answer

$$
\boxed{f(n)=\Omega(n^2)}
$$

- c = 100
- n₀ = 1

### Key Takeaways

- Omega notation represents the lower bound.
- Identify the dominant term.
- Choose a suitable positive constant c.
- Find n₀ such that the inequality holds for every n ≥ n₀.
- Different combinations of c and n₀ can be valid.

### Big-O vs. Omega

| Property | Big-O (O) | Omega (Ω) |
|----------|-----------|-----------|
| Bound | Upper bound | Lower bound |
| Inequality | f(n) ≤ c·g(n) | f(n) ≥ c·g(n) |
| Objective | Tightest upper bound | Tightest lower bound |

## 1.16 Theta (Θ) Notation – Tight Bound

Theta notation represents the **asymptotically tight bound** of a function.

When Big-O and Omega have the same order of growth, we can use Theta notation.

### Definition

A function f(n) = Θ(g(n)) if there exist positive constants c₁, c₂ and n₀ such that:

$$
0 \leq c_1g(n) \leq f(n) \leq c_2g(n)
$$

For every n ≥ n₀.

### Example

Given:

$$
f(n)=10n+n
$$

$$
f(n)=11n
$$

- Upper bound: O(n)
- Lower bound: Ω(n)
- Tight bound: Θ(n)

### Key Takeaways

- Theta provides both upper and lower bounds.
- Both bounds must have the same order of growth.
- Constant factors and lower-order terms are ignored.
- Theta does not specifically represent average-case complexity.

### Comparison

| Notation | Meaning | Bound |
|----------|---------|-------|
| O | Big-O | Upper |
| Ω | Omega | Lower |
| Θ | Theta | Tight |
