### Exercise 11. Shortening the Calculation with Row Operations

**Problem Statement:**
Compute

$$
\det
\begin{pmatrix}
1 & 2 & 3 \\
1 & 3 & 4 \\
1 & 4 & 6 \\
\end{pmatrix}
$$

by first performing row operations that create as many zeros as possible. State which operations do not change the determinant.

---

#### Step-by-Step Solution

##### Step 1: Identify Which Row Operation Leaves the Determinant Unchanged
Among the three elementary row operations, **row replacement**—adding a scalar multiple of one row to another row ($R_i \leftarrow R_i + k R_j$ with $i \neq j$)—**does not change the value of the determinant**. (Swapping two rows multiplies the determinant by $-1$, and scaling a row by $k$ multiplies the determinant by $k$.) Using only row replacements keeps the determinant equal at every step.

##### Step 2: Create Zeros Below the $(1,1)$ Entry Using $R_2 \leftarrow R_2 - R_1$ and $R_3 \leftarrow R_3 - R_1$
All three entries in the first column are $1$. Subtracting row $1$ from row $2$ and from row $3$ creates zeros in both positions below the top-left entry:

$$
\text{New } R_2 = \begin{pmatrix} 1 - 1 & 3 - 2 & 4 - 3 \end{pmatrix} = \begin{pmatrix} 0 & 1 & 1 \end{pmatrix}
$$

$$
\text{New } R_3 = \begin{pmatrix} 1 - 1 & 4 - 2 & 6 - 3 \end{pmatrix} = \begin{pmatrix} 0 & 2 & 3 \end{pmatrix}
$$

This gives the matrix:

$$
A_1 =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 2 & 3 \\
\end{pmatrix}
$$

Because both operations are row replacements, $\det A_1 = \det A$.

##### Step 3: Create a Zero Below the $(2,2)$ Entry Using $R_3 \leftarrow R_3 - 2R_2$
Subtract $2$ times the updated row $2$ from row $3$:

$$
\text{New } R_3 = \begin{pmatrix} 0 - 2(0) & 2 - 2(1) & 3 - 2(1) \end{pmatrix} = \begin{pmatrix} 0 & 0 & 1 \end{pmatrix}
$$

This produces the upper triangular matrix:

$$
U =
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & 1 \\
\end{pmatrix}
$$

Again, this is a row replacement, so $\det U = \det A_1 = \det A$.

##### Step 4: Compute the Determinant from the Triangular Form
The determinant of an upper triangular matrix equals the product of its main diagonal entries:

$$
\det A = \det U = 1 \cdot 1 \cdot 1 = 1
$$

---

#### Verification and Property Explanation

* **Check via Cofactor Expansion Along Column 1:** Expanding $\det A$ down the first column gives:

$$
\det A = 1 \cdot \det \begin{pmatrix} 3 & 4 \\ 4 & 6 \end{pmatrix} - 1 \cdot \det \begin{pmatrix} 2 & 3 \\ 4 & 6 \end{pmatrix} + 1 \cdot \det \begin{pmatrix} 2 & 3 \\ 3 & 4 \end{pmatrix}
$$

$$
\det A = 1(18 - 16) - 1(12 - 12) + 1(8 - 9) = 2 - 0 - 1 = 1
$$

* **Underlying Linear Algebra Property:** Row replacement ($R_i \leftarrow R_i + k R_j$, $i \neq j$) preserves the determinant because a determinant is multilinear and alternating in its rows; adding $k$ times row $j$ to row $i$ adds $k$ times the determinant of a matrix with two equal rows (which is $0$). Reducing a matrix to triangular form with row replacements preserves volume scaling and orientation while making the determinant immediate from the diagonal product.
