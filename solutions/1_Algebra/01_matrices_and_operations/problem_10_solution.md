### Exercise 10. Columns of a Matrix Product

**Problem Statement:**
Given

$$A = \begin{pmatrix} 1 & 2 & 0 \\\\ 0 & 1 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & 2 \\\\ -1 & 0 \\\\ 3 & 1 \end{pmatrix}.$$

Denote the columns of $B$ by $b_1, b_2$.

1. Compute $Ab_1$ and $Ab_2$.
2. Compute the matrix $AB$.
3. Compare the results and explain why the columns of $AB$ are exactly the vectors $Ab_1$ and $Ab_2$.

---

#### Step-by-Step Solution

##### Step 1: Identify the Columns $b_1$ and $b_2$ of $B$
Reading the first and second columns of the $3\times2$ matrix $B$ gives two $3\times1$ column vectors:

$$b_1 = \begin{pmatrix} 1 \\\\ -1 \\\\ 3 \end{pmatrix}, \qquad b_2 = \begin{pmatrix} 2 \\\\ 0 \\\\ 1 \end{pmatrix}$$

##### Step 2: Compute $Ab_1$
Matrix $A$ has size $2\times3$ and $b_1$ has size $3\times1$, so $Ab_1$ is defined and has size $2\times1$. Compute each entry using the dot product of a row of $A$ with $b_1$:

$$(Ab_1)_{11} = 1\cdot 1 + 2\cdot (-1) + 0\cdot 3 = 1 - 2 + 0 = -1$$

$$(Ab_1)_{21} = 0\cdot 1 + 1\cdot (-1) + 1\cdot 3 = 0 - 1 + 3 = 2$$

Assembling these entries gives:

$$Ab_1 = \begin{pmatrix} -1 \\\\ 2 \end{pmatrix}$$

##### Step 3: Compute $Ab_2$
Matrix $A$ has size $2\times3$ and $b_2$ has size $3\times1$, so $Ab_2$ is defined and has size $2\times1$. Compute each entry using the dot product of a row of $A$ with $b_2$:

$$(Ab_2)_{11} = 1\cdot 2 + 2\cdot 0 + 0\cdot 1 = 2 + 0 + 0 = 2$$

$$(Ab_2)_{21} = 0\cdot 2 + 1\cdot 0 + 1\cdot 1 = 0 + 0 + 1 = 1$$

Assembling these entries gives:

$$Ab_2 = \begin{pmatrix} 2 \\\\ 1 \end{pmatrix}$$

##### Step 4: Compute the Matrix $AB$
Matrix $A$ has size $2\times3$ and matrix $B$ has size $3\times2$. Since the inner dimensions match ($3 = 3$), the product $AB$ is defined and has size $2\times2$.

**Step 4a** — Entry $(1,1)$ (row $1$ of $A$ with column $1$ of $B$):

$$(AB)_{11} = 1\cdot 1 + 2\cdot (-1) + 0\cdot 3 = 1 - 2 + 0 = -1$$

**Step 4b** — Entry $(1,2)$ (row $1$ of $A$ with column $2$ of $B$):

$$(AB)_{12} = 1\cdot 2 + 2\cdot 0 + 0\cdot 1 = 2 + 0 + 0 = 2$$

**Step 4c** — Entry $(2,1)$ (row $2$ of $A$ with column $1$ of $B$):

$$(AB)_{21} = 0\cdot 1 + 1\cdot (-1) + 1\cdot 3 = 0 - 1 + 3 = 2$$

**Step 4d** — Entry $(2,2)$ (row $2$ of
