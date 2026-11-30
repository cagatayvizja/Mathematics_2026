### Exercise 3. When Can Matrices Be Multiplied?

**Problem Statement:**
The matrix sizes are

$$
A_{2\times3},\qquad B_{3\times4},\qquad C_{4\times2},\qquad D_{2\times2}.
$$

For the products

$$
AB,\ BA,\ BC,\ CB,\ AC,\ CA,\ AD,\ DA
$$

determine whether they are defined. If so, state the size of the result. Justify each decision using the dimension compatibility condition.

---

#### Step-by-Step Solution

##### Dimension Compatibility Condition
A matrix product $M_{m\times n} N_{p\times q}$ is **defined** if and only if the number of columns of the first matrix equals the number of rows of the second matrix ($n = p$). When defined, the resulting product matrix has size $m \times q$ (outer dimensions). If $n \neq p$, the product is **undefined**.

##### 1. Product $AB$
* Sizes: $A_{2\times3}$ and $B_{3\times4}$.
* Inner dimensions: $3$ and $3$ (equal).
* **Result:** **Defined**, with size $2\times4$.

##### 2. Product $BA$
* Sizes: $B_{3\times4}$ and $A_{2\times3}$.
* Inner dimensions: $4$ and $2$ (not equal).
* **Result:** **Undefined** because the number of columns of $B$ ($4$) does not equal the number of rows of $A$ ($2$).

##### 3. Product $BC$
* Sizes: $B_{3\times4}$ and $C_{4\times2}$.
* Inner dimensions: $4$ and $4$ (equal).
* **Result:** **Defined**, with size $3\times2$.

##### 4. Product $CB$
* Sizes: $C_{4\times2}$ and $B_{3\times4}$.
* Inner dimensions: $2$ and $3$ (not equal).
* **Result:** **Undefined** because the number of columns of $C$ ($2$) does not equal the number of rows of $B$ ($3$).

##### 5. Product $AC$
* Sizes: $A_{2\times3}$ and $C_{4\times2}$.
* Inner dimensions: $3$ and $4$ (not equal).
* **Result:** **Undefined** because the number of columns of $A$ ($3$) does not equal the number of rows of $C$ ($4$).

##### 6. Product $CA$
* Sizes: $C_{4\times2}$ and $A_{2\times3}$.
* Inner dimensions: $2$ and $2$ (equal).
* **Result:** **Defined**, with size $4\times3$.

##### 7. Product $AD$
* Sizes: $A_{2\times3}$ and $D_{2\times2}$.
* Inner dimensions: $3$ and $2$ (not equal).
* **Result:** **Undefined** because the number of columns of $A$ ($3$) does not equal the number of rows of $D$ ($2$).

##### 8. Product $DA$
* Sizes: $D_{2\times2}$ and $A_{2\times3}$.
* Inner dimensions: $2$ and $2$ (equal).
* **Result:** **Defined**, with size $2\times3$.
