### Exercise 12. A Parameter Revealed by a Row Operation

**Problem Statement:**
For

$$A(t) = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & t \\ 0 & 1 & 1 \end{pmatrix}$$

find the values of $t$ for which the matrix is not invertible. Before computing the determinant, perform the operation $R_2 \leftarrow R_2 - 2R_1$ and use the resulting structure. At the end, explain what special thing happens to the rows for the value of the parameter you found.

---

#### Step-by-Step Solution

##### Step 1: Perform the Row Operation $R_2 \leftarrow R_2 - 2R_1$
Subtract $2$ times row $1$ from row $2$:

$$\text{New } R_2 = \begin{pmatrix} 2 - 2(1) & 4 - 2(2) & t - 2(3) \end{pmatrix} = \begin{pmatrix} 0 & 0 & t - 6 \end{pmatrix}$$

This produces the matrix:

$$B(t) = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 0 & t - 6 \\ 0 & 1 & 1 \end{pmatrix}$$

Because adding a scalar multiple of one row to another row does not change the determinant, $\det A(t) = \det B(t)$.

##### Step 2: Compute $\det A(t)$ from the Resulting Structure
Swap rows $2$ and $3$ of $B(t)$ (which multiplies the determinant by $-1$) to get an upper triangular matrix:

$$U(t) = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & t - 6 \end{pmatrix}, \qquad \det B(t) = -\det U(t)$$

The determinant of an upper triangular matrix equals the product of its main diagonal entries:

$$\det A(t) = \det B(t) = -(1)(1)(t - 6) = 6 - t$$

##### Step 3: Find Values of $t$ for Which $A(t)$ Is Not Invertible
A square matrix is not invertible if and only if its determinant equals zero:

$$6 - t = 0 \implies t = 6$$

Thus, $A(t)$ is not invertible when $t = 6$ (and is invertible for all $t \neq 6$).
