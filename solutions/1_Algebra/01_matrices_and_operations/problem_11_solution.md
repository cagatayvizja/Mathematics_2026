### Exercise 11. When Do Matrices Commute?

**Problem Statement:**
Given

$$A = \begin{pmatrix} 1 & 1 \\\\ 0 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} a & b \\\\ c & d \end{pmatrix}.$$

Find the conditions on $a,b,c,d$ under which $AB=BA$. Describe the general form of all such matrices $B$.

---

#### Step-by-Step Solution

##### Step 1: Compute $AB$
Both $A$ and $B$ have size $2\times2$, so $AB$ is defined and has size $2\times2$. Compute each entry using the dot product of row $i$ of $A$ and column $j$ of $B$:

* **Step 1a** — Entry $(1,1)$:

$$(AB)_{11} = 1\cdot a + 1\cdot c = a + c$$

* **Step 1b** — Entry $(1,2)$:

$$(AB)_{12} = 1\cdot b + 1\cdot d = b + d$$

* **Step 1c** — Entry $(2,1)$:

$$(AB)_{21} = 0\cdot a + 1\cdot c = c$$

* **Step 1d** — Entry $(2,2)$:

$$(AB)_{22} = 0\cdot b + 1\cdot d = d$$

* **Step 1e** — Assemble $AB$:

$$AB = \begin{pmatrix} a + c & b + d \\\\ c & d \end{pmatrix}$$

##### Step 2: Compute $BA$
Similarly, compute each entry of
