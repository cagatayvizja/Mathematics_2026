### Exercise 5. Matrix Times Vector

**Problem Statement:**
Let

$$
A = \begin{pmatrix} 2 & -1 \\\\ 1 & 3 \end{pmatrix}, \qquad x = \begin{pmatrix} 4 \\\\ 2 \end{pmatrix}.
$$

Compute $Ax$. Then express $Ax$ as a linear combination of the columns of $A$, with coefficients coming from the vector $x$.

---

#### Step-by-Step Solution

##### Step 1: Check Dimension Compatibility
Matrix $A$ has size $2\times2$ and vector $x$ has size $2\times1$. Since the number of columns of $A$ ($2$) equals the number of rows of $x$ ($2$), the product $Ax$ is defined and produces a $2\times1$ column vector.

##### Step 2: Compute the First Entry of $Ax$
Take the dot product of row $1$ of $A$, which is $\begin{pmatrix} 2 & -1 \end{pmatrix}$, with the column vector $x = \begin{pmatrix} 4 \\\\ 2 \end{pmatrix}$:

$$
(Ax)_{11} = 2\cdot 4 + (-1)\cdot 2 = 8 - 2 = 6
$$

##### Step 3: Compute the Second Entry of $Ax$
Take the dot product of row $2$ of $A$, which is $\begin{pmatrix} 1 & 3 \end{pmatrix}$, with the column vector $x = \begin{pmatrix} 4 \\\\ 2 \end{pmatrix}$:

$$
(Ax)_{21} = 1\cdot 4 + 3\cdot 2 = 4 + 6 = 10
$$

##### Step 4: Assemble the Product Vector $Ax$
Combining both entries gives:

$$
Ax = \begin{pmatrix} 6 \\\\ 10 \end{pmatrix}
$$

##### Step 5: Identify the Columns of $A$ and the Entries of $x$
Let $c_1$ and $c_2$ denote the first and second columns of $A$, and let $x_1 = 4$ and $x_2 = 2$ be the entries of $x$:

$$
c_1 = \begin{pmatrix} 2 \\\\ 1 \end{pmatrix}, \qquad c_2 = \begin{pmatrix} -1 \\\\ 3 \end{pmatrix}
$$

##### Step 6: Express $Ax$ as a Linear Combination of the Columns of $A$
Multiply each column of $A$ by its corresponding entry from $x$ and add the resulting vectors:

$$
Ax = 4\begin{pmatrix} 2 \\\\ 1 \end{pmatrix} + 2\begin{pmatrix} -1 \\\\ 3 \end{pmatrix} = \begin{pmatrix} 8 \\\\ 4 \end{pmatrix} + \begin{pmatrix} -2 \\\\ 6 \end{pmatrix} = \begin{pmatrix} 6 \\\\ 10 \end{pmatrix}
$$

This shows that $Ax$ is a linear combination of the columns of $A$ with scalar weights (coefficients) $4$ and $2$.
