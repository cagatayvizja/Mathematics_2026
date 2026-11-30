### Exercise 5. Row Operations

**Problem Statement:**
For

$$
A = \begin{pmatrix} 1 & 2 & 3 \\\\ 2 & 1 & 0 \\\\ -1 & 4 & 2 \end{pmatrix}
$$

find $\det A$ by simplifying the matrix with row operations. At each step, indicate whether and how the determinant changes.

---

#### Step-by-Step Solution

##### Step 1: Eliminate the $(2,1)$ Entry Using $R_2 \leftarrow R_2 - 2R_1$
Subtract $2$ times row $1$ from row $2$:

$$
\text{New } R_2 = \begin{pmatrix} 2 - 2(1) & 1 - 2(2) & 0 - 2(3) \end{pmatrix} = \begin{pmatrix} 0 & -3 & -6 \end{pmatrix}
$$

This produces the matrix:

$$
A_1 = \begin{pmatrix} 1 & 2 & 3 \\\\ 0 & -3 & -6 \\\\ -1 & 4 & 2 \end{pmatrix}
$$

**Effect on the determinant:** Adding a scalar multiple of one row to another row **does not change the determinant**. Therefore:

$$
\det A_1 = \det A
$$

##### Step 2: Eliminate the $(3,1)$ Entry Using $R_3 \leftarrow R_3 + R_1$
Add row $1$ to row $3$:

$$
\text{New } R_3 = \begin{pmatrix} -1 + 1 & 4 + 2 & 2 + 3 \end{pmatrix} = \begin{pmatrix} 0 & 6 & 5 \end{pmatrix}
$$

This produces the matrix:

$$
A_2 = \begin{pmatrix} 1 & 2 & 3 \\\\ 0 & -3 & -6 \\\\ 0 & 6 & 5 \end{pmatrix}
$$

**Effect on the determinant:** Again, adding a multiple of one row to another row **does not change the determinant**. Therefore:

$$
\det A_2 = \det A_1 = \det A
$$

##### Step 3: Eliminate the $(3,2)$ Entry Using $R_3 \leftarrow R_3 + 2R_2$
Add $2$ times row $2$ to row $3$:

$$
\text{New } R_3 = \begin{pmatrix} 0 + 2(0) & 6 + 2(-3) & 5 + 2(-6) \end{pmatrix} = \begin{pmatrix} 0 & 0 & -7 \end{pmatrix}
$$

This transforms the matrix into upper triangular form:

$$
U = \begin{pmatrix} 1 & 2 & 3 \\\\ 0 & -3 & -6 \\\\ 0 & 0 & -7 \end{pmatrix}
$$

**Effect on the determinant:** Adding a multiple of one row to another row **does not change the determinant**. Therefore:

$$
\det U = \det A_2 = \det A
$$

##### Step 4: Compute $\det U$ and Conclude $\det A$
Because $U$ is an upper triangular matrix, its determinant is the product of its main diagonal entries:

$$
\det U = 1 \cdot (-3) \cdot (-7) = 21
$$

Since none of the three row-replacement operations altered the value of the determinant:

$$
\det A = \det U = 21
$$
