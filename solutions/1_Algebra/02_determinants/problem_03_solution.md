### Exercise 3. Swapping Two Rows

**Problem Statement:**
For

$$A = \begin{pmatrix} 1 & 2 & 0 \\\\ 0 & 3 & 1 \\\\ 2 & 1 & 1 \end{pmatrix}$$

compute $\det A$. Then form a matrix $B$ by swapping the first and second rows of $A$.

First predict $\det B$ using a determinant property, and then verify your prediction by calculation.

---

#### Step-by-Step Solution

##### Step 1: Compute $\det A$ by Cofactor Expansion Along the First Row
Expand $\det A$ along row $1$, which is $\begin{pmatrix} 1 & 2 & 0 \end{pmatrix}$:

$$\det A = 1 \cdot \det \begin{pmatrix} 3 & 1 \\\\ 1 & 1 \end{pmatrix} - 2 \cdot \det \begin{pmatrix} 0 & 1 \\\\ 2 & 1 \end{pmatrix} + 0 \cdot \det \begin{pmatrix} 0 & 3 \\\\ 2 & 1 \end{pmatrix}$$

Evaluate each $2\times2$ determinant:

$$\det \begin{pmatrix} 3 & 1 \\\\ 1 & 1 \end{pmatrix} = 3 \cdot 1 - 1 \cdot 1 = 3 - 1 = 2$$

$$\det \begin{pmatrix} 0 & 1 \\\\ 2 & 1 \end{pmatrix} = 0 \cdot 1 - 1 \cdot 2 = 0 - 2 = -2$$

Substitute these values back into the expansion:

$$\det A = 1 \cdot (2) - 2 \cdot (-2) + 0 = 2 + 4 + 0 = 6$$

##### Step 2: Form Matrix $B$ by Swapping Rows $1$ and $2$ of $A$
Interchange the first row $\begin{pmatrix} 1 & 2 & 0 \end{pmatrix}$ and the second row $\begin{pmatrix} 0 & 3 & 1 \end{pmatrix}$ of $A$ while keeping row $3$ unchanged:

$$B = \begin{pmatrix} 0 & 3 & 1 \\\\ 1 & 2 & 0 \\\\ 2 & 1 & 1 \end{pmatrix}$$

##### Step 3: Predict $\det B$ Using a Determinant Property
A fundamental property of determinants states that **swapping two distinct rows of a square matrix multiplies its determinant by $-1$** (reverses its sign). Since $B$ is obtained from $A$ by a single row swap ($R_1 \leftrightarrow R_2$), we predict:

$$\det B = -\det A = -6$$

##### Step 4: Verify the Prediction by Direct Calculation
Compute $\det B$ directly by expanding along the first row of $B$, which is $\begin{pmatrix} 0 & 3 & 1 \end{pmatrix}$:  $$
\det B = 0 \cdot \det \begin{pmatrix} 2 & 0 \\\\ 1 & 1 \end{
