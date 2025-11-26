

<think>

The user is asking for detailed notes on Vectors for Class 12 ISC (Indian School Certificate) boards. This is a comprehensive topic that requires covering definitions, formulas, and properties. I should provide thorough, well-organized notes in prose format as requested in my instructions - avoiding bullet points and lists for explanations and using natural prose instead.

Let me cover all the important topics:

1. Introduction to Vectors
2. Types of Vectors
3. Position Vectors
4. Direction Cosines and Direction Ratios
5. Addition of Vectors
6. Multiplication of a Vector by a Scalar
7. Section Formula
8. Scalar (Dot) Product
9. Vector (Cross) Product
10. Scalar Triple Product
11. Coplanarity of Vectors

I'll write this in detailed prose format with all formulas properly formatted using LaTeX.

</think>

# Vectors: Complete Notes for Class 12 ISC

---

## 1. Introduction and Basic Concepts

A **scalar** is a quantity that has only magnitude, such as mass, temperature, speed, and distance. A **vector** is a quantity that possesses both magnitude and direction, such as velocity, force, displacement, and acceleration.

A vector is represented as \(\vec{a}\) or **a** (bold). The magnitude of vector \(\vec{a}\) is denoted by \(|\vec{a}|\) or simply \(a\).

Geometrically, a vector is represented by a directed line segment where the length represents magnitude and the arrow indicates direction. If a vector is drawn from point A to point B, then A is called the **initial point** (or tail) and B is called the **terminal point** (or head), written as \(\overrightarrow{AB}\).

---

## 2. Types of Vectors

A **zero vector** (or null vector) is a vector whose magnitude is zero. It is denoted by \(\vec{0}\). The initial and terminal points coincide, and it has no definite direction.

A **unit vector** is a vector whose magnitude is unity (equal to 1). The unit vector in the direction of \(\vec{a}\) is denoted by \(\hat{a}\) and is given by:
$$
\hat{a} = \frac{\vec{a}}{|\vec{a}|}
$$

**Coinitial vectors** are vectors that have the same initial point. **Collinear vectors** (or parallel vectors) are vectors that lie along the same line or parallel lines. Two vectors are collinear if one is a scalar multiple of the other, meaning \(\vec{b} = \lambda\vec{a}\) for some scalar \(\lambda\).

**Equal vectors** are vectors that have the same magnitude and direction. If \(\vec{a}\) and \(\vec{b}\) are equal, we write \(\vec{a} = \vec{b}\).

**Negative of a vector**: The negative of vector \(\vec{a}\), denoted by \(-\vec{a}\), is a vector having the same magnitude but opposite direction. Thus, \(\overrightarrow{AB} = -\overrightarrow{BA}\).

**Coplanar vectors** are vectors that lie in the same plane or can be made to lie in the same plane. Any two vectors are always coplanar, but three or more vectors may or may not be coplanar.

**Free vectors** can be displaced parallel to themselves and applied at any point, while **localized vectors** (or bound vectors) have a fixed initial point.

---

## 3. Position Vector

The position vector of a point P with respect to origin O is the vector \(\overrightarrow{OP}\). If P has coordinates \((x, y, z)\), then its position vector is:
$$
\vec{r} = x\hat{i} + y\hat{j} + z\hat{k}
$$

The **standard unit vectors** are \(\hat{i}\), \(\hat{j}\), and \(\hat{k}\), which are unit vectors along the positive x-axis, y-axis, and z-axis respectively. Their magnitudes are each equal to 1.

If A and B are two points with position vectors \(\vec{a}\) and \(\vec{b}\) respectively, then:
$$
\overrightarrow{AB} = \vec{b} - \vec{a} = \text{(Position vector of B)} - \text{(Position vector of A)}
$$

---

## 4. Magnitude of a Vector

If \(\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\), then the magnitude is:
$$
|\vec{a}| = \sqrt{a_1^2 + a_2^2 + a_3^2}
$$

