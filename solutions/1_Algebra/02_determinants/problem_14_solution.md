### Exercise 14. A System of Equations and the Determinant

**Problem Statement:**
Consider the system $Ax = b$, where

$$A = \begin{pmatrix} 1 & 2 \\ k & 4 \end{pmatrix}.$$

For which values of $k$ does the system have exactly one solution for every $b$? For the remaining value, give an example of a right-hand side $b$ for which the system has infinitely many solutions, and an example for which it has no solution.

---

#### Step-by-Step Solution

##### Step 1: Compute $\det A$
For the $2 \times 2$ coefficient matrix $A$:

$$\det A = (1)(4) - (2)(k) = 4 - 2k$$

##### Step 2: Find Values of $k$ for Which the System Has a Unique Solution for Every $b$
A square linear system $Ax = b$ has a unique solution $x = A^{-1}b$ for every right-hand side $b \in \mathbb{R}^2$ if and only if $A$ is invertible, which occurs if and only if $\det A \neq 0$:

$$4 - 2k \neq 0 \implies 2k \neq 4 \implies k \neq 2$$

Thus, the system has **exactly one solution for every $b$** whenever $k \neq 2$.

##### Step 3: Analyze the Remaining Case $k = 2$
When $k = 2$, we have $\det A = 4 - 2(2) = 0$, so $A$ is
