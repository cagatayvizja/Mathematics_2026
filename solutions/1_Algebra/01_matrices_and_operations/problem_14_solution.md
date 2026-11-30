### Exercise 14. Rotation Matrices

**Problem Statement:**
The matrix for a rotation through an angle $\theta$ is

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\\\ \sin\theta & \cos\theta \end{pmatrix}.
$$

Compute $R(\alpha)R(\beta)$ and, using the angle-sum formulas for sine and cosine, show that

$$
R(\alpha)R(\beta) = R(\alpha+\beta).
$$

Explain the result geometrically.

---

#### Step-by-Step Solution

##### Step 1: Write Out $R(\alpha)$ and $R(\beta)$
Substitute $\theta = \alpha$ and $\theta = \beta$ into the definition of $R(\theta)$:

$$
R(\alpha) = \begin{pmatrix} \cos\alpha & -\sin\alpha \\\\ \sin\alpha & \cos\alpha \end{pmatrix}, \qquad R(\beta) = \begin{pmatrix} \cos\beta & -\sin\beta \\\\ \sin\beta & \cos\beta \end{pmatrix}
$$

##### Step 2: Compute the Matrix Product $R(\alpha)R(\beta)$
Both $R(\alpha)$ and $R(\beta)$ are $2\times2$ matrices, so their product $R(\alpha)R(\beta)$ is a $2\times2$ matrix. Compute each entry using the dot product of row $i$ of $R(\alpha)$ with column $j$ of $R(\beta)$.

**Step 2a** — Entry $(1,1)$ (row $1$ of $R(\alpha)$ with column $1$ of $R(\beta)$):

$$
(R(\alpha)R(\beta))_{11} = \cos\alpha\cos\beta + (-\sin\alpha)\sin\beta = \cos\alpha\cos\beta - \sin\alpha\sin\beta
$$

**Step 2b** — Entry $(1,2)$ (row $1$ of $R(\alpha)$ with column $2$ of $R(\beta)$):

$$
(R(\alpha)R(\beta))_{12} = \cos\alpha(-\sin\beta) + (-\sin\alpha)\cos\beta = -(\sin\alpha\cos\beta + \cos\alpha\sin\beta)
$$

**Step 2c** — Entry $(2,1)$ (row $2$ of $R(\alpha)$ with column $1$ of $R(\beta)$):

$$
(R(\alpha)R(\beta))_{21} = \sin\alpha\cos\beta + \cos\alpha\sin\beta
$$

**Step 2d** — Entry $(2,2)$ (row $2$ of $R(\alpha)$ with column $2$ of $R(\beta)$):

$$
(R(\alpha)R(\beta))_{22} = \sin\alpha(-\sin\beta) + \cos\alpha\cos\beta = \cos\alpha\cos\beta - \sin\alpha\sin\beta
$$

**Step 2e** — Assemble $R(\alpha)R(\beta)$:

$$
R(\alpha)R(\beta) = \begin{pmatrix} \cos\alpha\cos\beta - \sin\alpha\sin\beta & -(\sin\alpha\cos\beta + \cos\alpha\sin\beta) \\\\ \sin\alpha\cos\beta + \cos\alpha\sin\beta & \cos\alpha\cos\beta - \sin\alpha\sin\beta \end{pmatrix}
$$

##### Step 3: Apply the Trigonometric Angle-Sum Formulas
Recall the standard angle-sum identities for cosine and sine:

$$
\cos(\alpha + \beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta
$$

$$
\sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta
$$

Substitute these two identities into the matrix obtained in Step 2e:

$$
R(\alpha)R(\beta) = \begin{pmatrix} \cos(\alpha+\beta) & -\sin(\alpha+\beta) \\\\ \sin(\alpha+\beta) & \cos(\alpha+\beta) \end{pmatrix}
$$

By the definition of $R(\theta)$ evaluated at $\theta = \alpha + \beta$, the right-hand side is precisely $R(\alpha+\beta)$. Therefore:

$$
R(\alpha)R(\beta) = R(\alpha+\beta)
$$

##### Step 4: Geometric Explanation
For any vector $v \in \mathbb{R}^2$, the matrix product $(R(\alpha)R(\beta))v = R(\alpha)(R(\beta)v)$ applies two transformations in succession. First, $R(\beta)v$ rotates the vector $v$ counterclockwise about the origin through an angle $\beta$. Second, $R(\alpha)$ rotates the resulting vector counterclockwise about the origin through an additional angle $\alpha$.

Performing a rotation by angle $\beta$ followed by a rotation by angle $\alpha$ in the same plane and about the same center produces a single net rotation through the combined angle $\alpha + \beta$, which is represented by $R(\alpha+\beta)$. Because addition of angles is commutative ($\alpha + \beta = \beta + \alpha$), rotations in two dimensions commute: $R(\alpha)R(\beta) = R(\alpha+\beta) = R(\beta+\alpha) = R(\beta)R(\alpha)$.
