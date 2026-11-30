### Exercise 4. Triangular Matrix

**Problem Statement:**
Without expanding the determinant, compute

$$
\det \begin{pmatrix} 2 & 4 & 1 \\\\ 0 & -3 & 5 \\\\ 0 & 0 & 7 \end{pmatrix}.
$$

State the rule for an arbitrary triangular matrix and explain it using this example.

---

#### Step-by-Step Solution

##### Step 1: Identify the Structure of the Matrix
Let

$$
A = \begin{pmatrix} 2 & 4 & 1 \\\\ 0 & -3 & 5 \\\\ 0 & 0 & 7 \end{pmatrix}.
$$

All entries strictly below the main diagonal are zero ($a_{21} = 0$, $a_{31} = 0$, and $a_{32} = 0$), which means $A$ is an **upper triangular matrix**.

##### Step 2: State the Determinant Rule for an Arbitrary Triangular Matrix
For any $n\times n$ triangular matrix $T$ (whether upper triangular, lower triangular, or diagonal), its determinant is equal to the product of its main diagonal entries:

$$
\det(T) = t_{11} \cdot t_{22} \cdots t_{nn} = \prod_{i=1}^{n} t_{ii}
$$

##### Step 3: Compute $\det A$ Using the Triangular Matrix Rule
Identify the main diagonal entries of $A$:

$$
a_{11} = 2, \qquad a_{22} = -3, \qquad a_{33} = 7
$$

Multiply these three diagonal entries together:

$$
\det A = 2 \cdot (-3) \cdot 7 = -6 \cdot 7 = -42
$$

##### Step 4: Explain Why the Rule Works Using This Example
In the definition of the determinant of a $3\times3$ matrix, every term is a signed product of three entries chosen so that **exactly one entry comes from each row and each column**.

Look at the choices available in $A$:

* In **column $1$**, the only nonzero entry is in row $1$ ($a_{11} = 2$), since $a_{21} = 0$ and $a_{31} = 0$. Therefore, any nonzero product must pick $a_{11} = 2$ from row $1$ and column $1$.
* With row $1$ and column $1$ already used, look at **column $2$** among the remaining rows ($2$ and $3$). Since $a_{32} = 0$, the only available nonzero entry is $a_{22} = -3$. Thus, any nonzero product must also pick $a_{22} = -3$.
* With rows $1, 2$ and columns $1, 2$ used, the only remaining choice in **row $3$ and column $3$** is $a_{33} = 7$.

Every other permutation of rows and columns forces at least one zero entry below the diagonal to be included in the product, making all other terms equal to zero. Consequently, the determinant collapses to the single main diagonal product $2 \cdot (-3) \cdot 7 = -42$.
