### Exercise 9. Composing Transformations

**Problem Statement:**
Let

$$S = \begin{pmatrix} 2 & 0 \\\\ 0 & 1 \end{pmatrix}, \qquad R = \begin{pmatrix} 0 & -1 \\\\ 1 & 0 \end{pmatrix}.$$

The matrix $S$ describes nonuniform scaling, while $R$ describes a $90^\circ$ counterclockwise rotation.
For

$$x = \begin{pmatrix} 1 \\\\ 2 \end{pmatrix}$$

compute $RSx$ and $SRx$. Compare the results and explain geometrically why the order of these transformations matters.

---

#### Step-by-Step Solution

##### Step 1: Compute $RSx$ (First Scale by $S$, Then Rotate by $R$)
Because matrix-vector composition applies transformations from right to left, $RSx = R(Sx)$. First compute $Sx$:

$$Sx = \begin{pmatrix} 2 & 0 \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 \\\\ 2 \end{pmatrix} = \begin{pmatrix} 2\cdot 1 + 0\cdot 2 \\\\ 0\cdot 1 + 1\cdot 2 \end{pmatrix} = \begin{pmatrix} 2 \\\\ 2 \end{pmatrix}$$

Now apply $R$ to $Sx$:

$$RSx = R(Sx) = \begin{pmatrix} 0 & -1 \\\\ 1 & 0 \end{pmatrix} \begin{pmatrix} 2 \\\\ 2 \end{pmatrix} = \begin{pmatrix} 0\cdot 2 + (-1)\cdot 2 \\\\ 1\cdot 2 + 0\cdot 2 \end{pmatrix} = \begin{pmatrix} -2 \\\\ 2 \end{pmatrix}$$

##### Step 2: Compute $SRx$ (First Rotate by $R$, Then Scale by $S$)
Now compute $SRx = S(Rx)$ from right to left. First apply $R$ to $x$:

$$Rx = \begin{pmatrix} 0 & -1 \\\\ 1 & 0 \end{pmatrix} \begin{pmatrix} 1 \\\\ 2 \end{pmatrix} = \begin{pmatrix} 0\cdot 1 + (-1)\cdot 2 \\\\ 1\cdot 1 + 0\cdot 2 \end{pmatrix} = \begin{pmatrix} -2 \\\\ 1 \end{pmatrix}$$

Now apply $S$ to $Rx$:

$$SRx = S(Rx) = \begin{pmatrix} 2 & 0 \\\\ 0 & 1 \end{pmatrix} \begin{pmatrix} -2 \\\\ 1 \end{pmatrix} = \begin{pmatrix} 2\cdot (-2) + 0\cdot 1 \\\\ 0\cdot (-2) + 1\cdot 1 \end{pmatrix} = \begin{pmatrix} -4 \\\\ 1 \end{pmatrix}$$

##### Step 3: Compare $RSx$ and $SRx$
Comparing the two resulting vectors:

$$RSx = \begin{pmatrix} -2 \\\\ 2 \end{pmatrix}, \qquad SRx = \begin{pmatrix} -4 \\\\ 1 \end{pmatrix}$$
