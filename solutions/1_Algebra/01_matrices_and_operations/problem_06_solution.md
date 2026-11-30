### Exercise 6. Transpose

**Problem Statement:**
For

$$A = \begin{pmatrix} 1 & 2 & 3 \\\\ 4 & 5 & 6 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & 0 \\\\ 2 & 1 \\\\ -1 & 3 \end{pmatrix}$$

compute $A^T$, $B^T$, and $AB$. Then verify in this example that

$$(AB)^T = B^T A^T.$$

---

#### Step-by-Step Solution

##### Step 1: Compute $A^T$
Matrix $A$ has size $2\times3$. Taking the transpose swaps its rows and columns, giving a matrix $A^T$ of size $3\times2$ where row $i$ of $A$ becomes column $i$ of $A^T$:

$$A^T = \begin{pmatrix} 1 & 4 \\\\ 2 & 5 \\\\ 3 & 6 \end{pmatrix}$$

##### Step 2: Compute $B^T$
Matrix $B$ has size $3\times2$. Taking the transpose swaps its rows and columns, giving a matrix $B^T$ of size $2\times3$ where row $i$ of $B$ becomes column $i$ of $B^T$:

$$B^T = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 1 & 3 \end{pmatrix}$$

##### Step 3: Compute $AB$
Matrix $A$ has size $2\times3$ and matrix $B$ has size $3\times2$. Since the inner dimensions match ($3 = 3$), the product $AB$ is defined and has size $2\times2$.

**Step 3a** — Entry $(1,1)$ (row $1$ of $A$ with column $1$ of $B$):

$$(AB)_{11} = 1\cdot 1 + 2\cdot 2 + 3\cdot (-1) = 1 + 4 - 3 = 2$$

**Step 3b** — Entry $(1,2)$ (row $1$ of $A$ with column $2$ of $B$):

$$(AB)_{12} = 1\cdot 0 + 2\cdot 1 + 3\cdot 3 = 0 + 2 + 9 = 11$$

**Step 3c** — Entry $(2,1)$ (row $2$ of $A$ with column $1$ of $B$):

$$(AB)_{21} = 4\cdot 1 + 5\cdot 2 + 6\cdot (-1) = 4 + 10 - 6 = 8$$

**Step 3d** — Entry $(2,2)$ (row $2$ of $A$ with column $2$ of $B$):

$$(AB)_{22} = 4\cdot 0 + 5\cdot 1 + 6\cdot 3 = 0 + 5 + 18 = 23$$

**Step 3e** — Assemble $AB$:

$$AB = \begin{pmatrix} 2 & 11 \\\\ 8 & 23 \end{pmatrix}$$

##### Step 4: Compute $(AB)^T$ (Left-Hand Side)
Transpose the $2\times2$ matrix $AB$ from Step 3e by swapping its rows and columns:

$$(AB)^T = \begin{pmatrix} 2 & 8 \\\\ 11 & 23 \end{pmatrix}$$

##### Step 5: Compute $B^T A^T$ (Right-
