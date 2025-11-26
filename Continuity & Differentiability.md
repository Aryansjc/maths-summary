

<think>

The user is asking for detailed notes on Continuity and Differentiability for Class 12 ISC board exams. This is a mathematics topic that requires comprehensive coverage of definitions, formulas, and properties. I should organize this well with clear sections, but since this is educational/technical content, I should write in prose with proper explanations rather than excessive bullet points. However, for mathematical definitions and formulas, some structured presentation is appropriate.

Let me cover:
1. Continuity - definition, types of discontinuity, properties, continuity of standard functions
2. Differentiability - definition, relationship with continuity, derivatives of standard functions
3. Rules of differentiation
4. Derivatives of composite functions (chain rule)
5. Derivatives of implicit functions
6. Derivatives of inverse trigonometric functions
7. Exponential and logarithmic functions
8. Logarithmic differentiation
9. Derivatives of parametric functions
10. Second order derivatives
11. Mean Value Theorems (Rolle's and Lagrange's)

I'll use proper LaTeX formatting as instructed.

</think>

# Continuity and Differentiability - Class 12 ISC

## PART 1: CONTINUITY

### Definition of Continuity at a Point

A function \(f(x)\) is said to be continuous at a point \(x = a\) if the following three conditions are satisfied:

**Condition 1:** \(f(a)\) is defined (the function exists at \(x = a\))

**Condition 2:** \(\lim_{x \to a} f(x)\) exists (both left-hand and right-hand limits exist and are equal)

**Condition 3:** \(\lim_{x \to a} f(x) = f(a)\) (the limit equals the function value)

Mathematically, this means:
$$
\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = f(a)
$$

where \(\lim_{x \to a^-} f(x)\) is the **Left Hand Limit (LHL)** and \(\lim_{x \to a^+} f(x)\) is the **Right Hand Limit (RHL)**.

---

### Continuity in an Interval

**Continuity in an Open Interval:** A function \(f(x)\) is continuous in an open interval \((a, b)\) if it is continuous at every point in that interval.

**Continuity in a Closed Interval:** A function \(f(x)\) is continuous in a closed interval \([a, b]\) if:
- \(f(x)\) is continuous in the open interval \((a, b)\)
- \(\lim_{x \to a^+} f(x) = f(a)\) (right-continuous at \(a\))
- \(\lim_{x \to b^-} f(x) = f(b)\) (left-continuous at \(b\))

---

### Types of Discontinuity

**Removable Discontinuity:** When \(\lim_{x \to a} f(x)\) exists but is not equal to \(f(a)\), or \(f(a)\) is not defined. The discontinuity can be removed by redefining the function at that point.

**Jump Discontinuity (Non-Removable of First Kind):** When both left-hand and right-hand limits exist but are not equal:
$$
\lim_{x \to a^-} f(x) \neq \lim_{x \to a^+} f(x)
$$
The **jump** of discontinuity is defined as \(\left|\lim_{x \to a^+} f(x) - \lim_{x \to a^-} f(x)\right|\).

**Infinite Discontinuity (Non-Removable of Second Kind):** When at least one of the one-sided limits is infinite or does not exist.

---

### Properties of Continuous Functions

If \(f(x)\) and \(g(x)\) are continuous at \(x = a\), then the following functions are also continuous at \(x = a\):

**Property 1:** \(f(x) \pm g(x)\) is continuous (sum and difference)

**Property 2:** \(f(x) \cdot g(x)\) is continuous (product)

**Property 3:** \(\dfrac{f(x)}{g(x)}\) is continuous, provided \(g(a) \neq 0\) (quotient)

**Property 4:** \(k \cdot f(x)\) is continuous, where \(k\) is a constant (scalar multiple)

**Property 5:** If \(f\) is continuous at \(a\) and \(g\) is continuous at \(f(a)\), then \(g \circ f\) (composite function) is continuous at \(a\).

---

### Continuity of Standard Functions

