### Exercise 12. Formula for a Matrix Power

**Problem Statement:**
Let

$$A = \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix}.$$

Compute $A^2$, $A^3$, and $A^4$, and use them to formulate a conjecture for $A^n$. Then do not stop after checking one more case: assume the formula is true for $n$, multiply by $A$, and explain why you obtain exactly the formula for $n+1$.

---

#### Step-by-Step Solution

##### Step 1: Compute $A^2$
By definition, $A^2 = A \cdot A$:

$$A^2 = \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1\cdot 1 + 1\cdot 0 & 1\cdot 1 + 1\cdot 1 \\\\ 0\cdot 1 + 1\cdot 0 & 0\cdot 1 + 1\cdot 1 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\\\ 0 & 1 \end{pmatrix}$$

##### Step 2: Compute $A^3$
Using $A^3 = A^2 \cdot A$ with the result from Step 1:

$$A^3 = \begin{pmatrix} 1 & 2 \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1\cdot 1 + 2\cdot 0 & 1\cdot 1 + 2\cdot 1 \\\\ 0\cdot 1 + 1\cdot 0 & 0\cdot 1 + 1\cdot 1 \end{pmatrix} = \begin{pmatrix} 1 & 3 \\\\ 0 & 1 \end{pmatrix}$$

##### Step 3: Compute $A^4$
Using $A^4 = A^3 \cdot A$ with the result from Step 2:

$$A^4 = \begin{pmatrix} 1 & 3 \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1\cdot 1 + 3\cdot 0 & 1\cdot 1 + 3\cdot 1 \\\\ 0\cdot 1 + 1\cdot 0 & 0\cdot 1 + 1\cdot 1 \end{pmatrix} = \begin{pmatrix} 1 & 4 \\\\ 0 & 1 \end{pmatrix}$$

##### Step 4: Formulate a Conjecture for $A^n$
Inspecting the sequence of powers computed so far:

$$A^1 = \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix}, \qquad A^2 = \begin{pmatrix} 1 & 2 \\\\ 0 & 1 \end{pmatrix}, \qquad A^3 = \begin{pmatrix} 1 & 3 \\\\ 0 & 1 \end{pmatrix}, \qquad A^4 = \begin{pmatrix} 1 & 4 \\\\ 0 & 1 \end{pmatrix}$$

In every case, the diagonal entries remain $1$, the bottom-left entry remains $0$, and the top-right entry equals the exponent. This leads to the conjecture that for every positive integer $n \ge 1$:

$$A^n = \begin{pmatrix} 1 & n \\\\ 0 & 1 \end{pmatrix}$$

##### Step 5: Inductive Step — Multiply the Assumed Formula for $A^n$ by $A$
Assume the formula holds for a positive integer $n$, so that:

$$A^n = \begin{pmatrix} 1 & n \\\\ 0 & 1 \end{pmatrix}$$

Now compute $A^{n+1}$ using the exponent property $A^{n+1} = A^n \cdot A$:

$$A^{n+1} = A^n A = \begin{pmatrix} 1 & n \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix}$$

Carry
