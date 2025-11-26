

<think>

The user is asking for detailed notes on Inverse Trigonometric Functions for Class 12 ISC Board. This is a comprehensive topic that requires covering definitions, domains, ranges, principal value branches, properties, and formulas. I need to provide thorough, well-organized notes in prose format without excessive bullet points or lists, as per my instructions. I'll use proper mathematical notation with \(...\) for inline formulas and $$...$$ for display formulas.

Let me organize this comprehensively:

1. Introduction and Definition
2. Principal Value Branches (Domain and Range)
3. Properties of Inverse Trigonometric Functions
4. Important Formulas
5. Conversion Formulas
6. Addition and Subtraction Formulas
7. Multiple Angle Formulas
8. Miscellaneous Properties

This is educational content so I should be thorough and clear.

</think>

# Inverse Trigonometric Functions — Complete Notes for ISC Class 12

---

## 1. Introduction and Definition

Trigonometric functions are periodic and hence many-to-one, meaning they do not have inverses over their entire domains. To define inverse trigonometric functions, we restrict the domains of trigonometric functions to specific intervals where they become one-to-one (bijective). The resulting inverses are called **principal value branches** of inverse trigonometric functions.

If \(y = \sin x\), then we write \(x = \sin^{-1} y\), read as "sine inverse y" or "arc sine y." The notation \(\sin^{-1} x\) should not be confused with \((\sin x)^{-1} = \csc x\). Here, \(\sin^{-1} x\) represents an angle whose sine is \(x\).

---

## 2. Principal Value Branches — Domain and Range

For inverse trigonometric functions to be well-defined, we select specific intervals called principal value branches.

**Inverse Sine Function:**
The function \(y = \sin^{-1} x\) is defined with domain \([-1, 1]\) and range \(\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]\). This means \(\sin^{-1} x\) always returns an angle in the first or fourth quadrant.

**Inverse Cosine Function:**
The function \(y = \cos^{-1} x\) is defined with domain \([-1, 1]\) and range \([0, \pi]\). The output is always an angle in the first or second quadrant.

**Inverse Tangent Function:**
The function \(y = \tan^{-1} x\) is defined with domain \((-\infty, \infty)\), meaning all real numbers, and range \(\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)\). Note that the endpoints are excluded.

**Inverse Cotangent Function:**
The function \(y = \cot^{-1} x\) is defined with domain \((-\infty, \infty)\) and range \((0, \pi)\). The endpoints are excluded from the range.

**Inverse Secant Function:**
The function \(y = \sec^{-1} x\) is defined with domain \((-\infty, -1] \cup [1, \infty)\) and range \([0, \pi] - \left\{\frac{\pi}{2}\right\}\), which means all values from \(0\) to \(\pi\) except \(\frac{\pi}{2}\).

**Inverse Cosecant Function:**
The function \(y = \csc^{-1} x\) is defined with domain \((-\infty, -1] \cup [1, \infty)\) and range \(\left[-\frac{\pi}{2}, \frac{\pi}{2}\right] - \{0\}\), excluding zero from the interval.

---

## 3. Properties of Inverse Trigonometric Functions

### 3.1 Property Set I — Composition with Original Functions

When an inverse trigonometric function is composed with its corresponding trigonometric function, we obtain the identity function, provided the values lie within the principal domain.

$$\sin(\sin^{-1} x) = x \quad \text{for } x \in [-1, 1]$$

$$\cos(\cos^{-1} x) = x \quad \text{for } x \in [-1, 1]$$

$$\tan(\tan^{-1} x) = x \quad \text{for } x \in \mathbb{R}$$

$$\cot(\cot^{-1} x) = x \quad \text{for } x \in \mathbb{R}$$

$$\sec(\sec^{-1} x) = x \quad \text{for } x \in (-\infty, -1] \cup [1, \infty)$$

$$\csc(\csc^{-1} x) = x \quad \text{for } x \in (-\infty, -1] \cup [1, \infty)$$

### 3.2 Property Set II — Inverse Composition

When a trigonometric function is composed with its inverse, the result equals the angle, but only when the angle lies within the principal value range.

$$\sin^{-1}(\sin \theta) = \theta \quad \text{for } \theta \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$$

$$\cos^{-1}(\cos \theta) = \theta \quad \text{for } \theta \in [0, \pi]$$

$$\tan^{-1}(\tan \theta) = \theta \quad \text{for } \theta \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$$

$$\cot^{-1}(\cot \theta) = \theta \quad \text{for } \theta \in (0, \pi)$$

$$\sec^{-1}(\sec \theta) = \theta \quad \text{for } \theta \in [0, \pi], \theta \neq \frac{\pi}{2}$$

$$\csc^{-1}(\csc \theta) = \theta \quad \text{for } \theta \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right], \theta \neq 0$$

### 3.3 Property Set III — Negative Argument Properties

These properties describe how inverse trigonometric functions behave when the argument is negated.

$$\sin^{-1}(-x) = -\sin^{-1} x \quad \text{for } x \in [-1, 1]$$

$$\cos^{-1}(-x) = \pi - \cos^{-1} x \quad \text{for } x \in [-1, 1]$$

$$\tan^{-1}(-x) = -\tan^{-1} x \quad \text{for } x \in \mathbb{R}$$

$$\cot^{-1}(-x) = \pi - \cot^{-1} x \quad \text{for } x \in \mathbb{R}$$

$$\sec^{-1}(-x) = \pi - \sec^{-1} x \quad \text{for } |x| \geq 1$$

$$\csc^{-1}(-x) = -\csc^{-1} x \quad \text{for } |x| \geq 1$$

The functions \(\sin^{-1} x\), \(\tan^{-1} x\), and \(\csc^{-1} x\) are **odd functions**, while \(\cos^{-1} x\), \(\cot^{-1} x\), and \(\sec^{-1} x\) are **neither odd nor even**.

### 3.4 Property Set IV — Complementary Relationships

$$\sin^{-1} x + \cos^{-1} x = \frac{\pi}{2} \quad \text{for } x \in [-1, 1]$$

$$\tan^{-1} x + \cot^{-1} x = \frac{\pi}{2} \quad \text{for } x \in \mathbb{R}$$

$$\sec^{-1} x + \csc^{-1} x = \frac{\pi}{2} \quad \text{for } |x| \geq 1$$

### 3.5 Property Set V — Reciprocal Arguments

$$\sin^{-1}\left(\frac{1}{x}\right) = \csc^{-1} x \quad \text{for } |x| \geq 1$$

$$\cos^{-1}\left(\frac{1}{x}\right) = \sec^{-1} x \quad \text{for } |x| \geq 1$$

For the tangent-cotangent relationship, care must be taken with signs:

$$\tan^{-1}\left(\frac{1}{x}\right) = \cot^{-1} x \quad \text{for } x > 0$$

$$\tan^{-1}\left(\frac{1}{x}\right) = \cot^{-1} x - \pi \quad \text{for } x < 0$$

Alternatively, we can write:

$$\tan^{-1}\left(\frac{1}{x}\right) = \begin{cases} \cot^{-1} x & \text{if } x > 0 \\ -\pi + \cot^{-1} x & \text{if } x < 0 \end{cases}$$

---

## 4. Addition and Subtraction Formulas

### 4.1 Sum of Two Inverse Tangents

$$\tan^{-1} x + \tan^{-1} y = \tan^{-1}\left(\frac{x + y}{1 - xy}\right) \quad \text{if } xy < 1$$

$$\tan^{-1} x + \tan^{-1} y = \pi + \tan^{-1}\left(\frac{x + y}{1 - xy}\right) \quad \text{if } xy > 1, x > 0, y > 0$$

$$\tan^{-1} x + \tan^{-1} y = -\pi + \tan^{-1}\left(\frac{x + y}{1 - xy}\right) \quad \text{if } xy > 1, x < 0, y < 0$$

### 4.2 Difference of Two Inverse Tangents

$$\tan^{-1} x - \tan^{-1} y = \tan^{-1}\left(\frac{x - y}{1 + xy}\right) \quad \text{if } xy > -1$$

### 4.3 Sum of Two Inverse Sines

$$\sin^{-1} x + \sin^{-1} y = \sin^{-1}\left(x\sqrt{1-y^2} + y\sqrt{1-x^2}\right)$$

This formula is valid when \(x, y \in [-1, 1]\) and \(x^2 + y^2 \leq 1\), or when \(x, y \geq 0\) and \(x^2 + y^2 \leq 1\).

When \(x, y > 0\) and \(x^2 + y^2 > 1\):

$$\sin^{-1} x + \sin^{-1} y = \pi - \sin^{-1}\left(x\sqrt{1-y^2} + y\sqrt{1-x^2}\right)$$

### 4.4 Difference of Two Inverse Sines

$$\sin^{-1} x - \sin^{-1} y = \sin^{-1}\left(x\sqrt{1-y^2} - y\sqrt{1-x^2}\right)$$

### 4.5 Sum of Two Inverse Cosines

$$\cos^{-1} x + \cos^{-1} y = \cos^{-1}\left(xy - \sqrt{1-x^2}\sqrt{1-y^2}\right) \quad \text{if } x + y \geq 0$$

$$\cos^{-1} x + \cos^{-1} y = 2\pi - \cos^{-1}\left(xy - \sqrt{1-x^2}\sqrt{1-y^2}\right) \quad \text{if } x + y < 0$$

### 4.6 Difference of Two Inverse Cosines

$$\cos^{-1} x - \cos^{-1} y = \cos^{-1}\left(xy + \sqrt{1-x^2}\sqrt{1-y^2}\right)$$

### 4.7 Sum of Three Inverse Tangents

$$\tan^{-1} x + \tan^{-1} y + \tan^{-1} z = \tan^{-1}\left(\frac{x + y + z - xyz}{1 - xy - yz - zx}\right)$$

This is valid when the denominator is positive and the sum lies within the principal range.

---

## 5. Double and Triple Angle Formulas

### 5.1 Double Angle Formulas for Inverse Tangent

$$2\tan^{-1} x = \sin^{-1}\left(\frac{2x}{1+x^2}\right) \quad \text{for } |x| \leq 1$$

$$2\tan^{-1} x = \cos^{-1}\left(\frac{1-x^2}{1+x^2}\right) \quad \text{for } x \geq 0$$

$$2\tan^{-1} x = \tan^{-1}\left(\frac{2x}{1-x^2}\right) \quad \text{for } |x| < 1$$

### 5.2 Extended Formulas with Conditions

For \(x > 1\):
$$2\tan^{-1} x = \pi - \sin^{-1}\left(\frac{2x}{1+x^2}\right)$$

For \(x < -1\):
$$2\tan^{-1} x = -\pi - \sin^{-1}\left(\frac{2x}{1+x^2}\right)$$

### 5.3 Triple Angle Formulas

$$3\sin^{-1} x = \sin^{-1}(3x - 4x^3) \quad \text{for } |x| \leq \frac{1}{2}$$

$$3\cos^{-1} x = \cos^{-1}(4x^3 - 3x) \quad \text{for } \frac{1}{2} \leq x \leq 1$$

$$3\tan^{-1} x = \tan^{-1}\left(\frac{3x - x^3}{1 - 3x^2}\right) \quad \text{for } |x| < \frac{1}{\sqrt{3}}$$

---

## 6. Conversion Between Inverse Trigonometric Functions

These formulas help in converting one inverse trigonometric function to another.

### 6.1 Expressing in Terms of Inverse Sine

If \(\theta = \sin^{-1} x\), then \(\sin \theta = x\), and we can derive:

$$\cos^{-1}\sqrt{1-x^2} = \sin^{-1} x \quad \text{for } 0 \leq x \leq 1$$

$$\tan^{-1}\left(\frac{x}{\sqrt{1-x^2}}\right) = \sin^{-1} x \quad \text{for } -1 < x < 1$$

### 6.2 Expressing in Terms of Inverse Cosine

If \(\theta = \cos^{-1} x\), then:

$$\sin^{-1}\sqrt{1-x^2} = \cos^{-1} x \quad \text{for } 0 \leq x \leq 1$$

$$\tan^{-1}\left(\frac{\sqrt{1-x^2}}{x}\right) = \cos^{-1} x \quad \text{for } 0 < x \leq 1$$

### 6.3 Expressing in Terms of Inverse Tangent

If \(\theta = \tan^{-1} x\), then:

$$\sin^{-1}\left(\frac{x}{\sqrt{1+x^2}}\right) = \tan^{-1} x$$

$$\cos^{-1}\left(\frac{1}{\sqrt{1+x^2}}\right) = \tan^{-1} x \quad \text{for } x \geq 0$$

---

## 7. Important Standard Results

### 7.1 Special Value Sums

$$\tan^{-1} 1 + \tan^{-1} 2 + \tan^{-1} 3 = \pi$$

$$\tan^{-1} 1 = \frac{\pi}{4}$$

$$\tan^{-1}\left(\frac{1}{2}\right) + \tan^{-1}\left(\frac{1}{3}\right) = \frac{\pi}{4}$$

### 7.2 Useful Identity for Problem Solving

$$\tan^{-1}\left(\frac{1}{n}\right) - \tan^{-1}\left(\frac{1}{n+1}\right) = \tan^{-1}\left(\frac{1}{n^2+n+1}\right)$$

This identity is particularly useful for telescoping series.

$$\tan^{-1}(n+1) - \tan^{-1}(n) = \tan^{-1}\left(\frac{1}{1+n(n+1)}\right)$$

---

## 8. Principal Values of Common Angles

Knowing the principal values of inverse trigonometric functions at standard angles is essential for solving problems quickly.

For inverse sine: \(\sin^{-1}(0) = 0\), \(\sin^{-1}\left(\frac{1}{2}\right) = \frac{\pi}{6}\), \(\sin^{-1}\left(\frac{\sqrt{2}}{2}\right) = \frac{\pi}{4}\), \(\sin^{-1}\left(\frac{\sqrt{3}}{2}\right) = \frac{\pi}{3}\), and \(\sin^{-1}(1) = \frac{\pi}{2}\).

For inverse cosine: \(\cos^{-1}(1) = 0\), \(\cos^{-1}\left(\frac{\sqrt{3}}{2}\right) = \frac{\pi}{6}\), \(\cos^{-1}\left(\frac{\sqrt{2}}{2}\right) = \frac{\pi}{4}\), \(\cos^{-1}\left(\frac{1}{2}\right) = \frac{\pi}{3}\), \(\cos^{-1}(0) = \frac{\pi}{2}\), and \(\cos^{-1}(-1) = \pi\).

For inverse tangent: \(\tan^{-1}(0) = 0\), \(\tan^{-1}\left(\frac{1}{\sqrt{3}}\right) = \frac{\pi}{6}\), \(\tan^{-1}(1) = \frac{\pi}{4}\), and \(\tan^{-1}(\sqrt{3}) = \frac{\pi}{3}\).

---

## 9. Graphs of Inverse Trigonometric Functions

Understanding the graphical behavior is important for visualization.

The graph of \(y = \sin^{-1} x\) is an increasing curve from \((-1, -\frac{\pi}{2})\) to \((1, \frac{\pi}{2})\), passing through the origin. It is symmetric about the origin since sine inverse is an odd function.

The graph of \(y = \cos^{-1} x\) is a decreasing curve from \((-1, \pi)\) to \((1, 0)\), passing through \((0, \frac{\pi}{2})\). It has no symmetry about the origin or y-axis.

The graph of \(y = \tan^{-1} x\) is an increasing curve over all real numbers, with horizontal asymptotes at \(y = -\frac{\pi}{2}\) and \(y = \frac{\pi}{2}\). It passes through the origin and is symmetric about the origin.

---

## 10. Derivatives of Inverse Trigonometric Functions

For calculus applications, the derivatives are:

$$\frac{d}{dx}(\sin^{-1} x) = \frac{1}{\sqrt{1-x^2}} \quad \text{for } |x| < 1$$

$$\frac{d}{dx}(\cos^{-1} x) = \frac{-1}{\sqrt{1-x^2}} \quad \text{for } |x| < 1$$

$$\frac{d}{dx}(\tan^{-1} x) = \frac{1}{1+x^2} \quad \text{for all } x \in \mathbb{R}$$

$$\frac{d}{dx}(\cot^{-1} x) = \frac{-1}{1+x^2} \quad \text{for all } x \in \mathbb{R}$$

$$\frac{d}{dx}(\sec^{-1} x) = \frac{1}{|x|\sqrt{x^2-1}} \quad \text{for } |x| > 1$$

$$\frac{d}{dx}(\csc^{-1} x) = \frac{-1}{|x|\sqrt{x^2-1}} \quad \text{for } |x| > 1$$

---

## 11. Tips for Solving Problems

When solving equations involving inverse trigonometric functions, always verify that your answer lies within the principal value range. A common mistake is to forget the domain restrictions.

When simplifying expressions, use the complementary relationships to convert between functions. For instance, if an expression involves both \(\sin^{-1}\) and \(\cos^{-1}\), use the identity \(\sin^{-1} x + \cos^{-1} x = \frac{\pi}{2}\) to simplify.

For proving identities involving sums of inverse tangents, take the tangent of both sides and use the addition formula. Remember to consider the quadrant of the resulting angle.

When dealing with composite functions like \(\sin(\cos^{-1} x)\), construct a right triangle with appropriate sides and use the Pythagorean theorem to find the required ratio.

---

These notes cover the complete syllabus for Inverse Trigonometric Functions as prescribed by the ISC Class 12 board. Practice applying these properties and formulas through numerical problems to develop fluency with the concepts.