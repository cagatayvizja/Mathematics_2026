### Exercise 1. Determinant of a 2×2 Matrix

**Problem Statement:**
Compute

$$\det \begin{pmatrix} 3 & -2 \\\\ 5 & 4 \end{pmatrix}, \qquad \det \begin{pmatrix} 1 & 7 \\\\ 2 & 14 \end{pmatrix}.$$

Which matrix is invertible? Justify your answer.

---

#### Step-by-Step Solution

##### Step 1: Recall the Determinant Formula for a $2\times2$ Matrix
For a general $2\times2$ matrix

$$M = \begin{pmatrix} a & b \\\\ c & d \end{pmatrix}$$

the determinant is given by subtracting the product of the anti-diagonal entries from the product of the main diagonal entries:

$$\det(M) = ad - bc$$

##### Step 2: Compute the Determinant of the First Matrix
Let $A = \begin{pmatrix} 3 & -2 \\\\ 5 & 4 \end{pmatrix}$, where $a = 3$, $b = -2$, $c = 5$, and $d = 4$. Apply the determinant formula:

$$\det(A) = 3\cdot 4 - (-2)\cdot 5 = 12 - (-10) = 12 + 10 = 22$$

##### Step 3: Compute the Determinant of the Second Matrix
Let $B = \begin{pmatrix} 1 & 7 \\\\ 2 & 14 \end{pmatrix}$, where $a = 1$, $b = 7$, $c = 2$, and $d = 14$. Apply the determinant formula:

$$\det(B) = 1\cdot 14 - 7\cdot 2 = 14 - 14 = 0$$

##### Step 4: Determine Which Matrix Is Invertible and Justify
A square matrix is invertible if and only if its determinant is nonzero ($\det(M) \neq 0$).

Comparing the two results:

$$\det(A) = 22 \neq 0, \qquad \det(B) = 0$$

Therefore
