

<think>

The user is asking for detailed notes on Matrices and Determinants for Class 12 ISC (Indian School Certificate) board exams. This is a comprehensive topic that requires covering definitions, formulas, and properties. I need to provide thorough, well-organized notes in prose format as instructed (avoiding bullet points and lists in explanatory content).

Let me structure this comprehensively:

1. Matrices
- Definition
- Types of matrices
- Operations on matrices
- Properties of matrix operations
- Transpose of a matrix
- Symmetric and skew-symmetric matrices
- Invertible matrices
- Elementary operations

2. Determinants
- Definition
- Properties of determinants
- Minors and cofactors
- Adjoint of a matrix
- Inverse of a matrix using adjoint
- Applications - solving system of linear equations (Cramer's rule, matrix method)
- Area of triangle using determinants

I'll write this in detailed prose with formulas properly formatted using LaTeX notation.

</think>

# Matrices and Determinants: Complete Notes for ISC Class 12

---

## PART A: MATRICES

### 1. Definition of a Matrix

A matrix is a rectangular arrangement of numbers, symbols, or expressions arranged in rows and columns and enclosed within brackets. The numbers or expressions are called elements or entries of the matrix.

A matrix having \(m\) rows and \(n\) columns is called a matrix of order \(m \times n\), read as "m by n". If \(A\) is a matrix of order \(m \times n\), we write \(A = [a_{ij}]_{m \times n}\), where \(a_{ij}\) represents the element in the \(i^{th}\) row and \(j^{th}\) column.

The general form of an \(m \times n\) matrix is:

$$
A = \begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}
$$

---

### 2. Types of Matrices

**Row Matrix:** A matrix having only one row is called a row matrix. For example, \(A = [1 \quad 2 \quad 3]\) is a row matrix of order \(1 \times 3\).

**Column Matrix:** A matrix having only one column is called a column matrix. For example, \(B = \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}\) is a column matrix of order \(3 \times 1\).

**Square Matrix:** A matrix in which the number of rows equals the number of columns is called a square matrix. A matrix of order \(n \times n\) is called a square matrix of order \(n\). The elements \(a_{11}, a_{22}, a_{33}, \ldots, a_{nn}\) form the principal diagonal or leading diagonal.

**Diagonal Matrix:** A square matrix in which all non-diagonal elements are zero is called a diagonal matrix. Mathematically, \(a_{ij} = 0\) when \(i \neq j\). It is denoted as \(A = \text{diag}[a_{11}, a_{22}, \ldots, a_{nn}]\).

**Scalar Matrix:** A diagonal matrix in which all diagonal elements are equal is called a scalar matrix. Here, \(a_{ij} = 0\) when \(i \neq j\), and \(a_{ij} = k\) (some constant) when \(i = j\).

**Unit Matrix or Identity Matrix:** A diagonal matrix in which all diagonal elements are equal to 1 is called a unit matrix or identity matrix. It is denoted by \(I_n\) for order \(n\). The identity matrix of order 3 is:

$$
I_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}
$$

**Null Matrix or Zero Matrix:** A matrix in which all elements are zero is called a null matrix or zero matrix, denoted by \(O\).

**Upper Triangular Matrix:** A square matrix in which all elements below the principal diagonal are zero, i.e., \(a_{ij} = 0\) for \(i > j\).

**Lower Triangular Matrix:** A square matrix in which all elements above the principal diagonal are zero, i.e., \(a_{ij} = 0\) for \(i < j\).

**Equal Matrices:** Two matrices \(A\) and \(B\) are said to be equal if they have the same order and their corresponding elements are equal, i.e., \(a_{ij} = b_{ij}\) for all \(i\) and \(j\).

---

### 3. Operations on Matrices

**Addition of Matrices:** Two matrices can be added only if they have the same order. If \(A = [a_{ij}]\) and \(B = [b_{ij}]\) are two matrices of the same order \(m \times n\), then their sum \(A + B\) is a matrix \(C = [c_{ij}]\) of order \(m \times n\), where \(c_{ij} = a_{ij} + b_{ij}\).

**Subtraction of Matrices:** If \(A\) and \(B\) are matrices of the same order, then \(A - B\) is defined as \(A + (-B)\), where \(-B\) is the negative of matrix \(B\) obtained by replacing each element by its negative.

**Scalar Multiplication:** If \(A = [a_{ij}]\) is a matrix and \(k\) is a scalar, then \(kA = [ka_{ij}]\). Each element of the matrix is multiplied by the scalar.

