### Exercise 6. Parameter and Invertibility

**Problem Statement:**
For

$$
A(t) = \begin{pmatrix} t & 1 \\ 2 & t \end{pmatrix}
$$

find all values of $t$ for which the matrix is not invertible. Explain how your answer is related to the determinant being zero.

---

#### Step-by-Step Solution

##### Step 1: Compute the Determinant
For a $2 \times 2$ matrix, the determinant is $ad - bc$. Applying this to $A(t)$ gives:

$$
\det A(t) = t \cdot t - 1 \cdot 2 = t^2 - 2
$$

##### Step 2: Set the Determinant Equal to Zero
A square matrix is not invertible if and only if its determinant equals zero:

$$
t^2 - 2 = 0
$$

##### Step 3: Solve for t
Add $2$ to both sides and take the square root:

$$
t^2 = 2
$$

$$
t = \sqrt{2} \quad \text{or} \quad t = -\sqrt{2}
$$

##### Step 4: Explain the Connection to Zero Determinant
The inverse of a $2 \times 2$ matrix requires dividing by $\det A(t)$:

$$
A(t)^{-1} = \frac{1}{t^2 - 2} \begin{pmatrix} t & -1 \\ -2 & t \end{pmatrix}
$$

When $t = \sqrt{2}$ or $t = -\sqrt{2}$, we get $t^2 - 2 = 0$, which causes division by zero and means the inverse matrix does not exist. 

At $t = \sqrt{2}$, row 2 is $\sqrt{2}$ times row 1. At $t = -\sqrt{2}$, row 2 is $-\sqrt{2}$ times row 1. Because the rows become linearly dependent at these two values, the determinant is $0$ and the matrix is not invertible.
