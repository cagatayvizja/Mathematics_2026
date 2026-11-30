### Exercise 4. Matrix Multiplication and Noncommutativity

**Problem Statement:**
For

$$
A = \begin{pmatrix} 1 & 2 \\\\ 0 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 2 & 0 \\\\ 3 & 1 \end{pmatrix}
$$

compute $AB$ and $BA$. Is $AB=BA$? Use this example to explain what noncommutativity of matrix multiplication means.

---

#### Step-by-Step Solution

##### Step 1: Compute $AB$
Both $A$ and $B$ have size $2\times2$, so $AB$ is defined and has size $2\times2$. The entry in row $i$ and column $j$ of $AB$ is the dot product of row $i$ of $A$ and column $j$ of $B$.

**Step 1a** — Entry $(1,1)$:

$$
(AB)_{11} = 1\cdot 2 + 2\cdot 3 = 2 + 6 = 8
$$

**Step 1b** — Entry $(1,2)$:

$$
(AB)_{12} = 1\cdot 0 + 2\cdot 1 = 0 + 2 = 2
$$

**Step 1c** — Entry $(2,1)$:

$$
(AB)_{21} = 0\cdot 2 + 1\cdot 3 = 0 + 3 = 3
$$

**Step 1d** — Entry $(2,2)$:

$$
(AB)_{22} = 0\cdot 0 + 1\cdot 1 = 0 + 1 = 1
$$

**Step 1e** — Resulting matrix $AB$:

$$
AB = \begin{pmatrix} 8 & 2 \\\\ 3 & 1 \end{pmatrix}
$$

##### Step 2: Compute $BA$
Both $B$ and $A$ have size $2\times2$, so $BA$ is also defined and has size $2\times2$. The entry in row $i$ and column $j$ of $BA$ is the dot product of row $i$ of $B$ and column $j$ of $A$.

**Step 2a** — Entry $(1,1)$:

$$
(BA)_{11} = 2\cdot 1 + 0\cdot 0 = 2 + 0 = 2
$$

**Step 2b** — Entry $(1,2)$:

$$
(BA)_{12} = 2\cdot 2 + 0\cdot 1 = 4 + 0 = 4
$$

**Step 2c** — Entry $(2,1)$:

$$
(BA)_{21} = 3\cdot 1 + 1\cdot 0 = 3 + 0 = 3
$$

**Step 2d** — Entry $(2,2)$:

$$
(BA)_{22} = 3\cdot 2 + 1\cdot 1 = 6 + 1 = 7
$$

**Step 2e** — Resulting matrix $BA$:

$$
BA = \begin{pmatrix} 2 & 4 \\\\ 3 & 7 \end{pmatrix}
$$

##### Step 3: Check Whether $AB = BA$
Comparing corresponding entries of $AB$ and $BA$:

$$
\begin{pmatrix} 8 & 2 \\\\ 3 & 1 \end{pmatrix} \neq \begin{pmatrix} 2 & 4 \\\\ 3 & 7 \end{pmatrix}
$$

Since $(AB)_{11} = 8 \neq 2 = (BA)_{11}$ and $(AB)_{12} = 2 \neq 4 = (BA)_{12}$, we conclude that:

$$
AB \neq BA
$$

##### Step 4: Meaning of Noncommutativity
For real numbers, multiplication is commutative ($a\cdot b = b\cdot a$). For matrices, multiplication is noncommutative, meaning that the order of multiplication matters: reversing the order of the factors generally changes the result ($AB \neq BA$ in general). Here, $AB$ pairs rows of $A$ with columns of $B$, whereas $BA$ pairs rows of $B$ with columns of $A$, giving two different matrices.