For a two-dimensional vector \(\vec{a} = a_1\hat{i} + a_2\hat{j}\):
$$
|\vec{a}| = \sqrt{a_1^2 + a_2^2}
$$

The distance between two points A\((x_1, y_1, z_1)\) and B\((x_2, y_2, z_2)\) is:
$$
|\overrightarrow{AB}| = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}
$$

---

## 5. Direction Cosines and Direction Ratios

If a vector makes angles \(\alpha\), \(\beta\), and \(\gamma\) with the positive x, y, and z axes respectively, then \(\cos\alpha\), \(\cos\beta\), and \(\cos\gamma\) are called the **direction cosines** of the vector. They are usually denoted by \(l\), \(m\), and \(n\).

The fundamental relation connecting direction cosines is:
$$
l^2 + m^2 + n^2 = 1 \quad \text{or} \quad \cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1
$$

For a vector \(\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\), the direction cosines are:
$$
l = \frac{a_1}{|\vec{a}|}, \quad m = \frac{a_2}{|\vec{a}|}, \quad n = \frac{a_3}{|\vec{a}|}
$$

**Direction ratios** are any three numbers proportional to the direction cosines. If \(a\), \(b\), \(c\) are direction ratios, then:
$$
l = \frac{a}{\sqrt{a^2+b^2+c^2}}, \quad m = \frac{b}{\sqrt{a^2+b^2+c^2}}, \quad n = \frac{c}{\sqrt{a^2+b^2+c^2}}
$$

The direction ratios of a vector \(\vec{r} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\) are simply \(a_1\), \(a_2\), \(a_3\) (or any scalar multiple of these).

---

## 6. Addition of Vectors

**Triangle Law of Addition**: If two vectors are represented by two sides of a triangle taken in order, then their sum is represented by the third side taken in the opposite order. If \(\overrightarrow{AB} = \vec{a}\) and \(\overrightarrow{BC} = \vec{b}\), then \(\vec{a} + \vec{b} = \overrightarrow{AC}\).

**Parallelogram Law of Addition**: If two vectors are represented by two adjacent sides of a parallelogram, then their sum is represented by the diagonal of the parallelogram passing through the common point.

**Properties of Vector Addition**: Vector addition is commutative, meaning \(\vec{a} + \vec{b} = \vec{b} + \vec{a}\). It is also associative, meaning \((\vec{a} + \vec{b}) + \vec{c} = \vec{a} + (\vec{b} + \vec{c})\). The zero vector acts as the additive identity: \(\vec{a} + \vec{0} = \vec{a}\). Every vector has an additive inverse: \(\vec{a} + (-\vec{a}) = \vec{0}\).

If \(\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\) and \(\vec{b} = b_1\hat{i} + b_2\hat{j} + b_3\hat{k}\), then:
$$
\vec{a} + \vec{b} = (a_1+b_1)\hat{i} + (a_2+b_2)\hat{j} + (a_3+b_3)\hat{k}
$$
$$
\vec{a} - \vec{b} = (a_1-b_1)\hat{i} + (a_2-b_2)\hat{j} + (a_3-b_3)\hat{k}
$$

---

## 7. Multiplication of a Vector by a Scalar

If \(\vec{a}\) is a vector and \(\lambda\) is a scalar, then \(\lambda\vec{a}\) is a vector whose magnitude is \(|\lambda||\vec{a}|\). The direction is the same as \(\vec{a}\) if \(\lambda > 0\) and opposite if \(\lambda < 0\).

If \(\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\), then:
$$
\lambda\vec{a} = \lambda a_1\hat{i} + \lambda a_2\hat{j} + \lambda a_3\hat{k}
$$

**Properties**: Scalar multiplication is associative over scalars: \(\lambda(\mu\vec{a}) = (\lambda\mu)\vec{a}\). It distributes over vector addition: \(\lambda(\vec{a} + \vec{b}) = \lambda\vec{a} + \lambda\vec{b}\). It also distributes over scalar addition: \((\lambda + \mu)\vec{a} = \lambda\vec{a} + \mu\vec{a}\).