**Polynomial Functions:** Every polynomial function \(f(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0\) is continuous everywhere on \(\mathbb{R}\).

**Rational Functions:** A rational function \(\dfrac{p(x)}{q(x)}\) is continuous at all points where \(q(x) \neq 0\).

**Trigonometric Functions:** 
- \(\sin x\) and \(\cos x\) are continuous for all \(x \in \mathbb{R}\)
- \(\tan x\) and \(\sec x\) are continuous except at \(x = (2n+1)\dfrac{\pi}{2}\)
- \(\cot x\) and \(\csc x\) are continuous except at \(x = n\pi\)

**Exponential Functions:** \(e^x\) and \(a^x\) (where \(a > 0\)) are continuous for all \(x \in \mathbb{R}\).

**Logarithmic Functions:** \(\log_e x\) and \(\log_a x\) are continuous for all \(x > 0\).

**Absolute Value Function:** \(|x|\) is continuous for all \(x \in \mathbb{R}\).

---

## PART 2: DIFFERENTIABILITY

### Definition of Differentiability

A function \(f(x)\) is said to be **differentiable** at \(x = a\) if:
$$
\lim_{h \to 0} \frac{f(a+h) - f(a)}{h} \text{ exists and is finite}
$$

This limit, when it exists, is called the **derivative** of \(f\) at \(x = a\), denoted by \(f'(a)\) or \(\dfrac{df}{dx}\bigg|_{x=a}\).

---

### Left Hand and Right Hand Derivatives

**Left Hand Derivative (LHD):**
$$
L f'(a) = \lim_{h \to 0^-} \frac{f(a+h) - f(a)}{h} = \lim_{h \to 0} \frac{f(a-h) - f(a)}{-h}
$$

**Right Hand Derivative (RHD):**
$$
R f'(a) = \lim_{h \to 0^+} \frac{f(a+h) - f(a)}{h}
$$

A function is differentiable at \(x = a\) if and only if **LHD = RHD** at that point.

---

### Relationship Between Continuity and Differentiability

**Theorem 1:** If a function is differentiable at a point, then it is necessarily continuous at that point.
$$
\text{Differentiable at } x = a \implies \text{Continuous at } x = a
$$

**Theorem 2:** The converse is NOT true. A function may be continuous at a point but not differentiable there.

**Example:** \(f(x) = |x|\) is continuous at \(x = 0\) but not differentiable at \(x = 0\).

**Important Conclusion:**
- Differentiability \(\implies\) Continuity ✓
- Continuity \(\implies\) Differentiability ✗
- Not Continuous \(\implies\) Not Differentiable ✓

---

### Standard Derivatives (Formulae)

**Derivatives of Algebraic Functions:**

| Function | Derivative |
|----------|------------|
| \(c\) (constant) | \(0\) |
| \(x^n\) | \(nx^{n-1}\) |
| \(\sqrt{x}\) | \(\dfrac{1}{2\sqrt{x}}\) |
| \(\dfrac{1}{x}\) | \(-\dfrac{1}{x^2}\) |
| \(\dfrac{1}{x^n}\) | \(-\dfrac{n}{x^{n+1}}\) |

**Derivatives of Trigonometric Functions:**

| Function | Derivative |
|----------|------------|
| \(\sin x\) | \(\cos x\) |
| \(\cos x\) | \(-\sin x\) |
| \(\tan x\) | \(\sec^2 x\) |
| \(\cot x\) | \(-\csc^2 x\) |
| \(\sec x\) | \(\sec x \tan x\) |
| \(\csc x\) | \(-\csc x \cot x\) |

**Derivatives of Inverse Trigonometric Functions:**

| Function | Derivative |
|----------|------------|
| \(\sin^{-1} x\) | \(\dfrac{1}{\sqrt{1-x^2}}\) |
| \(\cos^{-1} x\) | \(-\dfrac{1}{\sqrt{1-x^2}}\) |
| \(\tan^{-1} x\) | \(\dfrac{1}{1+x^2}\) |
| \(\cot^{-1} x\) | \(-\dfrac{1}{1+x^2}\) |
| \(\sec^{-1} x\) | \(\dfrac{1}{|x|\sqrt{x^2-1}}\) |
| \(\csc^{-1} x\) | \(-\dfrac{1}{|x|\sqrt{x^2-1}}\) |

**Derivatives of Exponential and Logarithmic Functions:**

| Function | Derivative |
|----------|------------|
| \(e^x\) | \(e^x\) |
| \(a^x\) | \(a^x \ln a\) |
| \(\ln x\) or \(\log_e x\) | \(\dfrac{1}{x}\) |
| \(\log_a x\) | \(\dfrac{1}{x \ln a}\) |

---

## PART 3: RULES OF DIFFERENTIATION

### Basic Rules

**Constant Rule:**
$$
\frac{d}{dx}(c) = 0
$$

**Constant Multiple Rule:**
$$
\frac{d}{dx}[c \cdot f(x)] = c \cdot f'(x)
$$

**Sum/Difference Rule:**
$$
\frac{d}{dx}[f(x) \pm g(x)] = f'(x) \pm g'(x)
$$

---

### Product Rule (Leibniz Rule)

If \(u\) and \(v\) are functions of \(x\), then:
$$
\frac{d}{dx}(uv) = u\frac{dv}{dx} + v\frac{du}{dx}
$$

**Extended Product Rule (for three functions):**
$$
\frac{d}{dx}(uvw) = uv\frac{dw}{dx} + uw\frac{dv}{dx} + vw\frac{du}{dx}
$$

---

### Quotient Rule

If \(u\) and \(v\) are functions of \(x\) and \(v \neq 0\), then:
$$
\frac{d}{dx}\left(\frac{u}{v}\right) = \frac{v\dfrac{du}{dx} - u\dfrac{dv}{dx}}{v^2}
$$

---

### Chain Rule (Function of a Function)

If \(y = f(u)\) and \(u = g(x)\), then:
$$
\frac{dy}{dx} = \frac{dy}{du} \times \frac{du}{dx}
$$

**Extended Chain Rule:**
If \(y = f(u)\), \(u = g(v)\), and \(v = h(x)\), then:
$$
\frac{dy}{dx} = \frac{dy}{du} \times \frac{du}{dv} \times \frac{dv}{dx}
$$

**Useful Results using Chain Rule:**

| Composite Function | Derivative |
|--------------------|------------|
| \(\sin(ax+b)\) | \(a\cos(ax+b)\) |
| \(\cos(ax+b)\) | \(-a\sin(ax+b)\) |
| \(\tan(ax+b)\) | \(a\sec^2(ax+b)\) |
| \(e^{ax+b}\) | \(ae^{ax+b}\) |
| \(\ln(ax+b)\) | \(\dfrac{a}{ax+b}\) |
| \((ax+b)^n\) | \(na(ax+b)^{n-1}\) |
| \(\sqrt{ax+b}\) | \(\dfrac{a}{2\sqrt{ax+b}}\) |
| \([f(x)]^n\) | \(n[f(x)]^{n-1} \cdot f'(x)\) |
| \(e^{f(x)}\) | \(e^{f(x)} \cdot f'(x)\) |
| \(\ln[f(x)]\) | \(\dfrac{f'(x)}{f(x)}\) |

---

## PART 4: IMPLICIT DIFFERENTIATION

When a function is given in implicit form \(F(x, y) = 0\), we differentiate both sides with respect to \(x\), treating \(y\) as a function of \(x\).

**Method:**
1. Differentiate every term with respect to \(x\)
2. When differentiating terms involving \(y\), multiply by \(\dfrac{dy}{dx}\) (chain rule)
3. Solve for \(\dfrac{dy}{dx}\)

**Example:** For \(x^2 + y^2 = a^2\)
$$
2x + 2y\frac{dy}{dx} = 0 \implies \frac{dy}{dx} = -\frac{x}{y}
$$

---

## PART 5: LOGARITHMIC DIFFERENTIATION

This method is used when:
- The function is of the form \(y = [f(x)]^{g(x)}\)
- The function involves products and quotients of many functions

**Method:**
1. Take natural logarithm on both sides: \(\ln y = \ln[f(x)]\)
2. Simplify using logarithmic properties
3. Differentiate both sides with respect to \(x\)
4. Multiply both sides by \(y\) to get \(\dfrac{dy}{dx}\)

**Key Formula:** For \(y = [f(x)]^{g(x)}\)
$$
\frac{dy}{dx} = [f(x)]^{g(x)} \left[ g'(x) \ln f(x) + g(x) \cdot \frac{f'(x)}{f(x)} \right]
$$

**Special Cases:**

For \(y = x^x\):
$$
\frac{dy}{dx} = x^x(1 + \ln x)
$$

For \(y = x^{x^x}\):
$$
\frac{dy}{dx} = x^{x^x} \cdot x^x \left( \frac{1}{x} + \ln x + (\ln x)^2 \right)
$$

---

## PART 6: PARAMETRIC DIFFERENTIATION

When \(x\) and \(y\) are both expressed in terms of a parameter \(t\):
$$
x = f(t), \quad y = g(t)
$$

**First Derivative:**
$$
\frac{dy}{dx} = \frac{dy/dt}{dx/dt} = \frac{g'(t)}{f'(t)}, \quad \text{provided } f'(t) \neq 0
$$

**Second Derivative:**
$$
\frac{d^2y}{dx^2} = \frac{\dfrac{d}{dt}\left(\dfrac{dy}{dx}\right)}{\dfrac{dx}{dt}}
$$

**Standard Parametric Forms:**

For Circle: \(x = a\cos\theta, \; y = a\sin\theta\)
$$
\frac{dy}{dx} = -\cot\theta
$$

For Ellipse: \(x = a\cos\theta, \; y = b\sin\theta\)
$$
\frac{dy}{dx} = -\frac{b}{a}\cot\theta
$$

For Parabola: \(x = at^2, \; y = 2at\)
$$
\frac{dy}{dx} = \frac{1}{t}
$$

---

## PART 7: SECOND ORDER DERIVATIVES

The derivative of the first derivative is called the second order derivative.

**Notation:**
$$
\frac{d^2y}{dx^2} = \frac{d}{dx}\left(\frac{dy}{dx}\right) = f''(x) = y'' = y_2 = D^2y
$$

**Important Results:**

If \(y = e^{ax}\), then \(\dfrac{d^2y}{dx^2} = a^2e^{ax}\)

If \(y = \sin(ax+b)\), then \(\dfrac{d^2y}{dx^2} = -a^2\sin(ax+b)\)

If \(y = \cos(ax+b)\), then \(\dfrac{d^2y}{dx^2} = -a^2\cos(ax+b)\)

If \(y = \ln x\), then \(\dfrac{d^2y}{dx^2} = -\dfrac{1}{x^2}\)

---

## PART 8: MEAN VALUE THEOREMS

### Rolle's Theorem

**Statement:** If a function \(f(x)\) is:
1. Continuous in the closed interval \([a, b]\)
2. Differentiable in the open interval \((a, b)\)
3. \(f(a) = f(b)\)

Then there exists at least one value \(c \in (a, b)\) such that:
$$
f'(c) = 0
$$

**Geometrical Interpretation:** There exists at least one point on the curve where the tangent is parallel to the x-axis (horizontal tangent).

---

### Lagrange's Mean Value Theorem (LMVT)

**Statement:** If a function \(f(x)\) is:
1. Continuous in the closed interval \([a, b]\)
2. Differentiable in the open interval \((a, b)\)

Then there exists at least one value \(c \in (a, b)\) such that:
$$
f'(c) = \frac{f(b) - f(a)}{b - a}
$$

**Geometrical Interpretation:** There exists at least one point on the curve where the tangent is parallel to the chord joining the endpoints \((a, f(a))\) and \((b, f(b))\).

**Note:** Rolle's Theorem is a special case of LMVT when \(f(a) = f(b)\).

---

## PART 9: IMPORTANT SUBSTITUTIONS FOR INVERSE TRIGONOMETRIC FUNCTIONS

| Expression | Substitution | Simplification |
|------------|--------------|----------------|
| \(\sqrt{a^2 - x^2}\) | \(x = a\sin\theta\) | \(a\cos\theta\) |
| \(\sqrt{a^2 + x^2}\) | \(x = a\tan\theta\) | \(a\sec\theta\) |
| \(\sqrt{x^2 - a^2}\) | \(x = a\sec\theta\) | \(a\tan\theta\) |
| \(\sqrt{\dfrac{a-x}{a+x}}\) | \(x = a\cos\theta\) | \(\tan\dfrac{\theta}{2}\) |
| \(\sqrt{\dfrac{a+x}{a-x}}\) | \(x = a\cos\theta\) | \(\cot\dfrac{\theta}{2}\) |

**Standard Results:**

\(\sin^{-1}\left(\dfrac{2x}{1+x^2}\right) = 2\tan^{-1}x\) for \(|x| \leq 1\)

\(\cos^{-1}\left(\dfrac{1-x^2}{1+x^2}\right) = 2\tan^{-1}x\) for \(x \geq 0\)

\(\tan^{-1}\left(\dfrac{2x}{1-x^2}\right) = 2\tan^{-1}x\) for \(|x| < 1\)

\(\sin^{-1}(2x\sqrt{1-x^2}) = 2\sin^{-1}x\) for \(|x| \leq \dfrac{1}{\sqrt{2}}\)

\(\cos^{-1}(2x^2-1) = 2\cos^{-1}x\) for \(0 \leq x \leq 1\)

\(\sin^{-1}(3x - 4x^3) = 3\sin^{-1}x\) for \(|x| \leq \dfrac{1}{2}\)

\(\cos^{-1}(4x^3 - 3x) = 3\cos^{-1}x\) for \(\dfrac{1}{2} \leq x \leq 1\)

---

## PART 10: SUMMARY OF KEY POINTS

**Continuity Checklist:**
- LHL = RHL = f(a)
- Polynomial, exponential, sine, and cosine functions are continuous everywhere
- Rational functions are continuous except where denominator is zero

**Differentiability Checklist:**
- LHD = RHD
- Differentiability implies continuity (not vice versa)
- Sharp corners, cusps, and vertical tangents indicate non-differentiability

**Common Mistakes to Avoid:**
- Forgetting the chain rule when differentiating composite functions
- Not multiplying by \(\dfrac{dy}{dx}\) in implicit differentiation
- Confusing the conditions for Rolle's and LMVT
- Forgetting to check the domain when using inverse trigonometric substitutions

---

These notes cover the complete syllabus for Continuity and Differentiability as per the ISC Class 12 board examination. Practice problems from each section to strengthen your understanding.