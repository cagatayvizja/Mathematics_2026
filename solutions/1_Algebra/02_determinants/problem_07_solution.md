### Exercise 7. Using Properties Instead of Recomputing

**Problem Statement:**
Suppose that for a $3 \times 3$ matrix, $\det A = -4$. Compute

$$
\det(2A), \qquad \det(A^T), \qquad \det(A^2), \qquad \det(-A).
$$

Justify each answer using the appropriate property.

---

#### Step-by-Step Solution

##### Step 1: Compute $\det(2A)$
**Determinant Property (Scalar Multiplication):** For any $n \times n$ matrix $A$ and any scalar $c$, multiplying the matrix by $c$ scales each of the $n$ rows by $c$, which multiplies the determinant by $c^n$:

$$
\det(cA) = c^n \det A
$$

Here, $A$ is a $3 \times 3$ matrix ($n = 3$), the scalar is $c = 2$, and $\det A = -4$. Applying this property gives:

$$
\det(2A) = 2^3 \det A = 8 \cdot (-4) = -32
$$

##### Step 2: Compute $\det(A^T)$
**Determinant Property (Transpose):** Taking the transpose of a square matrix exchanges its rows and columns without changing its determinant:

$$
\det(A^T) = \det A
$$

Substituting $\det A = -4$ directly yields:

$$
\det(A^T) = -4
$$

##### Step 3: Compute $\det(A^2)$
**Determinant Property (Multiplicativity):** For any two square matrices $A$ and $B$ of the same size, $\det(AB) = (\det A)(\det B)$. Setting $B = A$ gives $\det(A^2) = (\det A)^2$.

Substituting $\det A = -4$ yields:

$$
\det(A^2) = (\det A)^2 = (-4)^2 = 16
$$

##### Step 4: Compute $\det(-A)$
**Determinant Property (Scalar Multiplication by $-1$):** Since $-A = (-1)A$ and $A$ has size $3 \times 3$ ($n = 3$), applying $\det(cA) = c^n \det A$ with $c = -1$ gives:

$$
\det(-A) = \det((-1)A) = (-1)^3 \det A = (-1) \cdot (-4) = 4
$$
