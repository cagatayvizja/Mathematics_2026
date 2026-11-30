### Exercise 8. Row Operations and Their Reversibility

**Problem Statement:**
For

$$
A = \begin{pmatrix} 1 & 2 & -1 \\\\ 2 & 4 & 1 \\\\ -1 & 1 & 3 \end{pmatrix}
$$

perform, in order:

1. $R_2\leftarrow R_2-2R_1$,
2. $R_3\leftarrow R_3+R_1$,
3. interchange $R_2$ and $R_3$.

Write the matrix after each step. Then, for each of the three operations, state an operation that reverses it.

---

#### Step-by-Step Solution

##### Step 1: Perform Operation 1 ($R_2 \leftarrow R_2 - 2R_1$)
Multiply row $1$ by $2$ and subtract it entry by entry from row $2$:

$$
R_1 = \begin{pmatrix} 1 & 2 & -1 \end{pmatrix}, \qquad 2R_1 = \begin{pmatrix} 2 & 4 & -2 \end{pmatrix}
$$

$$
R_2^{\text{new}} = R_2 - 2R_1 = \begin{pmatrix} 2 - 2 & 4 - 4 & 1 - (-2) \end{pmatrix} = \begin{pmatrix} 0 & 0 & 3 \end{pmatrix}
$$

Replacing row $2$ while keeping rows $1$ and $3$ unchanged gives:

$$
A^{(1)} = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 0 & 3 \\\\ -1 & 1 & 3 \end{pmatrix}
$$

##### Step 2: Perform Operation 2 ($R_3 \leftarrow R_3 + R_1$)
Using $A^{(1)}$ from Step 1, add row $1$ entry by entry to row $3$:

$$
R_3^{\text{new}} = R_3 + R_1 = \begin{pmatrix} -1 + 1 & 1 + 2 & 3 + (-1) \end{pmatrix} = \begin{pmatrix} 0 & 3 & 2 \end{pmatrix}
$$

Replacing row $3$ while keeping rows $1$ and $2$ unchanged gives:

$$
A^{(2)} = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 0 & 3 \\\\ 0 & 3 & 2 \end{pmatrix}
$$

##### Step 3: Perform Operation 3 (Interchange $R_2$ and $R_3$)
Swap row $2$ and row $3$ of $A^{(2)}$ while leaving row $1$ unchanged:

$$
R_2 \leftrightarrow R_3
$$

This produces the final matrix:

$$
A^{(3)} = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 3 & 2 \\\\ 0 & 0 & 3 \end{pmatrix}
$$

##### Step 4: Reverse Operations for Each of the Three Operations
To undo each elementary row operation individually, apply its inverse operation:

**Reverse of Operation 1** ($R_2 \leftarrow R_2 - 2R_1$):

$$
R_2 \leftarrow R_2 + 2R_1
$$

**Reverse of Operation 2** ($R_3 \leftarrow R_3 + R_1$):

$$
R_3 \leftarrow R_3 - R_1
$$

**Reverse of Operation 3** (interchange $R_2$ and $R_3$):

$$
R_2 \leftrightarrow R_3
$$