Two vectors \(\vec{a}\) and \(\vec{b}\) are **collinear** if and only if there exists a scalar \(\lambda\) such that \(\vec{b} = \lambda\vec{a}\), or equivalently, \(\frac{a_1}{b_1} = \frac{a_2}{b_2} = \frac{a_3}{b_3}\).

---

## 8. Section Formula

**Internal Division**: If a point P divides the line segment joining points A and B with position vectors \(\vec{a}\) and \(\vec{b}\) internally in the ratio \(m:n\), then the position vector of P is:
$$
\vec{p} = \frac{m\vec{b} + n\vec{a}}{m + n}
$$

**External Division**: If P divides AB externally in the ratio \(m:n\), then:
$$
\vec{p} = \frac{m\vec{b} - n\vec{a}}{m - n}
$$

**Midpoint Formula**: The position vector of the midpoint of AB (where the ratio is 1:1) is:
$$
\vec{p} = \frac{\vec{a} + \vec{b}}{2}
$$

**Centroid of a Triangle**: If A, B, C have position vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\), then the centroid G has position vector:
$$
\vec{g} = \frac{\vec{a} + \vec{b} + \vec{c}}{3}
$$

---

## 9. Scalar Product (Dot Product)

The **scalar product** of two vectors \(\vec{a}\) and \(\vec{b}\) is defined as:
$$
\vec{a} \cdot \vec{b} = |\vec{a}||\vec{b}|\cos\theta
$$
where \(\theta\) is the angle between the vectors (\(0 \leq \theta \leq \pi\)).

In component form, if \(\vec{a} = a_1\hat{i} + a_2\hat{j} + a_3\hat{k}\) and \(\vec{b} = b_1\hat{i} + b_2\hat{j} + b_3\hat{k}\):
$$
\vec{a} \cdot \vec{b} = a_1b_1 + a_2b_2 + a_3b_3
$$

**Angle Between Two Vectors**:
$$
\cos\theta = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}||\vec{b}|} = \frac{a_1b_1 + a_2b_2 + a_3b_3}{\sqrt{a_1^2+a_2^2+a_3^2}\sqrt{b_1^2+b_2^2+b_3^2}}
$$

**Properties of Dot Product**: It is commutative: \(\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}\). It distributes over addition: \(\vec{a} \cdot (\vec{b} + \vec{c}) = \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c}\). Scalar association holds: \((\lambda\vec{a}) \cdot \vec{b} = \lambda(\vec{a} \cdot \vec{b})\). The dot product of a vector with itself gives the square of its magnitude: \(\vec{a} \cdot \vec{a} = |\vec{a}|^2\).

**Orthogonality Condition**: Two non-zero vectors are perpendicular if and only if \(\vec{a} \cdot \vec{b} = 0\).

**Dot Products of Unit Vectors**: \(\hat{i} \cdot \hat{i} = \hat{j} \cdot \hat{j} = \hat{k} \cdot \hat{k} = 1\) and \(\hat{i} \cdot \hat{j} = \hat{j} \cdot \hat{k} = \hat{k} \cdot \hat{i} = 0\).

**Projection of \(\vec{a}\) on \(\vec{b}\)**:
$$
\text{Projection} = \frac{\vec{a} \cdot \vec{b}}{|\vec{b}|} = \vec{a} \cdot \hat{b}
$$

**Projection vector of \(\vec{a}\) on \(\vec{b}\)**:
$$
\text{Projection vector} = \left(\frac{\vec{a} \cdot \vec{b}}{|\vec{b}|^2}\right)\vec{b}
$$

---

## 10. Vector Product (Cross Product)