**Multiplication of Matrices:** Two matrices \(A\) and \(B\) can be multiplied only if the number of columns of \(A\) equals the number of rows of \(B\). If \(A\) is of order \(m \times n\) and \(B\) is of order \(n \times p\), then the product \(AB\) is a matrix of order \(m \times p\).

The element in the \(i^{th}\) row and \(j^{th}\) column of \(AB\) is given by:

$$
(AB)_{ij} = \sum_{k=1}^{n} a_{ik} \cdot b_{kj} = a_{i1}b_{1j} + a_{i2}b_{2j} + \cdots + a_{in}b_{nj}
$$

---

### 4. Properties of Matrix Operations

**Properties of Matrix Addition:** For matrices \(A\), \(B\), and \(C\) of the same order, the following properties hold. Matrix addition is commutative: \(A + B = B + A\). Matrix addition is associative: \((A + B) + C = A + (B + C)\). The zero matrix acts as the additive identity: \(A + O = O + A = A\). For every matrix \(A\), there exists a matrix \(-A\) such that \(A + (-A) = O\), making \(-A\) the additive inverse.

**Properties of Scalar Multiplication:** For matrices \(A\) and \(B\) of the same order and scalars \(k\) and \(l\), we have: \(k(A + B) = kA + kB\), and \((k + l)A = kA + lA\), and \((kl)A = k(lA)\), and \(1 \cdot A = A\).

**Properties of Matrix Multiplication:** Matrix multiplication is associative: \((AB)C = A(BC)\). Matrix multiplication is distributive over addition: \(A(B + C) = AB + AC\) and \((A + B)C = AC + BC\). The identity matrix is the multiplicative identity: \(AI = IA = A\). Scalar multiplication is compatible: \(k(AB) = (kA)B = A(kB)\).

**Important Note:** Matrix multiplication is generally not commutative, meaning \(AB \neq BA\) in most cases. Also, \(AB = O\) does not necessarily imply that \(A = O\) or \(B = O\). Similarly, \(AB = AC\) does not necessarily imply \(B = C\).

---

### 5. Transpose of a Matrix

