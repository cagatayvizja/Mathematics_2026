### Exercise 13. Determinant by Elimination

**Problem Statement:**
Compute the determinant

$$
A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 0 & 2 \end{pmatrix}
$$

using elimination. Record the effect of every row operation used on the value of the determinant.

---

#### Step-by-Step Solution

##### Step 1: Eliminate the $(2,1)$ Entry Using $R_2 \leftarrow R_2 - 2R_1$
Subtract $2$ times row $1$ from row $2$:

$$
\text{New } R_2 = \begin{pmatrix} 2 - 2(1) & 5 - 2(2) & 7 - 2(3) \end{pmatrix} = \begin{pmatrix} 0 & 1 & 1 \end{pmatrix}
$$

This yields:

$$
A_1 = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 0 & 2 \end{pmatrix}
$$

* **Effect on determinant:** Adding a scalar multiple of one row to another row (row replacement) does not change the determinant, so $\det A_1 = \det A$.

##### Step 2: Eliminate the $(3,1)$ Entry Using $R_3 \leftarrow R_3 - R_1$
Subtract row $1$ from row $3$:

$$
\text{New } R_3 = \begin{pmatrix} 1 - 1 & 0 - 2 & 2 - 3 \end{pmatrix} = \begin{pmatrix} 0 & -2 & -1 \end{pmatrix}
$$

This yields:

$$
A_2 = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & -2 & -1 \end{pmatrix}
$$

* **Effect on determinant:** This is again a row replacement, so $\det A_2 = \det A_1 = \det A$.

##### Step 3: Eliminate the $(3,2)$ Entry Using $R_3 \leftarrow R_3 + 2R_2$
Add $2$ times row $2$ to row $3$:

$$
\text{New } R_3 = \begin{pmatrix} 0 + 2(0) & -2 + 2(1) & -1 + 2(1) \end{pmatrix} = \begin{pmatrix} 0 & 0 & 1 \end{pmatrix}
$$

This produces the upper triangular matrix:

$$
U = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{pmatrix}
$$

* **Effect on determinant:** Row replacement leaves the determinant unchanged, so $\det U = \det A_2 = \det A$.

##### Step 4: Compute $\det A$ from $U$
The determinant of an upper triangular matrix equals the product of its main diagonal entries:

$$
\det A = \det U = 1 \cdot 1 \cdot 1 = 1
$$
