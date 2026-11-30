### Exercise 10. Detecting Dependence

**Problem Statement:**
Without carrying out a full determinant calculation, explain why

$$
\det
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & 6 \\
0 & 1 & 5 \\
\end{pmatrix}=0.
$$

Identify a specific dependence between the rows and connect it with noninvertibility of the matrix.

---

#### Step-by-Step Solution

##### Step 1: Identify the Specific Linear Dependence Between the Rows
Let

$$
A =
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & 6 \\
0 & 1 & 5 \\
\end{pmatrix}
$$

and label its rows $R_1$, $R_2$, and $R_3$:

$$
R_1 = \begin{pmatrix} 1 & 2 & 3 \end{pmatrix}, \qquad R_2 = \begin{pmatrix} 2 & 4 & 6 \end{pmatrix}, \qquad R_3 = \begin{pmatrix} 0 & 1 & 5 \end{pmatrix}.
$$

Comparing $R_1$ and $R_2$ entry by entry shows that every entry of row $2$ is twice the corresponding entry of row $1$:

$$
R_2 = \begin{pmatrix} 2 & 4 & 6 \end{pmatrix} = 2 \begin{pmatrix} 1 & 2 & 3 \end{pmatrix} = 2R_1.
$$

Equivalently, a nontrivial linear combination of the rows equals the zero row:

$$
-2R_1 + R_2 + 0R_3 = \begin{pmatrix} 0 & 0 & 0 \end{pmatrix}.
$$

Thus, the rows of $A$ are **linearly dependent**.

##### Step 2: Explain Why $\det A = 0$ Without Full Expansion
Apply the row-replacement operation $R_2 \leftarrow R_2 - 2R_1$. Adding a scalar multiple of one row to another row **does not change the determinant**:

$$
\det A = \det
\begin{pmatrix}
1 & 2 & 3 \\
0 & 0 & 0 \\
0 & 1 & 5 \\
\end{pmatrix}.
$$

Because the second row now consists entirely of zeros, every product in the determinant expansion includes at least one zero factor from row $2$. Therefore:

$$
\det A = 0.
$$

##### Step 3: Verification and Connection to Noninvertibility
We can verify $\det A = 0$ by factoring $2$ out of the second row (which scales the determinant by $2$):

$$
\det A = 2 \det
\begin{pmatrix}
1 & 2 & 3 \\
1 & 2 & 3 \\
0 & 1 & 5 \\
\end{pmatrix}.
$$

Swapping the two identical rows ($R_1 \leftrightarrow R_2$) leaves the matrix unchanged while multiplying its determinant by $-1$, so $\det A = -\det A$, which forces $\det A = 0$.

**Connection to noninvertibility:** A square matrix is invertible if and only if its determinant is nonzero (equivalently, its rows and columns are linearly independent and form a basis of $\mathbb{R}^3$). Because $R_2 = 2R_1$, the rows are linearly dependent and elimination produces a zero row, meaning the matrix has rank less than $3$ and $\det A = 0$. Hence, $A$ is **not invertible**.