The **vector product** of two vectors \(\vec{a}\) and \(\vec{b}\) is defined as:
$$
\vec{a} \times \vec{b} = |\vec{a}||\vec{b}|\sin\theta \; \hat{n}
$$
where \(\theta\) is the angle between the vectors and \(\hat{n}\) is the unit vector perpendicular to both \(\vec{a}\) and \(\vec{b}\), following the right-hand rule.

The magnitude is:
$$
|\vec{a} \times \vec{b}| = |\vec{a}||\vec{b}|\sin\theta
$$

In component form:
$$
\vec{a} \times \vec{b} = \begin{vmatrix} \hat{i} & \hat{j} & \hat{k} \\ a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \end{vmatrix}
$$

Expanding this determinant:
$$
\vec{a} \times \vec{b} = (a_2b_3 - a_3b_2)\hat{i} - (a_1b_3 - a_3b_1)\hat{j} + (a_1b_2 - a_2b_1)\hat{k}
$$

**Properties of Cross Product**: It is anti-commutative: \(\vec{a} \times \vec{b} = -(\vec{b} \times \vec{a})\). It distributes over addition: \(\vec{a} \times (\vec{b} + \vec{c}) = \vec{a} \times \vec{b} + \vec{a} \times \vec{c}\). Scalar association holds: \((\lambda\vec{a}) \times \vec{b} = \lambda(\vec{a} \times \vec{b}) = \vec{a} \times (\lambda\vec{b})\). The cross product is not associative: \(\vec{a} \times (\vec{b} \times \vec{c}) \neq (\vec{a} \times \vec{b}) \times \vec{c}\) in general.

**Parallel Vectors**: Two non-zero vectors are parallel if and only if \(\vec{a} \times \vec{b} = \vec{0}\).

**Cross Products of Unit Vectors**: \(\hat{i} \times \hat{i} = \hat{j} \times \hat{j} = \hat{k} \times \hat{k} = \vec{0}\). Also, \(\hat{i} \times \hat{j} = \hat{k}\), \(\hat{j} \times \hat{k} = \hat{i}\), \(\hat{k} \times \hat{i} = \hat{j}\), and \(\hat{j} \times \hat{i} = -\hat{k}\), \(\hat{k} \times \hat{j} = -\hat{i}\), \(\hat{i} \times \hat{k} = -\hat{j}\).

**Area of Parallelogram**: The area of a parallelogram with adjacent sides \(\vec{a}\) and \(\vec{b}\) is:
$$
\text{Area} = |\vec{a} \times \vec{b}|
$$

**Area of Triangle**: The area of a triangle with sides \(\vec{a}\) and \(\vec{b}\) is:
$$
\text{Area} = \frac{1}{2}|\vec{a} \times \vec{b}|
$$

If the vertices have position vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\):
$$
\text{Area} = \frac{1}{2}|(\vec{b} - \vec{a}) \times (\vec{c} - \vec{a})| = \frac{1}{2}|\vec{AB} \times \vec{AC}|
$$

**Unit Vector Perpendicular to Two Vectors**:
$$
\hat{n} = \pm\frac{\vec{a} \times \vec{b}}{|\vec{a} \times \vec{b}|}
$$

---

## 11. Scalar Triple Product

The **scalar triple product** of three vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\) is defined as:
$$
[\vec{a} \; \vec{b} \; \vec{c}] = \vec{a} \cdot (\vec{b} \times \vec{c})
$$

In component form:
$$
[\vec{a} \; \vec{b} \; \vec{c}] = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{vmatrix}
$$

**Properties**: The scalar triple product is unchanged by cyclic permutation: \([\vec{a} \; \vec{b} \; \vec{c}] = [\vec{b} \; \vec{c} \; \vec{a}] = [\vec{c} \; \vec{a} \; \vec{b}]\). Interchanging two vectors changes the sign: \([\vec{a} \; \vec{b} \; \vec{c}] = -[\vec{b} \; \vec{a} \; \vec{c}]\). Also, \(\vec{a} \cdot (\vec{b} \times \vec{c}) = (\vec{a} \times \vec{b}) \cdot \vec{c}\).

