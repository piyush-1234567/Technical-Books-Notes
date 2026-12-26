# Big-O Notation – Solved Examples

## Definition

A function f(n) is O(g(n)) if there exist constants c > 0 and n₀ ≥ 1 such that:

$$
0 \leq f(n) \leq c \cdot g(n)
$$

For every n ≥ n₀.

---

## Example 1

**Find the upper bound of:**

$$
f(n)=3n+8
$$

### Solution

The highest-degree term is n.

Assume:

$$
f(n)=O(n)
$$

According to the definition:

$$
3n+8 \leq cn
$$

Choose c = 4.

$$
3n+8 \leq 4n
$$

$$
8 \leq n
$$

Therefore, the inequality holds for all n ≥ 8.

### Final Answer

$$
\boxed{f(n)=O(n)}
$$

- c = 4
- n₀ = 8

---

## Example 2

**Find the upper bound of:**

$$
f(n)=n^2+1
$$

### Solution

The highest-degree term is n².

Assume:

$$
f(n)=O(n^2)
$$

Choose c = 2.

$$
n^2+1 \leq 2n^2
$$

$$
1 \leq n^2
$$

Therefore, the inequality holds for all n ≥ 1.

### Final Answer

$$
\boxed{f(n)=O(n^2)}
$$

- c = 2
- n₀ = 1

---

## Example 3

**Find the upper bound of:**

$$
f(n)=n^4+100n^2+50
$$

### Solution

The highest-degree term is n⁴.

Assume:

$$
f(n)=O(n^4)
$$

Choose c = 2.

$$
n^4+100n^2+50 \leq 2n^4
$$

Rearranging:

$$
100n^2+50 \leq n^4
$$

For n ≥ 11:

$$
100(11)^2+50 \leq 11^4
$$

$$
12150 \leq 14641
$$

For all n ≥ 11, we have n² ≥ 121, so:

$$
100n^2+50 \leq 101n^2 \leq n^4
$$

Hence, the inequality holds for every n ≥ 11.

### Final Answer

$$
\boxed{f(n)=O(n^4)}
$$

- c = 2
- n₀ = 11

---

## Example 4

**Find the upper bound of:**

$$
f(n)=2n^3-2n^2
$$

### Solution

The highest-degree term is n³.

Assume:

$$
f(n)=O(n^3)
$$

Since we are subtracting a non-negative term:

$$
2n^3-2n^2 \leq 2n^3
$$

Also, for n ≥ 1:

$$
2n^3-2n^2=2n^2(n-1)\geq0
$$

Therefore, we can choose c = 2.

### Final Answer

$$
\boxed{f(n)=O(n^3)}
$$

- c = 2
- n₀ = 1

---

## Example 5

**Find the upper bound of:**

$$
f(n)=n
$$

### Solution

Assume:

$$
f(n)=O(n)
$$

According to the definition:

$$
n \leq cn
$$

Choose c = 1.

$$
n \leq 1\cdot n
$$

The inequality holds for all n ≥ 1.

### Final Answer

$$
\boxed{f(n)=O(n)}
$$

- c = 1
- n₀ = 1

---

## Example 6

**Find the upper bound of:**

$$
f(n)=410
$$

### Solution

Since 410 is a constant, its growth does not depend on n.

Assume:

$$
f(n)=O(1)
$$

Choose c = 410.

$$
410 \leq 410\cdot1
$$

The inequality holds for all n ≥ 1.

### Final Answer

$$
\boxed{f(n)=O(1)}
$$

- c = 410
- n₀ = 1

---

## Summary

| Example | Function | Big-O | c | n₀ |
|---------|----------|-------|---|----|
| 1 | 3n + 8 | O(n) | 4 | 8 |
| 2 | n² + 1 | O(n²) | 2 | 1 |
| 3 | n⁴ + 100n² + 50 | O(n⁴) | 2 | 11 |
| 4 | 2n³ − 2n² | O(n³) | 2 | 1 |
| 5 | n | O(n) | 1 | 1 |
| 6 | 410 | O(1) | 410 | 1 |

---

## Key Takeaways

- Identify the highest-degree term.
- Choose a suitable constant c.
- Solve the inequality to find n₀.
- Ensure the inequality holds for every n ≥ n₀.
- Different combinations of c and n₀ can be valid.
- Constants are not necessarily unique.
- Subtracting a non-negative term makes finding an upper bound easier.



# Omega (Ω) Notation – Solved Examples

## Definition

Omega notation represents the asymptotic lower bound of a function.

A function f(n) = Ω(g(n)) if there exist positive constants c and n₀ such that:

$$
0 \leq c \cdot g(n) \leq f(n)
$$

For every n ≥ n₀.

---

## Example 1

**Find the lower bound for:**

$$
f(n)=5n^2
$$

### Solution

Assume:

$$
f(n)=\Omega(n^2)
$$

According to the definition:

$$
0 \leq cn^2 \leq 5n^2
$$

