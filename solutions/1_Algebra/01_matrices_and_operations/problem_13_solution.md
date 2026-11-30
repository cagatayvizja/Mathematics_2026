### Exercise 13. A Recurrence Written in Matrix Form

**Problem Statement:**
Let

$$F = \begin{pmatrix} 1 & 1 \\\\ 1 & 0 \end{pmatrix}.$$

Compute $F^2$, $F^3$, $F^4$, and $F^5$. Compare the numbers obtained with the sequence

$$0,1,1,2,3,5,8,\ldots$$

and describe the relationship you observe. Then compute

$$F \begin{pmatrix} a \\\\ b \end{pmatrix}$$

and explain how this multiplication performs one recurrence step: it creates the sum of two consecutive terms and keeps one of them for the next step.

---

#### Step-by-Step Solution

##### Step 1: Compute $F^2$
By definition, $F^2 = F \cdot F$:

$$F^2 = \begin{pmatrix} 1 & 1 \\\\ 1 & 0 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 1\cdot 1 + 1\cdot 1 & 1\cdot 1 + 1\cdot 0 \\\\ 1\cdot 1 + 0\cdot 1 & 1\cdot 1 + 0\cdot 0 \end{pmatrix} = \begin{pmatrix} 2 & 1 \\\\ 1 & 1 \end{pmatrix}$$

##### Step 2: Compute $F^3$
Using $F^3 = F^2 \cdot F$ with the result from Step 1:

$$F^3 = \begin{pmatrix} 2 & 1 \\\\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\\\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 2\cdot 1 + 1\cdot 1 & 2\cdot 1 + 1\cdot 0 \\\\ 1\cdot 1 + 1\cdot 1 & 1\cdot 1 + 1\cdot 0 \end{pmatrix} = \begin{pmatrix} 3 & 2 \\\\ 2 & 1 \end{pmatrix}$$

##### Step 3: Compute $F^4$
Using $F^4 = F^3 \cdot F$ with the result from Step
