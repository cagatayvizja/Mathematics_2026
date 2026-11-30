### Exercise 2. Determinant of a 3×3 Matrix

**Problem Statement:**
For

$$
A = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 3 & 4 \\\\ 2 & 1 & 5 \end{pmatrix}
$$

compute $\det A$ using Sarrus' rule. Then perform one simple check using a chosen property of the determinant.

---

#### Step-by-Step Solution

##### Step 1: Set Up Sarrus' Rule
To apply Sarrus' rule to the $3\times3$ matrix $A$, copy the first two columns of $A$ to the right of the third column:

$$
\begin{array}{ccc|cc}
1 & 2 & -1 & 1 & 2 \\\\
0 & 3 & 4 & 0 & 3 \\\\
2 & 1 & 5 & 2 & 1
\end{array}
$$

##### Step 2: Compute the Sum of the Three Downward-Right Diagonals (Positive Terms)
Multiply the entries along each of the three main diagonals running from top-left to bottom-right and sum their products:

$$
D_1 = 1 \cdot 3 \cdot 5 = 15
$$

$$
D_2 = 2 \cdot 4 \cdot 2 = 16
$$

$$
D_3 = (-1) \cdot 0 \cdot 1 = 0
$$

Summing the three downward-right diagonal products gives:

$$
S_{\text{down}} = D_1 + D_2 + D_3 = 15 + 16 + 0 = 31
$$

##### Step 3: Compute the Sum of the Three Upward-Right Diagonals (Negative Terms)
Multiply the entries along each of the three anti-diagonals running from bottom-left to top-right and sum their products:

$$
U_1 = 2 \cdot 3 \cdot (-1) = -6
$$

$$
U_2 = 1 \cdot 4 \cdot 1 = 4
$$

$$
U_3 = 5 \cdot 0 \cdot 2 = 0
$$

Summing the three upward-right diagonal products gives:

$$
S_{\text{up}} = U_1 + U_2 + U_3 = -6 + 4 + 0 = -2
$$

##### Step 4: Subtract to Obtain $\det A$
By Sarrus' rule, $\det A$ is the sum of the downward-right products minus the sum of the upward-right products:

$$
\det A = S_{\text{down}} - S_{\text{up}} = 31 - (-2) = 31 + 2 = 33
$$

##### Step 5: Perform One Simple Check Using a Determinant Property
Choose the property that **adding a multiple of one row to another row leaves the determinant unchanged** ($R_3 \leftarrow R_3 - 2R_1$). Subtracting $2$ times row $1$ from row $3$ eliminates the bottom-left entry:

$$
\text{New } R_3 = \begin{pmatrix} 2 - 2(1) & 1 - 2(2) & 5 - 2(-1) \end{pmatrix} = \begin{pmatrix} 0 & -3 & 7 \end{pmatrix}
$$

This transforms $A$ into a matrix $B$ with the exact same determinant:

$$
B = \begin{pmatrix} 1 & 2 & -1 \\\\ 0 & 3 & 4 \\\\ 0 & -3 & 7 \end{pmatrix}
$$

Because the first column of $B$ now has zeros below the top-left entry $1$, $\det B$ reduces directly to the $2\times2$ determinant of the bottom-right submatrix:

$$
\det B = 1 \cdot \det \begin{pmatrix} 3 & 4 \\\\ -3 & 7 \end{pmatrix} = 1 \cdot \big(3\cdot 7 - 4\cdot (-3)\big) = 21 - (-12) = 33
$$

Since $\det B = 33 = \det A$, the result $\det A = 33$ is confirmed.
