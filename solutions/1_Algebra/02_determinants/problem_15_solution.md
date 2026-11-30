### Exercise 15. Combining Determinant Properties

**Problem Statement:**
Let $A$ and $B$ be invertible $2\times 2$ matrices with

$$\det A = -2, \qquad \det B = 3.$$

Without finding the entries of the matrices, compute

$$\det\left(B^{-1}A^TB\right).$$

State the determinant properties you use in order and explain why the factors involving $B$ eventually cancel.

---

#### Step-by-Step Solution

##### Step 1: Apply Multiplicativity of Determinants
Using the property that the determinant of a product of square matrices equals the product of their individual determinants, $\det(XYZ) = (\det X)(\det Y)(\det Z)$:

$$\det\left(B^{-1}A^TB\right) = \det\left(B^{-1}\right)\det\left(A^T\right)\det(B)$$

##### Step 2: Apply the Inverse and Transpose Properties
Next, apply two standard determinant properties:

1. **Determinant of an inverse:** For an invertible matrix $M$, $\det\left(M^{-1}\right) = \frac{1}{\det M}$.
2. **Determinant of a transpose:** For a square matrix $M$, $\det\left(M^T\right) = \det M$.

Using these two rules gives:

$$\det\left(B^{-1}\right) = \frac{1}{\det B}, \qquad \det\left(A^T\right) = \det A$$

Substituting both into the expression from Step 1 gives:

$$\det\left(B^{-1}A^TB\right) = \left(\frac{1}{\det B}\right)(\det A)(\det B)$$

##### Step 3: Substitute the Given Values and Compute
Substitute $\det A = -2$ and $\det B = 3$:

$$\det\left(B^{-1}A^TB\right) = \left(\frac{1}{3}\right)(-2)(3) = -2$$

##### Step 4: Explain Why the Factors Involving $B$ Cancel
Even though matrix multiplication is not commutative in general (so $B^{-1}A^TB$ is not necessarily equal to $A^T$), determinants are **real numbers (scalars)**, and scalar multiplication **is commutative**:
