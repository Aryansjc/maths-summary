

<think>

The user is asking for detailed notes on Relations and Functions for Class 12 ISC (Indian School Certificate) board exams. This is a math topic, so I need to cover all definitions, formulas, and properties comprehensively. I should use proper LaTeX formatting for mathematical expressions.

Let me organize this systematically:

1. Relations
   - Definition
   - Types of relations (reflexive, symmetric, transitive, equivalence, etc.)
   - Properties

2. Functions
   - Definition
   - Types of functions (one-one, onto, bijective, etc.)
   - Composition of functions
   - Inverse of functions
   - Binary operations

I'll write this in prose format with proper mathematical notation, avoiding excessive bullet points as per instructions. However, for educational notes like this, some structured format with definitions is appropriate.

</think>

# Relations and Functions: Complete Notes for Class 12 ISC

---

## PART A: RELATIONS

### 1. Cartesian Product of Sets

If A and B are two non-empty sets, then the Cartesian product \(A \times B\) is defined as the set of all ordered pairs \((a, b)\) where \(a \in A\) and \(b \in B\).

$$
A \times B = \{(a, b) : a \in A \text{ and } b \in B\}
$$

**Key Results:**

The number of elements in the Cartesian product is given by \(n(A \times B) = n(A) \cdot n(B)\).

In general, \(A \times B \neq B \times A\), meaning the Cartesian product is not commutative.

If either A or B is empty, then \(A \times B = \phi\).

---

### 2. Definition of Relation

A relation R from set A to set B is a subset of \(A \times B\). If \((a, b) \in R\), we write \(aRb\) and say "a is related to b."

**Domain:** The set of all first elements of the ordered pairs in R is called the domain of R.
$$
\text{Domain}(R) = \{a : (a, b) \in R\}
$$

**Range:** The set of all second elements of the ordered pairs in R is called the range of R.
$$
\text{Range}(R) = \{b : (a, b) \in R\}
$$

**Co-domain:** If R is a relation from A to B, then B is called the co-domain of R. Note that Range ⊆ Co-domain.

---

### 3. Relation on a Set

A relation R on set A means R is a relation from A to A, i.e., \(R \subseteq A \times A\).

**Total number of relations** possible on a set A with n elements is \(2^{n^2}\).

---

### 4. Types of Relations

#### (i) Empty Relation
A relation R on set A is called empty if \(R = \phi\), meaning no element of A is related to any element of A.

#### (ii) Universal Relation
A relation R on set A is universal if \(R = A \times A\), meaning every element of A is related to every element of A.

#### (iii) Identity Relation
The identity relation \(I_A\) on set A is defined as:
$$
I_A = \{(a, a) : a \in A\}
$$
Every element is related only to itself.

#### (iv) Reflexive Relation
A relation R on set A is reflexive if \((a, a) \in R\) for every \(a \in A\).

In other words, every element must be related to itself.

**Example:** If \(A = \{1, 2, 3\}\), then R must contain \((1,1), (2,2), (3,3)\) to be reflexive.

#### (v) Symmetric Relation
A relation R on set A is symmetric if whenever \((a, b) \in R\), then \((b, a) \in R\).

$$
(a, b) \in R \Rightarrow (b, a) \in R \text{ for all } a, b \in A
$$

**Example:** If \((1, 2) \in R\), then \((2, 1)\) must also be in R.

#### (vi) Transitive Relation
A relation R on set A is transitive if whenever \((a, b) \in R\) and \((b, c) \in R\), then \((a, c) \in R\).

$$
(a, b) \in R \text{ and } (b, c) \in R \Rightarrow (a, c) \in R
$$

**Example:** If \((1, 2) \in R\) and \((2, 3) \in R\), then \((1, 3)\) must be in R.

#### (vii) Equivalence Relation
A relation R on set A is an equivalence relation if it is simultaneously reflexive, symmetric, and transitive.

**Equivalence Class:** If R is an equivalence relation on set A and \(a \in A\), the equivalence class of a is:
$$
[a] = \{x \in A : (x, a) \in R\}
$$

The collection of all equivalence classes partitions the set A.

#### (viii) Antisymmetric Relation
A relation R on set A is antisymmetric if \((a, b) \in R\) and \((b, a) \in R\) implies \(a = b\).

---

### 5. Important Results on Relations

The number of reflexive relations on a set with n elements is \(2^{n^2 - n}\).

The number of symmetric relations on a set with n elements is \(2^{\frac{n(n+1)}{2}}\).

The number of reflexive and symmetric relations on a set with n elements is \(2^{\frac{n(n-1)}{2}}\).

---

## PART B: FUNCTIONS

### 1. Definition of Function

A relation f from set A to set B is called a function (or mapping) if every element of A has a unique image in B.

**Notation:** \(f: A \rightarrow B\) means f is a function from A to B.

If \(f(a) = b\), then b is called the image of a, and a is called the pre-image of b.

**Conditions for a relation to be a function:**

Every element of A must have an image in B (existence condition).

No element of A can have more than one image in B (uniqueness condition).

---

### 2. Domain, Co-domain, and Range

For \(f: A \rightarrow B\):

**Domain** = A (the set of all inputs)

**Co-domain** = B (the set of all possible outputs)

**Range** = \(\{f(x) : x \in A\}\) = set of all actual outputs

Note: Range ⊆ Co-domain always.

---

### 3. Types of Functions

#### (i) One-One Function (Injective)
A function \(f: A \rightarrow B\) is one-one (or injective) if different elements of A have different images in B.

$$
f(x_1) = f(x_2) \Rightarrow x_1 = x_2
$$

Or equivalently: \(x_1 \neq x_2 \Rightarrow f(x_1) \neq f(x_2)\)

**Test:** To prove f is one-one, assume \(f(x_1) = f(x_2)\) and show that \(x_1 = x_2\).

**Graphical Test:** A function is one-one if every horizontal line intersects the graph at most once.

#### (ii) Many-One Function
A function that is not one-one is many-one. Two or more elements of the domain have the same image.

#### (iii) Onto Function (Surjective)
A function \(f: A \rightarrow B\) is onto (or surjective) if every element of B has at least one pre-image in A.

$$
\text{Range of } f = \text{Co-domain of } f = B
$$

For every \(y \in B\), there exists at least one \(x \in A\) such that \(f(x) = y\).

#### (iv) Into Function
A function that is not onto is called into. Some elements of B have no pre-image, meaning Range ⊂ Co-domain (proper subset).

#### (v) Bijective Function (One-One and Onto)
A function \(f: A \rightarrow B\) is bijective if it is both one-one and onto.

For a bijection, \(n(A) = n(B)\).

Bijective functions are also called one-to-one correspondences.

---

### 4. Number of Functions

If \(n(A) = m\) and \(n(B) = n\):

Total number of functions from A to B = \(n^m\)

Number of one-one functions from A to B = \(\frac{n!}{(n-m)!}\) if \(m \leq n\), and 0 if \(m > n\)

Number of onto functions from A to B (when \(m \geq n\)) is given by:
$$
\sum_{r=0}^{n-1} (-1)^r \binom{n}{r} (n-r)^m
$$

Number of bijective functions from A to B = \(n!\) if \(m = n\), and 0 otherwise

---

### 5. Composition of Functions

If \(f: A \rightarrow B\) and \(g: B \rightarrow C\), then the composition of f and g, denoted by \(gof\) (or \(g \circ f\)), is a function from A to C defined by:

$$
(gof)(x) = g(f(x)) \text{ for all } x \in A
$$

**Properties of Composition:**

Composition is not commutative in general: \(fog \neq gof\)

Composition is associative: \((fog)oh = fo(goh)\)

If f and g are both one-one, then \(gof\) is also one-one.

If f and g are both onto, then \(gof\) is also onto.

If f and g are both bijective, then \(gof\) is also bijective.

The composition of a function with the identity function gives the function itself: \(f \circ I_A = f\) and \(I_B \circ f = f\).

---

### 6. Invertible Functions and Inverse

A function \(f: A \rightarrow B\) is invertible if there exists a function \(g: B \rightarrow A\) such that:
$$
gof = I_A \text{ and } fog = I_B
$$

**Condition for Invertibility:** A function is invertible if and only if it is bijective (both one-one and onto).

**Inverse Function:** If f is invertible, the inverse function \(f^{-1}: B \rightarrow A\) is defined by:
$$
f^{-1}(y) = x \iff f(x) = y
$$

**Method to Find Inverse:**

Write \(y = f(x)\), then solve for x in terms of y. The resulting expression gives \(f^{-1}(y)\). Replace y with x to get \(f^{-1}(x)\).

**Properties of Inverse Functions:**

The inverse of a bijection is also a bijection.

\((f^{-1})^{-1} = f\)

If \(f: A \rightarrow B\) and \(g: B \rightarrow C\) are bijections, then \((gof)^{-1} = f^{-1}og^{-1}\).

\(f^{-1}of = I_A\) and \(fof^{-1} = I_B\)

The graph of \(f^{-1}\) is the reflection of the graph of f about the line \(y = x\).

---

### 7. Binary Operations

A binary operation \(*\) on a set A is a function \(*: A \times A \rightarrow A\), which associates each ordered pair \((a, b)\) of elements of A to a unique element \(a * b\) in A.

**Notation:** We write \(a * b\) instead of \(*((a, b))\).

**Closure Property:** If \(a * b \in A\) for all \(a, b \in A\), the operation is closed on A. This is automatically satisfied by the definition of binary operation.

---

### 8. Properties of Binary Operations

#### (i) Commutative Property
A binary operation \(*\) on A is commutative if:
$$
a * b = b * a \text{ for all } a, b \in A
$$

#### (ii) Associative Property
A binary operation \(*\) on A is associative if:
$$
(a * b) * c = a * (b * c) \text{ for all } a, b, c \in A
$$

#### (iii) Identity Element
An element \(e \in A\) is called the identity element for operation \(*\) if:
$$
a * e = e * a = a \text{ for all } a \in A
$$

The identity element, if it exists, is unique.

#### (iv) Inverse Element
For a binary operation \(*\) with identity e, an element \(a \in A\) has an inverse \(b \in A\) if:
$$
a * b = b * a = e
$$

The inverse of a, if it exists and \(*\) is associative, is unique and denoted by \(a^{-1}\).

---

### 9. Operation Tables (Cayley Tables)

For a finite set \(A = \{a_1, a_2, ..., a_n\}\), a binary operation can be represented using an \(n \times n\) table where the entry in row i and column j is \(a_i * a_j\).

**Reading from the table:**

The operation is commutative if the table is symmetric about the main diagonal.

An identity element e exists if the row and column corresponding to e reproduce the original set in order.

---

### 10. Important Examples of Binary Operations

**Addition on \(\mathbb{R}\):** Commutative, associative, identity is 0, inverse of a is \(-a\).

**Multiplication on \(\mathbb{R}\):** Commutative, associative, identity is 1, inverse of \(a \neq 0\) is \(\frac{1}{a}\).

**Subtraction on \(\mathbb{R}\):** Neither commutative nor associative.

**Division on \(\mathbb{R}^*\):** Not commutative, not associative.

---

## QUICK REVISION FORMULAS

| Concept | Formula/Condition |
|---------|-------------------|
| Cartesian Product | \(n(A \times B) = n(A) \cdot n(B)\) |
| Total Relations on set A | \(2^{n^2}\) where \(n = n(A)\) |
| Reflexive Relations | \(2^{n^2 - n}\) |
| Symmetric Relations | \(2^{\frac{n(n+1)}{2}}\) |
| Total Functions from A to B | \(n^m\) where \(m = n(A), n = n(B)\) |
| One-one condition | \(f(x_1) = f(x_2) \Rightarrow x_1 = x_2\) |
| Onto condition | Range = Co-domain |
| Invertibility | Function must be bijective |
| Inverse of composition | \((gof)^{-1} = f^{-1}og^{-1}\) |

---

These notes cover the complete syllabus for Relations and Functions as per ISC Class 12. Good luck with your preparation!