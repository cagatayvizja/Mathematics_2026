### Exercise 15. Associativity of Multiplication and Different Calculation Paths

**Problem Statement:**
Given

$$
A = \begin{pmatrix} 1 & 2 & 0 \\\\ 0 & 1 & 1 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 0 \\\\ 2 & 1 \\\\ -1 & 3 \end{pmatrix}, \quad C = \begin{pmatrix} 2 & 1 \\\\ 0 & -1 \end{pmatrix}.
$$

Compute $(AB)C$ and $A(BC)$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

---

#### Step-by-Step Solution

##### Step 1: Compute $(AB)C$ — First Calculate $AB$
Matrix $A$ has size $2\times3$ and matrix $B$ has size $3\times2$. Since the inner dimensions match ($3 = 3$), the product $AB$ is defined and has size $2\times2$. Compute each entry of $AB$:

**Step 1a** — Entry $(1,1)$ (row $1$ of $A$ with column $1$ of $B$):

$$
(AB)_{11} = 1\cdot 1 + 2\cdot 2 + 0\cdot (-1) = 1 + 4 + 0 = 5
$$

**Step 1b** — Entry $(1,2)$ (row $1$ of $A$ with column $2$ of $B$):

$$
(AB)_{12} = 1\cdot 0 + 2\cdot 1 + 0\cdot 3 = 0 + 2 + 0 = 2
$$

**Step 1c** — Entry $(2,1)$ (row $2$ of $A$ with column $1$ of $B$):

$$
(AB)_{21} = 0\cdot 1 + 1\cdot 2 + 1\cdot (-1) = 0 + 2 - 1 = 1
$$

**Step 1d** — Entry $(2,2)$ (row $2$ of $A$ with column $2$ of $B$):

$$
(AB)_{22} = 0\cdot 0 + 1\cdot 1 + 1\cdot 3 = 0 + 1 + 3 = 4
$$

**Step 1e** — Assemble $AB$:

$$
AB = \begin{pmatrix} 5 & 2 \\\\ 1 & 4 \end{pmatrix}
$$

##### Step 2: Compute $(AB)C$ — Multiply $(AB)$ by $C$
Now multiply the $2\times2$ matrix $AB$ by the $2\times2$ matrix $C$ to obtain a $2\times2$ matrix:

**Step 2a** — Entry $(1,1)$:

$$
((AB)C)_{11} = 5\cdot 2 + 2\cdot 0 = 10 + 0 = 10
$$

**Step 2b** — Entry $(1,2)$:

$$
((AB)C)_{12} = 5\cdot 1 + 2\cdot (-1) = 5 - 2 = 3
$$

**Step 2c** — Entry $(2,1)$:

$$
((AB)C)_{21} = 1\cdot 2 + 4\cdot 0 = 2 + 0 = 2
$$

**Step 2d** — Entry $(2,2)$:

$$
((AB)C)_{22} = 1\cdot 1 + 4\cdot (-1) = 1 - 4 = -3
$$

**Step 2e** — Assemble $(AB)C$:

$$
(AB)C = \begin{pmatrix} 10 & 3 \\\\ 2 & -3 \end{pmatrix}
$$

##### Step 3: Compute $A(BC)$ — First Calculate $BC$
Matrix $B$ has size $3\times2$ and matrix $C$ has size $2\times2$. Since the inner dimensions match ($2 = 2$), the product $BC$ is defined and has size $3\times2$. Compute each entry of $BC$:

**Step 3a** — Row $1$ of $B$ with columns $1$ and $2$ of $C$:

$$
(BC)_{11} = 1\cdot 2 + 0\cdot 0 = 2, \qquad (BC)_{12} = 1\cdot 1 + 0\cdot (-1) = 1
$$

**Step 3b** — Row $2$ of $B$ with columns $1$ and $2$ of $C$:

$$
(BC)_{21} = 2\cdot 2 + 1\cdot 0 = 4, \qquad (BC)_{22} = 2\cdot 1 + 1\cdot (-1) = 1
$$

**Step 3c** — Row $3$ of $B$ with columns $1$ and $2$ of $C$:

$$
(BC)_{31} = (-1)\cdot 2 + 3\cdot 0 = -2, \qquad (BC)_{32} = (-1)\cdot 1 + 3\cdot (-1) = -4
$$

**Step 3d** — Assemble $BC$:

$$
BC = \begin{pmatrix} 2 & 1 \\\\ 4 & 1 \\\\ -2 & -4 \end{pmatrix}
$$

##### Step 4: Compute $A(BC)$ — Multiply $A$ by $(BC)$
Now multiply the $2\times3$ matrix $A$ by the $3\times2$ matrix $BC$ to obtain a $2\times2$ matrix:

**Step 4a** — Entry $(1,1)$:

$$
(A(BC))_{11} = 1\cdot 2 + 2\cdot 4 + 0\cdot (-2) = 2 + 8 + 0 = 10
$$

**Step 4b** — Entry $(1,2)$:

$$
(A(BC))_{12} = 1\cdot 1 + 2\cdot 1 + 0\cdot (-4) = 1 + 2 + 0 = 3
$$

**Step 4c** — Entry $(2,1)$:

$$
(A(BC))_{21} = 0\cdot 2 + 1\cdot 4 + 1\cdot (-2) = 0 + 4 - 2 = 2
$$

**Step 4d** — Entry $(2,2)$:

$$
(A(BC))_{22} = 0\cdot 1 + 1\cdot 1 + 1\cdot (-4) = 0 + 1 - 4 = -3
$$

**Step 4e** — Assemble $A(BC)$:

$$
A(BC) = \begin{pmatrix} 10 & 3 \\\\ 2 & -3 \end{pmatrix}
$$

##### Step 5: Compare the Results and the Number of Intermediate Operations
Comparing the two final matrices shows they are identical:

$$
(AB)C = \begin{pmatrix} 10 & 3 \\\\ 2 & -3 \end{pmatrix} = A(BC)
$$

To compare the computational cost, recall that multiplying an $m\times n$ matrix by an $n\times p$ matrix requires $m \cdot n \cdot p$ scalar multiplications and $m \cdot (n - 1) \cdot p$ scalar additions:

**Path 1 — Computing $(AB)C$:**
Multiplying $A_{2\times3}$ and $B_{3\times2}$ requires $2 \cdot 3 \cdot 2 = 12$ scalar multiplications and $2 \cdot (3 - 1) \cdot 2 = 8$ scalar additions. Then multiplying $(AB)_{2\times2}$ and $C_{2\times2}$ requires $2 \cdot 2 \cdot 2 = 8$ scalar multiplications and $2 \cdot (2 - 1) \cdot 2 = 4$ scalar additions. In total, Path 1 uses $12 + 8 = 20$ scalar multiplications and $8 + 4 = 12$ scalar additions ($32$ arithmetic operations).

**Path 2 — Computing $A(BC)$:**
Multiplying $B_{3\times2}$ and $C_{2\times2}$ requires $3 \cdot 2 \cdot 2 = 12$ scalar multiplications and $3 \cdot (2 - 1) \cdot 2 = 6$ scalar additions. Then multiplying $A_{2\times3}$ and $(BC)_{3\times2}$ requires $2 \cdot 3 \cdot 2 = 12$ scalar multiplications and $2 \cdot (3 - 1) \cdot 2 = 8$ scalar additions. In total, Path 2 uses $12 + 12 = 24$ scalar multiplications and $6 + 8 = 14$ scalar additions ($38$ arithmetic operations).

Thus, computing $(AB)C$ is more efficient than computing $A(BC)$, saving $4$ scalar multiplications and $2$ scalar additions because the intermediate product $AB$ shrinks the inner dimension from $3$ down to $2$ early on.

##### Step 6: Meaning of Associativity in This Example
Associativity of matrix multiplication means that when multiplying three conformable matrices in a fixed left-to-right order ($A$, then $B$, then $C$), how we group adjacent pairs with parentheses does not change the final product: $(AB)C = A(BC)$. Geometrically, both paths represent the exact same composite linear transformation (first applying $C$, then $B$, then $A$), while algebraically, associativity gives us the freedom to choose the grouping that minimizes the number of intermediate calculations without altering the answer.