**Volume of Parallelepiped**: The volume of a parallelepiped with coterminous edges \(\vec{a}\), \(\vec{b}\), \(\vec{c}\) is:
$$
V = |[\vec{a} \; \vec{b} \; \vec{c}]| = |\vec{a} \cdot (\vec{b} \times \vec{c})|
$$

**Volume of Tetrahedron**: The volume of a tetrahedron with coterminous edges \(\vec{a}\), \(\vec{b}\), \(\vec{c}\) is:
$$
V = \frac{1}{6}|[\vec{a} \; \vec{b} \; \vec{c}]|
$$

**Coplanarity of Vectors**: Three vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\) are coplanar if and only if:
$$
[\vec{a} \; \vec{b} \; \vec{c}] = 0
$$

**Coplanarity of Four Points**: Four points A, B, C, D with position vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\), \(\vec{d}\) are coplanar if and only if:
$$
[\overrightarrow{AB} \; \overrightarrow{AC} \; \overrightarrow{AD}] = 0
$$

---

## 12. Important Results and Identities

**Lagrange's Identity**:
$$
|\vec{a} \times \vec{b}|^2 = |\vec{a}|^2|\vec{b}|^2 - (\vec{a} \cdot \vec{b})^2
$$

**Vector equation of a line** passing through point \(\vec{a}\) and parallel to \(\vec{b}\):
$$
\vec{r} = \vec{a} + \lambda\vec{b}
$$

**Vector equation of a line** passing through two points with position vectors \(\vec{a}\) and \(\vec{b}\):
$$
\vec{r} = \vec{a} + \lambda(\vec{b} - \vec{a})
$$

**Condition for three points to be collinear**: Points A, B, C with position vectors \(\vec{a}\), \(\vec{b}\), \(\vec{c}\) are collinear if \(\overrightarrow{AB} = \lambda\overrightarrow{BC}\) for some scalar \(\lambda\), or equivalently, \(\overrightarrow{AB} \times \overrightarrow{AC} = \vec{0}\).

---

## 13. Summary of Key Formulas

**Magnitude**: \(|\vec{a}| = \sqrt{a_1^2 + a_2^2 + a_3^2}\)

**Unit vector**: \(\hat{a} = \frac{\vec{a}}{|\vec{a}|}\)

**Section formula (internal)**: \(\vec{p} = \frac{m\vec{b} + n\vec{a}}{m+n}\)

**Dot product**: \(\vec{a} \cdot \vec{b} = a_1b_1 + a_2b_2 + a_3b_3 = |\vec{a}||\vec{b}|\cos\theta\)

**Cross product magnitude**: \(|\vec{a} \times \vec{b}| = |\vec{a}||\vec{b}|\sin\theta\)

**Angle between vectors**: \(\cos\theta = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}||\vec{b}|}\)

**Projection**: \(\text{proj}_{\vec{b}}\vec{a} = \frac{\vec{a} \cdot \vec{b}}{|\vec{b}|}\)

**Area of triangle**: \(\frac{1}{2}|\vec{a} \times \vec{b}|\)

**Area of parallelogram**: \(|\vec{a} \times \vec{b}|\)

**Volume of parallelepiped**: \(|[\vec{a} \; \vec{b} \; \vec{c}]|\)

**Volume of tetrahedron**: \(\frac{1}{6}|[\vec{a} \; \vec{b} \; \vec{c}]|\)

**Coplanarity condition**: \([\vec{a} \; \vec{b} \; \vec{c}] = 0\)

**Perpendicularity condition**: \(\vec{a} \cdot \vec{b} = 0\)

**Parallelism condition**: \(\vec{a} \times \vec{b} = \vec{0}\)

---

These notes cover the complete Vector chapter as per the ISC Class 12 syllabus. Make sure to practice numerical problems from each section to solidify your understanding.