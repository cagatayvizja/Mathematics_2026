### Exercise 8. Determinant of a Product

**Problem Statement:**
Let $A, B$ be square matrices such that $\det A = 3$ and $\det B = -5$. Compute $\det(AB)$, $\det(BA)$ and, if it exists, $\det(A^{-1}B)$. Explain why the first two results are equal even though usually $AB \neq BA$.

---

#### Step-by-Step Solution

##### Step 1: Compute $\det(AB)$
**Determinant Property (Multiplicativity):** For any two square matrices $A$ and $B$ of the same size, the determinant of their product equals the product of their determinants:

$$
\det(AB) = (\det A)(\det B)
$$

Substitute $\det A = 3$ and $\det B = -5$ into this identity:

$$
\det(AB) = 3 \cdot (-5) = -15
$$

##### Step 2: Compute $\det(BA)$
Apply the same multiplicativity property to the product $BA$:

$$
\det(BA) = (\det B)(\det A)
$$

Substitute $\det B = -5$ and $\det A = 3$:

$$
\det(BA) = (-5) \cdot 3 = -15
$$

##### Step 3: Check Existence of $A^{-1}$ and Compute $\det(A^{-1}B)$
First verify whether $A^{-1}$ exists. A square matrix $A$ is invertible if and only if $\det A \neq 0$. Here:

$$
\det A = 3 \neq 0
$$

Therefore, $A^{-1}$ exists, and its determinant is given by the inverse determinant property:

$$
\det(A^{-1}) = \frac{1}{\det A} = \frac{1}{3}
$$

Now apply the multiplicativity property to the product $A^{-1}B$:

$$
\det(A^{-1}B) = \det(A^{-1})\det(B) = \left(\frac{1}{3}\right)(-5) = -\frac{5}{3}
$$

##### Step 4: Explain Why $\det(AB) = \det(BA)$ Even Though Usually $AB \neq BA$
Matrix multiplication is generally noncommutative ($AB \neq BA$), so the matrices $AB$ and $BA$ usually have different entries. However, the determinant maps each square matrix to a **scalar** (a real or complex number), and multiplication of scalars **is commutative**:

$$
\det(AB) = (\det A)(\det B) = (\det B)(\det A) = \det(BA)
$$

Geometrically, $|\det A|$ and $|\det B|$ represent the volume-scaling factors of the linear transformations $A$ and $B$, while their signs record whether orientation is preserved or reversed. Regardless of the order in which the two transformations are applied, the combined volume-scaling factor is the product of the individual scaling factors and the net orientation change is the product of the individual signs, so $\det(AB)$ and $\det(BA)$ are always equal.