The transpose of a matrix \(A\) is obtained by interchanging its rows and columns. If \(A = [a_{ij}]_{m \times n}\), then the transpose of \(A\), denoted by \(A'\) or \(A^T\), is a matrix \([a_{ji}]_{n \times m}\).

**Properties of Transpose:** For matrices \(A\) and \(B\) of appropriate orders and scalar \(k\), the following hold: \((A')' = A\), and \((A + B)' = A' + B'\), and \((kA)' = kA'\), and \((AB)' = B'A'\). The last property is called the reversal law for transpose.

---

### 6. Symmetric and Skew-Symmetric Matrices

**Symmetric Matrix:** A square matrix \(A\) is called symmetric if \(A' = A\), i.e., \(a_{ij} = a_{ji}\) for all \(i\) and \(j\). The elements are symmetric about the principal diagonal.

**Skew-Symmetric Matrix:** A square matrix \(A\) is called skew-symmetric if \(A' = -A\), i.e., \(a_{ij} = -a_{ji}\) for all \(i\) and \(j\). All diagonal elements of a skew-symmetric matrix are zero because \(a_{ii} = -a_{ii}\) implies \(a_{ii} = 0\).

**Important Theorem:** Every square matrix can be uniquely expressed as the sum of a symmetric matrix and a skew-symmetric matrix. If \(A\) is a square matrix, then:

$$
A = \frac{1}{2}(A + A') + \frac{1}{2}(A - A')
$$

Here, \(\frac{1}{2}(A + A')\) is symmetric and \(\frac{1}{2}(A - A')\) is skew-symmetric.

---

### 7. Invertible Matrices and Inverse

A square matrix \(A\) of order \(n\) is said to be invertible or non-singular if there exists a square matrix \(B\) of the same order such that \(AB = BA = I_n\). The matrix \(B\) is called the inverse of \(A\) and is denoted by \(A^{-1}\).

A matrix is invertible if and only if it is non-singular, i.e., its determinant is non-zero: \(|A| \neq 0\).

**Properties of Inverse:** For invertible matrices \(A\) and \(B\), the following hold: \((A^{-1})^{-1} = A\), and \((AB)^{-1} = B^{-1}A^{-1}\) (reversal law), and \((A')^{-1} = (A^{-1})'\), and \((kA)^{-1} = \frac{1}{k}A^{-1}\) where \(k \neq 0\).

---

### 8. Elementary Row and Column Operations

Elementary operations are of three types. The first type involves interchanging two rows (or columns), denoted as \(R_i \leftrightarrow R_j\) or \(C_i \leftrightarrow C_j\). The second type involves multiplying a row (or column) by a non-zero scalar \(k\), denoted as \(R_i \rightarrow kR_i\) or \(C_i \rightarrow kC_i\). The third type involves adding a scalar multiple of one row (or column) to another, denoted as \(R_i \rightarrow R_i + kR_j\) or \(C_i \rightarrow C_i + kC_j\).

**Finding Inverse Using Elementary Operations:** To find \(A^{-1}\), write \(A = IA\) and apply elementary row operations on both sides until the left side becomes \(I\). The matrix on the right side then becomes \(A^{-1}\).

---

## PART B: DETERMINANTS

### 1. Definition of Determinant

A determinant is a scalar value associated with a square matrix. For a square matrix \(A\), the determinant is denoted by \(|A|\) or \(\det(A)\).

**Determinant of a 1×1 Matrix:** If \(A = [a]\), then \(|A| = a\).

**Determinant of a 2×2 Matrix:** For \(A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\), the determinant is:

$$
|A| = ad - bc
$$

**Determinant of a 3×3 Matrix:** For \(A = \begin{bmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{bmatrix}\), the determinant is calculated by expanding along any row or column. Expanding along the first row:

$$
|A| = a_1(b_2c_3 - b_3c_2) - b_1(a_2c_3 - a_3c_2) + c_1(a_2b_3 - a_3b_2)
$$

---

### 2. Minors and Cofactors

**Minor:** The minor of an element \(a_{ij}\), denoted by \(M_{ij}\), is the determinant of the submatrix obtained by deleting the \(i^{th}\) row and \(j^{th}\) column of the matrix.

**Cofactor:** The cofactor of an element \(a_{ij}\), denoted by \(A_{ij}\) or \(C_{ij}\), is defined as:

$$
A_{ij} = (-1)^{i+j} \cdot M_{ij}
$$

The sign associated with each position follows a checkerboard pattern: \(\begin{bmatrix} + & - & + \\ - & + & - \\ + & - & + \end{bmatrix}\)

**Expansion of Determinant:** The determinant of a matrix can be expressed as the sum of the products of elements of any row (or column) with their corresponding cofactors:

$$
|A| = \sum_{j=1}^{n} a_{ij} \cdot A_{ij} \text{ (expansion along } i^{th} \text{ row)}
$$

**Important Result:** The sum of products of elements of any row (or column) with the cofactors of corresponding elements of any other row (or column) is zero:

$$
\sum_{j=1}^{n} a_{ij} \cdot A_{kj} = 0 \text{ when } i \neq k
$$

---

### 3. Properties of Determinants

**Property 1:** The value of a determinant remains unchanged if its rows and columns are interchanged, i.e., \(|A| = |A'|\).

**Property 2:** If any two rows (or columns) of a determinant are interchanged, the value of the determinant changes its sign.

**Property 3:** If any two rows (or columns) of a determinant are identical, the value of the determinant is zero.

**Property 4:** If each element of a row (or column) of a determinant is multiplied by a constant \(k\), then the value of the determinant is multiplied by \(k\). Consequently, \(|kA| = k^n|A|\) for a matrix of order \(n\).

**Property 5:** If each element of a row (or column) of a determinant is expressed as the sum of two terms, then the determinant can be expressed as the sum of two determinants.

**Property 6:** If a constant multiple of one row (or column) is added to another row (or column), the value of the determinant remains unchanged.

**Property 7:** If all elements of a row (or column) are zero, the determinant equals zero.

**Property 8:** For square matrices \(A\) and \(B\) of the same order, \(|AB| = |A| \cdot |B|\).

**Property 9:** \(|A^n| = |A|^n\) for any positive integer \(n\).

---

### 4. Adjoint of a Matrix

The adjoint of a square matrix \(A\), denoted by \(\text{adj}(A)\), is the transpose of the cofactor matrix of \(A\). If \(A = [a_{ij}]\) and the cofactor of \(a_{ij}\) is \(A_{ij}\), then:

$$
\text{adj}(A) = [A_{ij}]' = [A_{ji}]
$$

For a 2×2 matrix \(A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\), the adjoint is:

$$
\text{adj}(A) = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}
$$

**Properties of Adjoint:**

The fundamental property states that \(A \cdot \text{adj}(A) = \text{adj}(A) \cdot A = |A| \cdot I\).

Other important properties include: \(|\text{adj}(A)| = |A|^{n-1}\) for a matrix of order \(n\), and \(\text{adj}(AB) = \text{adj}(B) \cdot \text{adj}(A)\), and \(\text{adj}(A') = (\text{adj}(A))'\), and \(\text{adj}(kA) = k^{n-1} \cdot \text{adj}(A)\).

---

### 5. Inverse of a Matrix Using Adjoint

For a non-singular matrix \(A\) (i.e., \(|A| \neq 0\)), the inverse is given by:

$$
A^{-1} = \frac{1}{|A|} \cdot \text{adj}(A)
$$

**For a 2×2 Matrix:** If \(A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}\) and \(|A| = ad - bc \neq 0\), then:

$$
A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}
$$

**Verification:** To verify that \(B = A^{-1}\), check that \(AB = BA = I\).

---

### 6. Solving System of Linear Equations

Consider a system of linear equations:
$$
a_1x + b_1y + c_1z = d_1
$$
$$
a_2x + b_2y + c_2z = d_2
$$
$$
a_3x + b_3y + c_3z = d_3
$$

This can be written in matrix form as \(AX = B\), where:

$$
A = \begin{bmatrix} a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \\ a_3 & b_3 & c_3 \end{bmatrix}, \quad X = \begin{bmatrix} x \\ y \\ z \end{bmatrix}, \quad B = \begin{bmatrix} d_1 \\ d_2 \\ d_3 \end{bmatrix}
$$

**Matrix Method:** If \(|A| \neq 0\), then \(A^{-1}\) exists and the unique solution is:

$$
X = A^{-1}B
$$

**Consistency of System:**

If \(|A| \neq 0\), the system has a unique solution and is called a consistent system.

If \(|A| = 0\) and \((\text{adj}(A)) \cdot B = O\), the system has infinitely many solutions.

If \(|A| = 0\) and \((\text{adj}(A)) \cdot B \neq O\), the system has no solution and is called an inconsistent system.

---

### 7. Cramer's Rule

For a system of three equations in three unknowns, if \(D = |A| \neq 0\), then:

$$
x = \frac{D_1}{D}, \quad y = \frac{D_2}{D}, \quad z = \frac{D_3}{D}
$$

Where \(D_1\) is obtained by replacing the first column of \(D\) with the column of constants \((d_1, d_2, d_3)\), \(D_2\) is obtained by replacing the second column, and \(D_3\) is obtained by replacing the third column.

$$
D_1 = \begin{vmatrix} d_1 & b_1 & c_1 \\ d_2 & b_2 & c_2 \\ d_3 & b_3 & c_3 \end{vmatrix}, \quad D_2 = \begin{vmatrix} a_1 & d_1 & c_1 \\ a_2 & d_2 & c_2 \\ a_3 & d_3 & c_3 \end{vmatrix}, \quad D_3 = \begin{vmatrix} a_1 & b_1 & d_1 \\ a_2 & b_2 & d_2 \\ a_3 & b_3 & d_3 \end{vmatrix}
$$

---

### 8. Area of Triangle Using Determinants

The area of a triangle with vertices \((x_1, y_1)\), \((x_2, y_2)\), and \((x_3, y_3)\) is given by:

$$
\text{Area} = \frac{1}{2} \begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix}
$$

The absolute value is taken since area is always positive. If the area equals zero, the three points are collinear.

**Condition for Collinearity:** Three points \((x_1, y_1)\), \((x_2, y_2)\), and \((x_3, y_3)\) are collinear if and only if:

$$
\begin{vmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{vmatrix} = 0
$$

---

### 9. Important Formulas Summary

**Determinant Formulas:**
$$
|AB| = |A||B|
$$
$$
|A^{-1}| = \frac{1}{|A|}
$$
$$
|A^n| = |A|^n
$$
$$
|kA| = k^n|A| \text{ for } n \times n \text{ matrix}
$$
$$
|A'| = |A|
$$

**Adjoint Formulas:**
$$
A \cdot \text{adj}(A) = |A| \cdot I
$$
$$
|\text{adj}(A)| = |A|^{n-1}
$$
$$
\text{adj}(\text{adj}(A)) = |A|^{n-2} \cdot A
$$

**Inverse Formula:**
$$
A^{-1} = \frac{\text{adj}(A)}{|A|}
$$

---

These notes cover all the essential definitions, formulas, and properties required for the ISC Class 12 board examination on Matrices and Determinants. Practice numerical problems using these concepts to strengthen your understanding.