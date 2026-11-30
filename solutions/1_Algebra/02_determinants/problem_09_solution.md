### Exercise 9. Area and the Determinant

**Problem Statement:**
The vectors

$$
u = \begin{pmatrix} 3 \\ 1 \end{pmatrix}, \qquad v = \begin{pmatrix} 1 \\ 4 \end{pmatrix}
$$

span a parallelogram. Compute its area using a determinant. Then reverse the order of the vectors and explain what changes in the determinant and what does not change in the area.

---

#### Step-by-Step Solution

##### Step 1: Form the Matrix with $u$ and $v$ as Columns and Compute Its Determinant
Arrange $u$ as the first column and $v$ as the second column of a $2 \times 2$ matrix $A$:

$$
A = \begin{pmatrix} u & v \end{pmatrix} = \begin{pmatrix} 3 & 1 \\ 1 & 4 \end{pmatrix}
$$

Compute $\det A$ using the $2 \times 2$ determinant formula $\det \begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad - bc$:

$$
\det A = 3 \cdot 4 - 1 \cdot 1 = 12 - 1 = 11
$$

##### Step 2: Compute the Area of the Parallelogram
The area of the parallelogram spanned by two vectors $u, v$ in the plane equals the absolute value of the determinant of the matrix formed by those vectors:

$$
\text{Area} = |\det A| = |11| = 11
$$

##### Step 3: Reverse the Order of the Vectors and Recompute the Determinant
Form a new matrix $B$ by placing $v$ first and $u$ second:

$$
B = \begin{pmatrix} v & u \end{pmatrix} = \begin{pmatrix} 1 & 3 \\ 4 & 1 \end{pmatrix}
$$

Compute $\det B$:

$$
\det B = 1 \cdot 1 - 3 \cdot 4 = 1 - 12 = -11
$$

Taking the absolute value gives the area of the parallelogram spanned by $v$ and $u$:

$$
\text{Area} = |\det B| = |-11| = 11
$$

##### Step 4: Explain What Changes in the Determinant and What Does Not Change in the Area
Reversing the order of the vectors from $(u, v)$ to $(v, u)$ swaps the two columns of the matrix ($C_1 \leftrightarrow C_2$).

* **What changes in the determinant (Sign and Orientation):** Swapping two columns multiplies the determinant by $-1$, so the determinant changes sign from $+11$ to $-11$ ($\det B = -\det A$). Geometrically, the sign encodes **orientation**: the pair $(u, v)$ is positively oriented (rotating counterclockwise from $u$ to $v$ sweeps through the interior of the parallelogram, giving $\det A > 0$), whereas $(v, u)$ is negatively oriented (rotating from $v$ to $u$ goes clockwise, giving $\det B < 0$).
* **What does not change in the area (Magnitude):** Geometric area is a nonnegative quantity given by $|\det A|$, not $\det A$ itself. Because $|-11| = |11| = 11$, reversing the order of the two spanning vectors defines the exact same parallelogram in the plane and leaves its area unchanged.
