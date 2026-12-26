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


## 1.17 Important Notes

- Best, average and worst cases can each be analysed using O, Ω and Θ.
- **O:** Asymptotic upper bound.
- **Ω:** Asymptotic lower bound.
- **Θ:** Asymptotically tight bound.
- If upper and lower bounds have the same growth rate, we can use Θ.
- We generally focus on the upper bound when analysing algorithms.

**Remember:** Θ does not specifically represent average-case complexity.

---

## 1.18 Why Is It Called Asymptotic Analysis?

Asymptotic analysis studies the growth rate of a function as the input size approaches infinity.

We use another function g(n) to bound the growth of f(n) for sufficiently large values of n.

$$
n \rightarrow \infty
$$

It focuses on growth rates rather than exact running time.

---

## 1.19 Guidelines for Asymptotic Analysis

### 1. Loops

Multiply the number of iterations by the time taken per iteration.

```cpp
for (int i = 0; i < n; i++) {
    // O(1) work
}
```

$$
T(n)=c \cdot n=O(n)
$$

### 2. Nested Loops

For independent nested loops, multiply their iteration counts.

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // O(1) work
    }
}
```

$$
T(n)=c \cdot n \cdot n=O(n^2)
$$

### 3. Consecutive Statements

Add the time complexities and keep the dominant term.

$$
T(n)=O(1)+O(n)+O(n^2)=O(n^2)
$$

### 4. If-Else Statements

For worst-case analysis, consider the condition and the more expensive branch.

$$
T(n)=T_{condition}+\max(T_{if},T_{else})
$$

### 5. Logarithmic Complexity

When each iteration reduces the problem size by a constant fraction, the complexity is O(log n), assuming constant work per iteration.

```cpp
for (int i = 1; i < n; i *= 2) {
    // O(1) work
}
```

Values of i:

$$
1,2,4,8,16,\ldots
$$

After k doublings:

$$
2^k \geq n
$$

$$
k=\lceil\log_2 n\rceil
$$

Therefore:

$$
T(n)=O(\log n)
$$

**Example:** Binary search.

---

## 1.20 Properties of Asymptotic Notations

### 1. Transitivity

$$
f(n)=\Theta(g(n))
$$

$$
g(n)=\Theta(h(n))
$$

Then:

$$
f(n)=\Theta(h(n))
$$

Also valid for O and Ω.

### 2. Reflexivity

$$
f(n)=\Theta(f(n))
$$

Also valid for O and Ω.

### 3. Symmetry

$$
f(n)=\Theta(g(n))
$$

If and only if:

$$
g(n)=\Theta(f(n))
$$

### 4. Transpose Symmetry

$$
f(n)=O(g(n))
$$

If and only if:

$$
g(n)=\Omega(f(n))
$$

### 5. Constant Factor Rule

For any constant k > 0:

$$
O(kg(n))=O(g(n))
$$

### 6. Addition Rule

If f₁(n) = O(g₁(n)) and f₂(n) = O(g₂(n)), then:

$$
f_1(n)+f_2(n)=O(\max(g_1(n),g_2(n)))
$$

### 7. Multiplication Rule

If f₁(n) = O(g₁(n)) and f₂(n) = O(g₂(n)), then:

$$
f_1(n)f_2(n)=O(g_1(n)g_2(n))
$$

---

## 1.21 Commonly Used Logarithms and Summations

Important topics:

- Logarithmic identities
- Arithmetic series
- Geometric series
- Harmonic series
- Other summation formulas

---

## 1.22 Master Theorem for Divide and Conquer Recurrences

The Master Theorem determines the running time of divide-and-conquer algorithms without fully solving their recurrence relations.

### General Form

$$
T(n)=aT\left(\frac{n}{b}\right)+\Theta(n^k\log^p n)
$$

Where:

- **a:** Number of subproblems.
- **b:** Factor by which the problem size is reduced.
- **k:** Polynomial exponent of additional work.
- **p:** Logarithmic exponent of additional work.

Conditions: a ≥ 1, b > 1, k ≥ 0, and p is a real number.

### Case 1: a > b^k

$$
T(n)=\Theta(n^{\log_b a})
$$

### Case 2: a = b^k

**a. If p > -1:**

$$
T(n)=\Theta(n^{\log_b a}\log^{p+1}n)
$$

**b. If p = -1:**

$$
T(n)=\Theta(n^{\log_b a}\log\log n)
$$

**c. If p < -1:**

$$
T(n)=\Theta(n^{\log_b a})
$$

### Case 3: a < b^k

**a. If p ≥ 0:**

$$
T(n)=\Theta(n^k\log^p n)
$$

**b. If p < 0:**

$$
T(n)=O(n^k)
$$

### Example: Merge Sort

$$
T(n)=2T(n/2)+O(n)
$$

- a = 2
- b = 2
- k = 1
- p = 0

Since a = b^k, we apply Case 2(a).

$$
\boxed{T(n)=\Theta(n\log n)}
$$

### Quick Revision

| Condition | Result |
|---|---|
| a > b^k | Θ(n^(log_b a)) |
| a = b^k, p > -1 | Θ(n^(log_b a) log^(p+1) n) |
| a = b^k, p = -1 | Θ(n^(log_b a) log log n) |
| a = b^k, p < -1 | Θ(n^(log_b a)) |
| a < b^k, p ≥ 0 | Θ(n^k log^p n) |
| a < b^k, p < 0 | O(n^k) |


## 1.21 Commonly Used Logarithms and Summations

### 1. Logarithms

**Important properties:**

$$
\log(x^y)=y\log x
$$

$$
\log(xy)=\log x+\log y
$$

$$
\log\left(\frac{x}{y}\right)=\log x-\log y
$$

$$
\log\log n=\log(\log n)
$$

$$
\log^k n=(\log n)^k
$$

$$
a^{\log_b x}=x^{\log_b a}
$$

**Change of base:**

$$
\log_b x=\frac{\log_a x}{\log_a b}
$$

---

### 2. Arithmetic Series

$$
\sum_{k=1}^{n}k=1+2+3+\cdots+n
$$

$$
=\frac{n(n+1)}{2}
$$

**Time complexity:** Θ(n²)

---

### 3. Geometric Series

$$
\sum_{k=0}^{n}x^k=1+x+x^2+\cdots+x^n
$$

$$
=\frac{x^{n+1}-1}{x-1},\quad x\neq1
$$

For x = 1:

$$
\sum_{k=0}^{n}1=n+1
$$

---

### 4. Harmonic Series

$$
\sum_{k=1}^{n}\frac{1}{k}
=1+\frac12+\frac13+\cdots+\frac1n
$$

$$
\approx\log n
$$

**Time complexity:** Θ(log n)

---

### 5. Other Important Formulae

**Logarithmic summation:**

$$
\sum_{k=1}^{n}\log k\approx n\log n
$$

**Time complexity:** Θ(n log n)

**Power summation:**

$$
\sum_{k=1}^{n}k^p=1^p+2^p+\cdots+n^p
$$

$$
\approx\frac{n^{p+1}}{p+1},\quad p\geq0
$$

**Time complexity:** Θ(n^(p+1)) for fixed p ≥ 0.

---

### Quick Revision

| Summation | Growth Rate |
|-----------|-------------|
| Σ 1 | Θ(n) |
| Σ k | Θ(n²) |
| Σ k² | Θ(n³) |
| Σ k³ | Θ(n⁴) |
| Σ 1/k | Θ(log n) |
| Σ log k | Θ(n log n) |
| Σ kᵖ (p ≥ 0) | Θ(nᵖ⁺¹) |



## 1.24 Master Theorem for Subtract and Conquer Recurrences

### General Form

$$
T(n)=aT(n-b)+f(n)
$$

Where:

- a = Number of recursive subproblems.
- b = Reduction in problem size.
- f(n) = Additional work.
- f(n) = O(n^k).
- a > 0, b > 0, k ≥ 0.

### Cases

| Condition | Time Complexity |
|---|---|
| a < 1 | O(n^k) |
| a = 1 | O(n^(k+1)) |
| a > 1 | O(n^k · a^(n/b)) |

### Example

$$
T(n)=T(n-1)+n
$$

- a = 1
- b = 1
- k = 1

Therefore:

$$
T(n)=O(n^2)
$$

---

## 1.25 Variant of Subtraction and Conquer Master Theorem

### General Form

$$
T(n)=T(\alpha n)+T((1-\alpha)n)+\beta n
$$

Where:

- 0 < α < 1
- β > 0
- α and β are constants.

### Result

$$
T(n)=O(n\log n)
$$

This applies to divide-and-conquer algorithms that split problems into unequal, constant proportions.

---

## 1.26 Method of Guessing and Confirming

Also known as the **Substitution Method**.

Used when a recurrence cannot be directly solved using the Master Theorem.

### Steps

1. Guess the time complexity.
2. Assume the guess is true for smaller inputs.
3. Substitute into the recurrence.
4. Prove the result using mathematical induction.
5. Refine the guess if the proof fails.

### Example

$$
T(n)=\sqrt{n}T(\sqrt{n})+n
$$

Guess:

$$
T(n)=O(n\log\log n)
$$

Then verify the guess using induction.

---

## 1.27 Amortized Analysis

Amortized analysis determines the average cost per operation over a sequence of operations.

It guarantees a bound on the total cost without assuming any particular input distribution.

### Key Idea

- Most operations are inexpensive.
- Some operations are expensive but occur rarely.
- The expensive operations are spread across the entire sequence.

### Example: Dynamic Array

- Normal insertion: O(1)
- Resizing insertion: O(n)
- Amortized insertion: O(1)

### Amortized vs. Average Case

| Amortized Analysis | Average-Case Analysis |
|---|---|
| Analyzes a sequence of operations | Analyzes expected cost |
| No input distribution required | Requires a probability distribution |
| Guarantees a bound over the sequence | Gives an expected running time |

### Key Takeaway

Amortized analysis does not guarantee that every individual operation is cheap.
