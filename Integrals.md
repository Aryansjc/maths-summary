

<think>

The user is asking for detailed notes on Integrals for Class 12 ISC (Indian School Certificate) Board. This is a comprehensive topic that includes indefinite integrals, definite integrals, methods of integration, and their properties. I need to provide thorough notes with definitions, formulas, and properties.

Since this is an educational request for mathematical content, I should:
1. Use proper mathematical notation with \(...\) for inline formulas and $$...$$ for display formulas
2. Write in prose and paragraphs as much as possible (avoiding excessive bullet points)
3. Be comprehensive since this is for board exam preparation

Let me organize this systematically covering all aspects of Integration for Class 12 ISC.

</think>

# Integrals: Complete Notes for Class 12 ISC

---

## Chapter 1: Introduction to Integration

### 1.1 Definition of Integration

Integration is the inverse process of differentiation. If the derivative of a function \(F(x)\) is \(f(x)\), then \(F(x)\) is called the **antiderivative** or **integral** of \(f(x)\).

Mathematically, if \(\frac{d}{dx}[F(x)] = f(x)\), then \(\int f(x)\,dx = F(x) + C\), where \(C\) is the constant of integration.

### 1.2 Types of Integrals

**Indefinite Integral:** An integral without specified limits, representing a family of functions. It always includes an arbitrary constant \(C\).
$$\int f(x)\,dx = F(x) + C$$

**Definite Integral:** An integral with specified upper and lower limits, representing a unique numerical value.
$$\int_{a}^{b} f(x)\,dx = F(b) - F(a)$$

### 1.3 Important Terminology

The function \(f(x)\) being integrated is called the **integrand**. The variable \(x\) is called the **variable of integration**. The symbol \(\int\) is the **integral sign**, and \(dx\) indicates integration with respect to \(x\). The expression \(F(x) + C\) is called the **indefinite integral** or **general integral**.

---

## Chapter 2: Standard Integration Formulas

### 2.1 Basic Integration Formulas

$$\int x^n\,dx = \frac{x^{n+1}}{n+1} + C, \quad n \neq -1$$

$$\int \frac{1}{x}\,dx = \ln|x| + C$$

$$\int e^x\,dx = e^x + C$$

$$\int a^x\,dx = \frac{a^x}{\ln a} + C, \quad a > 0, a \neq 1$$

$$\int \frac{1}{x\ln a}\,dx = \log_a|x| + C$$

### 2.2 Trigonometric Integration Formulas

$$\int \sin x\,dx = -\cos x + C$$

$$\int \cos x\,dx = \sin x + C$$

$$\int \tan x\,dx = \ln|\sec x| + C = -\ln|\cos x| + C$$

$$\int \cot x\,dx = \ln|\sin x| + C$$

$$\int \sec x\,dx = \ln|\sec x + \tan x| + C$$

$$\int \csc x\,dx = \ln|\csc x - \cot x| + C$$

$$\int \sec^2 x\,dx = \tan x + C$$

$$\int \csc^2 x\,dx = -\cot x + C$$

$$\int \sec x \tan x\,dx = \sec x + C$$

$$\int \csc x \cot x\,dx = -\csc x + C$$

### 2.3 Inverse Trigonometric Integration Formulas

$$\int \frac{1}{\sqrt{1-x^2}}\,dx = \sin^{-1}x + C = -\cos^{-1}x + C$$

$$\int \frac{1}{1+x^2}\,dx = \tan^{-1}x + C = -\cot^{-1}x + C$$

$$\int \frac{1}{|x|\sqrt{x^2-1}}\,dx = \sec^{-1}|x| + C = -\csc^{-1}|x| + C$$

### 2.4 Important Standard Forms

$$\int \frac{1}{\sqrt{a^2-x^2}}\,dx = \sin^{-1}\left(\frac{x}{a}\right) + C$$

$$\int \frac{1}{a^2+x^2}\,dx = \frac{1}{a}\tan^{-1}\left(\frac{x}{a}\right) + C$$

$$\int \frac{1}{x^2-a^2}\,dx = \frac{1}{2a}\ln\left|\frac{x-a}{x+a}\right| + C$$

$$\int \frac{1}{a^2-x^2}\,dx = \frac{1}{2a}\ln\left|\frac{a+x}{a-x}\right| + C$$

$$\int \frac{1}{\sqrt{x^2+a^2}}\,dx = \ln\left|x+\sqrt{x^2+a^2}\right| + C$$

$$\int \frac{1}{\sqrt{x^2-a^2}}\,dx = \ln\left|x+\sqrt{x^2-a^2}\right| + C$$

$$\int \sqrt{a^2-x^2}\,dx = \frac{x}{2}\sqrt{a^2-x^2} + \frac{a^2}{2}\sin^{-1}\left(\frac{x}{a}\right) + C$$

$$\int \sqrt{x^2+a^2}\,dx = \frac{x}{2}\sqrt{x^2+a^2} + \frac{a^2}{2}\ln\left|x+\sqrt{x^2+a^2}\right| + C$$

$$\int \sqrt{x^2-a^2}\,dx = \frac{x}{2}\sqrt{x^2-a^2} - \frac{a^2}{2}\ln\left|x+\sqrt{x^2-a^2}\right| + C$$

---

## Chapter 3: Properties of Indefinite Integrals

### 3.1 Fundamental Properties

**Property 1 (Constant Multiple Rule):** The integral of a constant times a function equals the constant times the integral of the function.
$$\int k \cdot f(x)\,dx = k \int f(x)\,dx$$

**Property 2 (Sum Rule):** The integral of a sum of functions equals the sum of their integrals.
$$\int [f(x) + g(x)]\,dx = \int f(x)\,dx + \int g(x)\,dx$$

**Property 3 (Difference Rule):** The integral of a difference of functions equals the difference of their integrals.
$$\int [f(x) - g(x)]\,dx = \int f(x)\,dx - \int g(x)\,dx$$

**Property 4 (Verification Property):** The derivative of an indefinite integral returns the original integrand.
$$\frac{d}{dx}\left[\int f(x)\,dx\right] = f(x)$$

**Property 5 (Integral of Derivative):** The integral of a derivative returns the original function plus a constant.
$$\int f'(x)\,dx = f(x) + C$$

---

## Chapter 4: Methods of Integration

### 4.1 Integration by Substitution

