### Exercise 2. Addition and Scalar Multiplication

**Problem Statement:**
For

$$
A = \begin{pmatrix} 1 & 2 \\ -1 & 3 \end{pmatrix}, \qquad B = \begin{pmatrix} 4 & -2 \\ 0 & 5 \end{pmatrix}
$$

compute

$$
A+B, \qquad A-B, \qquad 3A-2B.
$$

Explain why matrix addition is possible only for matrices of the same size.

---

#### Step-by-Step Solution

##### 1. Compute $A+B$
Add corresponding entries in the same row and column:

$$
A+B = \begin{pmatrix} 1+4 & 2+(-2) \\ -1+0 & 3+5 \end{pmatrix} = \begin{pmatrix} 5 & 0 \\ -1 & 8 \end{pmatrix}
$$

##### 2. Compute $A-B$
Subtract corresponding entries of $B$ from $A$:

$$
A-B = \begin{pmatrix} 1-4 & 2-(-2) \\ -1-0 & 3-5 \end{pmatrix} = \begin{pmatrix} -3 & 4 \\ -1 & -2 \end{pmatrix}
$$

##### 3. Compute $3A-2B$
First multiply each entry of $A$ by $3$ and each entry of $B$ by $2$, then subtract the resulting matrices:

$$
3A = \begin{pmatrix} 3\cdot 1 & 3\cdot 2 \\ 3\cdot (-1) & 3\cdot 3 \end{pmatrix} = \begin{pmatrix} 3 & 6 \\ -3 & 9 \end{pmatrix}
$$

$$
2B = \begin{pmatrix} 2\cdot 4 & 2\cdot (-2) \\ 2\cdot 0 & 2\cdot 5 \end{pmatrix} = \begin{pmatrix} 8 & -4 \\ 0 & 10 \end{pmatrix}
$$

$$
3A-2B = \begin{pmatrix} 3-8 & 6-(-4) \\ -3-0 & 9-10 \end{pmatrix} = \begin{pmatrix} -5 & 10 \\ -3 & -1 \end{pmatrix}
$$

##### 4. Why Matrix Addition Requires the Same Size
Matrix addition is defined entry by entry: the entry in row $i$ and column $j$ of $A+B$ is $a_{ij}+b_{ij}$. If two matrices do not have the exact same number of rows and columns, some entries in one matrix will not have a matching position $(i,j)$ in the other matrix, so the sum is not defined.