Dividing both sides by n²:

$$
c \leq 5
$$

Choose c = 5.

$$
5n^2 \leq 5n^2
$$

The inequality holds for every n ≥ 1.

### Final Answer

$$
\boxed{5n^2=\Omega(n^2)}
$$

- c = 5
- n₀ = 1

---

## Example 2

**Prove that:**

$$
f(n)=100n+5 \neq \Omega(n^2)
$$

### Solution

Assume that:

$$
100n+5=\Omega(n^2)
$$

According to the definition:

$$
0 \leq cn^2 \leq 100n+5
$$

For n ≥ 1:

$$
100n+5 \leq 105n
$$

Therefore:

$$
cn^2 \leq 105n
$$

Dividing both sides by n:

$$
cn \leq 105
$$

$$
n \leq \frac{105}{c}
$$

### Contradiction

Since c is a positive constant, n cannot remain smaller than a fixed constant for all sufficiently large n.

Therefore, no valid c and n₀ exist.

### Final Answer

$$
\boxed{100n+5 \notin \Omega(n^2)}
$$

---

## Example 3

**Find the tight bounds:**

### Case 1

$$
f(n)=2n
$$

Since constant factors are ignored asymptotically:

$$
\boxed{2n=\Theta(n)}
$$

### Case 2

$$
f(n)=n^3
$$

$$
\boxed{n^3=\Theta(n^3)}
$$

---

## Key Takeaways

- Omega (Ω) represents the lower bound.
- Choose a suitable positive constant c.
- The inequality must hold for every n ≥ n₀.
- To disprove Omega, show that no valid constants exist.
- Lower-order terms and constant factors do not change asymptotic growth.
# Theta (Θ) Notation – Solved Examples

## Definition

Theta notation represents the asymptotically tight bound of a function.

For f(n) = Θ(g(n)), there must exist positive constants c₁, c₂ and n₀ such that:

$$
0 \leq c_1g(n) \leq f(n) \leq c_2g(n)
$$

For every n ≥ n₀.

---

## Example 1

**Find the Theta bound for:**

$$
f(n)=\frac{n^2}{2}-\frac{n}{2}
$$

### Solution

Choose g(n) = n².

$$
\frac{n^2}{5}\leq\frac{n^2}{2}-\frac{n}{2}\leq n^2
$$

The inequality holds for every n ≥ 2.

Therefore:

$$
\boxed{f(n)=\Theta(n^2)}
$$

- c₁ = 1/5
- c₂ = 1
- n₀ = 2

---

## Example 2

**Prove that:**

$$
n\notin\Theta(n^2)
$$

### Solution

Assume:

$$
n=\Theta(n^2)
$$

According to the definition:

$$
c_1n^2\leq n\leq c_2n^2
$$

Consider the lower bound:

$$
c_1n^2\leq n
$$

Dividing both sides by n:

$$
c_1n\leq1
$$

$$
n\leq\frac{1}{c_1}
$$

### Contradiction

Since c₁ is a positive constant, n cannot remain less than or equal to a fixed constant for all sufficiently large n.

Therefore:

$$
\boxed{n\notin\Theta(n^2)}
$$

---

## Example 3

**Prove that:**

$$
6n^3\notin\Theta(n^2)
$$

### Solution

Assume:

$$
6n^3=\Theta(n^2)
$$

According to the definition:

$$
c_1n^2\leq6n^3\leq c_2n^2
$$

Consider the upper bound:

$$
6n^3\leq c_2n^2
$$

Dividing both sides by n²:

$$
6n\leq c_2
$$

$$
n\leq\frac{c_2}{6}
$$

### Contradiction

Since c₂ is a constant, this inequality cannot hold for all sufficiently large n.

Therefore:

$$
\boxed{6n^3\notin\Theta(n^2)}
$$

---

## Example 4

**Prove that:**

$$
n\notin\Theta(\log n)
$$

### Solution

Assume:

$$
n=\Theta(\log n)
$$

According to the definition:

$$
c_1\log n\leq n\leq c_2\log n
$$

Consider the upper bound:

$$
n\leq c_2\log n
$$

Rearranging:

$$
c_2\geq\frac{n}{\log n}
$$

### Contradiction

As n increases, n/log n grows without bound.

Therefore, no fixed positive constant c₂ can satisfy the inequality for all sufficiently large n.

$$
\boxed{n\notin\Theta(\log n)}
$$

---

## Summary

| Example | Function | Theta Bound |
|---------|----------|-------------|
| 1 | n²/2 − n/2 | Θ(n²) |
| 2 | n | Not Θ(n²) |
| 3 | 6n³ | Not Θ(n²) |
| 4 | n | Not Θ(log n) |

## Key Takeaways

- Theta represents both upper and lower bounds.
- Both bounds must hold for every n ≥ n₀.
- If either bound fails, the function is not Theta of that growth rate.
- Constant multipliers do not affect asymptotic growth.