This method is used when the integrand can be expressed as a composite function. If we substitute \(u = g(x)\), then \(du = g'(x)\,dx\), and the integral transforms accordingly.

**General Form:**
$$\int f(g(x)) \cdot g'(x)\,dx = \int f(u)\,du$$

**Important Substitution Formulas:**

$$\int [f(x)]^n \cdot f'(x)\,dx = \frac{[f(x)]^{n+1}}{n+1} + C, \quad n \neq -1$$

$$\int \frac{f'(x)}{f(x)}\,dx = \ln|f(x)| + C$$

$$\int e^{f(x)} \cdot f'(x)\,dx = e^{f(x)} + C$$

### 4.2 Standard Trigonometric Substitutions

For integrals involving \(\sqrt{a^2 - x^2}\), substitute \(x = a\sin\theta\) or \(x = a\cos\theta\).

For integrals involving \(\sqrt{a^2 + x^2}\), substitute \(x = a\tan\theta\).

For integrals involving \(\sqrt{x^2 - a^2}\), substitute \(x = a\sec\theta\).

### 4.3 Integration by Parts

This method is based on the product rule of differentiation and is used for integrating products of two functions.

**Formula:**
$$\int u \cdot v\,dx = u \int v\,dx - \int \left[\frac{du}{dx} \cdot \int v\,dx\right]dx$$

Or equivalently:
$$\int u\,dv = uv - \int v\,du$$

**ILATE Rule for choosing \(u\):** When selecting which function to take as \(u\), follow the priority order ILATE, which stands for Inverse trigonometric, Logarithmic, Algebraic, Trigonometric, and Exponential functions. The function appearing first in this order should be chosen as \(u\).

**Special Integral Formula:**
$$\int e^x[f(x) + f'(x)]\,dx = e^x f(x) + C$$

### 4.4 Integration by Partial Fractions

This method is used for integrating rational functions where the degree of the numerator is less than the degree of the denominator.

**Case 1: Linear Non-Repeated Factors**

For \(\frac{px + q}{(x-a)(x-b)}\), decompose as:
$$\frac{px + q}{(x-a)(x-b)} = \frac{A}{x-a} + \frac{B}{x-b}$$

**Case 2: Linear Repeated Factors**

For \(\frac{px + q}{(x-a)^2}\), decompose as:
$$\frac{px + q}{(x-a)^2} = \frac{A}{x-a} + \frac{B}{(x-a)^2}$$

**Case 3: Quadratic Non-Repeated Factors**

For \(\frac{px^2 + qx + r}{(x-a)(x^2+bx+c)}\) where \(x^2+bx+c\) cannot be factorized, decompose as:
$$\frac{px^2 + qx + r}{(x-a)(x^2+bx+c)} = \frac{A}{x-a} + \frac{Bx+C}{x^2+bx+c}$$

### 4.5 Integration of Special Algebraic Forms

**Type 1:** For integrals of the form \(\int \frac{px+q}{ax^2+bx+c}\,dx\), express the numerator as:
$$px + q = A \cdot \frac{d}{dx}(ax^2+bx+c) + B = A(2ax+b) + B$$

Then split and integrate each part separately.

**Type 2:** For integrals of the form \(\int \frac{px+q}{\sqrt{ax^2+bx+c}}\,dx\), use the same approach as Type 1.

**Type 3:** For integrals of the form \(\int \frac{1}{ax^2+bx+c}\,dx\), complete the square in the denominator and reduce to standard form.

**Type 4:** For integrals of the form \(\int \frac{1}{\sqrt{ax^2+bx+c}}\,dx\), complete the square and use appropriate standard formulas.

---

## Chapter 5: Definite Integrals

### 5.1 Definition

The definite integral of \(f(x)\) from \(a\) to \(b\) is defined as:
$$\int_{a}^{b} f(x)\,dx = [F(x)]_{a}^{b} = F(b) - F(a)$$

where \(F(x)\) is the antiderivative of \(f(x)\), \(a\) is called the **lower limit**, and \(b\) is called the **upper limit** of integration.

### 5.2 Definite Integral as Limit of Sum

The definite integral can be expressed as the limit of a Riemann sum:
$$\int_{a}^{b} f(x)\,dx = \lim_{n \to \infty} h \sum_{r=1}^{n} f(a + rh)$$

where \(h = \frac{b-a}{n}\) and \(nh = b - a\).

**Alternative Form:**
$$\int_{a}^{b} f(x)\,dx = \lim_{n \to \infty} h \sum_{r=0}^{n-1} f(a + rh)$$

**Useful Summation Formulas for Limit of Sum:**

The sum of first \(n\) natural numbers is \(\sum_{r=1}^{n} r = \frac{n(n+1)}{2}\).

The sum of squares of first \(n\) natural numbers is \(\sum_{r=1}^{n} r^2 = \frac{n(n+1)(2n+1)}{6}\).

The sum of cubes of first \(n\) natural numbers is \(\sum_{r=1}^{n} r^3 = \left[\frac{n(n+1)}{2}\right]^2\).

The sum of a geometric series is \(\sum_{r=0}^{n-1} a^r = \frac{a^n - 1}{a - 1}\) for \(a \neq 1\).

---

## Chapter 6: Properties of Definite Integrals

### Property 1: Change of Variable
$$\int_{a}^{b} f(x)\,dx = \int_{a}^{b} f(t)\,dt$$

The value of a definite integral is independent of the variable of integration.

### Property 2: Sign Change on Interchanging Limits
$$\int_{a}^{b} f(x)\,dx = -\int_{b}^{a} f(x)\,dx$$

Interchanging the limits of integration changes the sign of the integral.

### Property 3: Splitting Property
$$\int_{a}^{b} f(x)\,dx = \int_{a}^{c} f(x)\,dx + \int_{c}^{b} f(x)\,dx$$

This property holds for any value of \(c\) (whether inside or outside the interval \([a,b]\)).

### Property 4: Substitution Property (King Property)
$$\int_{a}^{b} f(x)\,dx = \int_{a}^{b} f(a+b-x)\,dx$$

This is extremely useful for simplifying integrals where the sum of limits appears in the integrand.

### Property 5: Special Case of Property 4
$$\int_{0}^{a} f(x)\,dx = \int_{0}^{a} f(a-x)\,dx$$

### Property 6: Symmetric Interval Property
$$\int_{0}^{2a} f(x)\,dx = \int_{0}^{a} f(x)\,dx + \int_{0}^{a} f(2a-x)\,dx$$

**Corollary 6a:** If \(f(2a-x) = f(x)\), then:
$$\int_{0}^{2a} f(x)\,dx = 2\int_{0}^{a} f(x)\,dx$$

**Corollary 6b:** If \(f(2a-x) = -f(x)\), then:
$$\int_{0}^{2a} f(x)\,dx = 0$$

### Property 7: Even and Odd Functions

**For even functions** where \(f(-x) = f(x)\):
$$\int_{-a}^{a} f(x)\,dx = 2\int_{0}^{a} f(x)\,dx$$

**For odd functions** where \(f(-x) = -f(x)\):
$$\int_{-a}^{a} f(x)\,dx = 0$$

### Property 8: Periodic Function Property

If \(f(x)\) is a periodic function with period \(T\), meaning \(f(x+T) = f(x)\), then:

$$\int_{0}^{nT} f(x)\,dx = n\int_{0}^{T} f(x)\,dx$$

$$\int_{a}^{a+T} f(x)\,dx = \int_{0}^{T} f(x)\,dx$$

$$\int_{a}^{a+nT} f(x)\,dx = n\int_{0}^{T} f(x)\,dx$$

### Property 9: Modulus Property
$$\left|\int_{a}^{b} f(x)\,dx\right| \leq \int_{a}^{b} |f(x)|\,dx$$

---

## Chapter 7: Important Definite Integral Results

### 7.1 Walli's Formula (Reduction Formulas)

**For sine and cosine powers:**

$$\int_{0}^{\frac{\pi}{2}} \sin^n x\,dx = \int_{0}^{\frac{\pi}{2}} \cos^n x\,dx$$

When \(n\) is even:
$$= \frac{(n-1)(n-3)(n-5)\cdots 3 \cdot 1}{n(n-2)(n-4)\cdots 4 \cdot 2} \cdot \frac{\pi}{2}$$

When \(n\) is odd:
$$= \frac{(n-1)(n-3)(n-5)\cdots 4 \cdot 2}{n(n-2)(n-4)\cdots 5 \cdot 3}$$

### 7.2 Important Standard Results

$$\int_{0}^{\frac{\pi}{2}} \log(\sin x)\,dx = \int_{0}^{\frac{\pi}{2}} \log(\cos x)\,dx = -\frac{\pi}{2}\log 2$$

$$\int_{0}^{\frac{\pi}{2}} \frac{\sin^n x}{\sin^n x + \cos^n x}\,dx = \int_{0}^{\frac{\pi}{2}} \frac{\cos^n x}{\sin^n x + \cos^n x}\,dx = \frac{\pi}{4}$$

$$\int_{0}^{\pi} x f(\sin x)\,dx = \frac{\pi}{2}\int_{0}^{\pi} f(\sin x)\,dx$$

---

## Chapter 8: Application of Integrals – Area Under Curves

### 8.1 Area Under a Single Curve

**Area between curve and x-axis:**

The area bounded by the curve \(y = f(x)\), the x-axis, and the ordinates \(x = a\) and \(x = b\) (where \(f(x) \geq 0\)) is:
$$A = \int_{a}^{b} y\,dx = \int_{a}^{b} f(x)\,dx$$

If the curve lies below the x-axis (\(f(x) \leq 0\)), the area is:
$$A = \left|\int_{a}^{b} f(x)\,dx\right| = -\int_{a}^{b} f(x)\,dx$$

**Area between curve and y-axis:**

The area bounded by the curve \(x = g(y)\), the y-axis, and the lines \(y = c\) and \(y = d\) is:
$$A = \int_{c}^{d} x\,dy = \int_{c}^{d} g(y)\,dy$$

### 8.2 Area Between Two Curves

The area bounded by two curves \(y = f(x)\) and \(y = g(x)\) between \(x = a\) and \(x = b\), where \(f(x) \geq g(x)\) in this interval, is:
$$A = \int_{a}^{b} [f(x) - g(x)]\,dx$$

If the curves intersect within the interval, split the integral at the point(s) of intersection.

### 8.3 Standard Area Formulas

**Area of circle:** The area of a circle \(x^2 + y^2 = a^2\) is \(\pi a^2\).

**Area of ellipse:** The area of an ellipse \(\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1\) is \(\pi ab\).

**Area under parabola:** The area bounded by the parabola \(y^2 = 4ax\), the x-axis, and the latus rectum is \(\frac{8a^2}{3}\).

---

## Chapter 9: Quick Revision Formulas

### Trigonometric Identities for Integration

$$\sin^2 x = \frac{1 - \cos 2x}{2}$$

$$\cos^2 x = \frac{1 + \cos 2x}{2}$$

$$\sin 3x = 3\sin x - 4\sin^3 x \implies \sin^3 x = \frac{3\sin x - \sin 3x}{4}$$

$$\cos 3x = 4\cos^3 x - 3\cos x \implies \cos^3 x = \frac{3\cos x + \cos 3x}{4}$$

$$2\sin A \cos B = \sin(A+B) + \sin(A-B)$$

$$2\cos A \sin B = \sin(A+B) - \sin(A-B)$$

$$2\cos A \cos B = \cos(A+B) + \cos(A-B)$$

$$2\sin A \sin B = \cos(A-B) - \cos(A+B)$$

---

## Chapter 10: Common Mistakes to Avoid

When performing integration, always remember to add the constant of integration \(C\) for indefinite integrals. When using substitution, ensure you change both the integrand and the differential completely. When applying integration by parts, choose the correct function as \(u\) using the ILATE rule. For definite integrals using substitution, either change the limits according to the new variable or convert back to the original variable before applying limits. When finding areas, always consider whether the curve lies above or below the axis and use the absolute value appropriately. When using partial fractions, ensure the degree of the numerator is less than the degree of the denominator; if not, perform polynomial division first.

---

These notes comprehensively cover the entire Integration syllabus for ISC Class 12 Board examinations. Practice problems from each section to master the concepts and formulas.