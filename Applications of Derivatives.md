

<think>

The user is asking for detailed notes on Applications of Derivatives for Class 12 ISC Board. This is a comprehensive topic that covers several important areas. Let me create thorough notes covering all the key concepts, definitions, formulas, and properties.

The main topics under Applications of Derivatives for ISC Class 12 include:
1. Rate of Change of Quantities
2. Increasing and Decreasing Functions
3. Tangents and Normals
4. Approximations
5. Maxima and Minima
6. Mean Value Theorems (Rolle's Theorem, Lagrange's Mean Value Theorem)

I'll organize this in a clear, structured format with all definitions, formulas, and properties as requested. Since this is educational/technical content, I can use some formatting but should write in prose style where explanations are needed.

</think>

# Applications of Derivatives - Class 12 ISC Board

## Complete Notes with Definitions, Formulas & Properties

---

## 1. RATE OF CHANGE OF QUANTITIES

### Definition

The derivative \(\frac{dy}{dx}\) represents the rate of change of \(y\) with respect to \(x\). If a quantity \(y\) depends on another quantity \(x\) such that \(y = f(x)\), then \(\frac{dy}{dx}\) or \(f'(x)\) represents the rate of change of \(y\) with respect to \(x\) at the instant \(x\).

### Key Formulas

**Rate of Change:**
$$\text{Rate of change of } y \text{ w.r.t. } x = \frac{dy}{dx}$$

**Rate of Change at a Point:**
$$\left(\frac{dy}{dx}\right)_{x=a} = f'(a)$$

**Related Rates (Chain Rule):**
If both \(x\) and \(y\) are functions of time \(t\), then:
$$\frac{dy}{dx} = \frac{dy/dt}{dx/dt}, \text{ provided } \frac{dx}{dt} \neq 0$$

### Important Properties

The rate of change can be positive, negative, or zero. A positive value indicates that \(y\) increases as \(x\) increases, a negative value indicates that \(y\) decreases as \(x\) increases, and zero indicates that \(y\) is momentarily constant.

### Common Applications

**For a circle with radius \(r\):**
$$\text{Area: } A = \pi r^2 \Rightarrow \frac{dA}{dr} = 2\pi r$$
$$\text{Circumference: } C = 2\pi r \Rightarrow \frac{dC}{dr} = 2\pi$$

**For a sphere with radius \(r\):**
$$\text{Volume: } V = \frac{4}{3}\pi r^3 \Rightarrow \frac{dV}{dr} = 4\pi r^2$$
$$\text{Surface Area: } S = 4\pi r^2 \Rightarrow \frac{dS}{dr} = 8\pi r$$

**For a cylinder with radius \(r\) and height \(h\):**
$$V = \pi r^2 h$$
$$S = 2\pi r h + 2\pi r^2 \text{ (total surface area)}$$

**For a cone with radius \(r\), height \(h\), and slant height \(l\):**
$$V = \frac{1}{3}\pi r^2 h$$
$$\text{Curved Surface Area} = \pi r l$$

---

## 2. INCREASING AND DECREASING FUNCTIONS

### Definitions

**Increasing Function:** A function \(f(x)\) is said to be increasing on an interval \((a, b)\) if for all \(x_1, x_2 \in (a, b)\):
$$x_1 < x_2 \Rightarrow f(x_1) \leq f(x_2)$$

**Strictly Increasing Function:** A function \(f(x)\) is strictly increasing on \((a, b)\) if:
$$x_1 < x_2 \Rightarrow f(x_1) < f(x_2)$$

**Decreasing Function:** A function \(f(x)\) is said to be decreasing on an interval \((a, b)\) if for all \(x_1, x_2 \in (a, b)\):
$$x_1 < x_2 \Rightarrow f(x_1) \geq f(x_2)$$

**Strictly Decreasing Function:** A function \(f(x)\) is strictly decreasing on \((a, b)\) if:
$$x_1 < x_2 \Rightarrow f(x_1) > f(x_2)$$

**Monotonic Function:** A function is monotonic on an interval if it is either entirely increasing or entirely decreasing on that interval.

### Conditions Using Derivatives

Let \(f\) be continuous on \([a, b]\) and differentiable on \((a, b)\). Then:

$$f'(x) > 0 \text{ for all } x \in (a, b) \Rightarrow f \text{ is strictly increasing on } [a, b]$$

$$f'(x) < 0 \text{ for all } x \in (a, b) \Rightarrow f \text{ is strictly decreasing on } [a, b]$$

$$f'(x) = 0 \text{ for all } x \in (a, b) \Rightarrow f \text{ is constant on } [a, b]$$

### Properties

A function can be increasing in one interval and decreasing in another. The points where the nature changes from increasing to decreasing or vice versa are called critical points or turning points.

If \(f'(x) \geq 0\) for all \(x\) in an interval with \(f'(x) = 0\) only at isolated points, then \(f\) is still strictly increasing.

### Steps to Find Intervals of Increase/Decrease

First, find \(f'(x)\). Second, solve \(f'(x) = 0\) to get critical points. Third, divide the domain into intervals using critical points. Fourth, check the sign of \(f'(x)\) in each interval. Finally, conclude based on the sign of the derivative.

---

## 3. TANGENTS AND NORMALS

### Definitions

**Tangent:** The tangent to a curve \(y = f(x)\) at a point \(P(x_1, y_1)\) is the straight line that touches the curve at that point and has the same slope as the curve at that point.

**Normal:** The normal to a curve at a point is the straight line perpendicular to the tangent at that point.

### Key Formulas

**Slope of Tangent:**
$$m_T = \left(\frac{dy}{dx}\right)_{(x_1, y_1)} = f'(x_1)$$

**Slope of Normal:**
$$m_N = -\frac{1}{m_T} = -\frac{1}{f'(x_1)}, \text{ provided } f'(x_1) \neq 0$$

**Equation of Tangent at \((x_1, y_1)\):**
$$y - y_1 = f'(x_1)(x - x_1)$$

**Equation of Normal at \((x_1, y_1)\):**
$$y - y_1 = -\frac{1}{f'(x_1)}(x - x_1)$$

### Special Cases

**Horizontal Tangent:** When \(f'(x_1) = 0\), the tangent is parallel to the x-axis, and the equation becomes \(y = y_1\). The normal in this case is vertical with equation \(x = x_1\).

**Vertical Tangent:** When \(f'(x_1) \to \infty\) or is undefined, the tangent is parallel to the y-axis with equation \(x = x_1\). The normal is horizontal with equation \(y = y_1\).

### Length Formulas

**Length of Tangent:**
$$\text{Length of Tangent} = \frac{|y_1|\sqrt{1 + [f'(x_1)]^2}}{|f'(x_1)|}$$

**Length of Normal:**
$$\text{Length of Normal} = |y_1|\sqrt{1 + [f'(x_1)]^2}$$

**Length of Sub-tangent:**
$$\text{Sub-tangent} = \left|\frac{y_1}{f'(x_1)}\right|$$

**Length of Sub-normal:**
$$\text{Sub-normal} = |y_1 \cdot f'(x_1)|$$

### Angle of Intersection of Two Curves

If two curves \(y = f(x)\) and \(y = g(x)\) intersect at a point \(P\), and \(m_1 = f'(x)\) and \(m_2 = g'(x)\) are their slopes at \(P\), then the angle \(\theta\) between them is:
$$\tan\theta = \left|\frac{m_1 - m_2}{1 + m_1 m_2}\right|$$

**Orthogonal Curves:** Two curves are orthogonal (intersect at right angles) if:
$$m_1 \times m_2 = -1$$

**Touching Curves:** Two curves touch each other if:
$$m_1 = m_2$$

---

## 4. APPROXIMATIONS (DIFFERENTIALS)

### Definition

If \(y = f(x)\) and \(\Delta x\) is a small increment in \(x\), then the corresponding increment in \(y\) is:
$$\Delta y = f(x + \Delta x) - f(x)$$

The differential of \(y\), denoted \(dy\), is defined as:
$$dy = f'(x) \cdot dx$$

where \(dx = \Delta x\)

### Key Formulas

**Approximate Change:**
$$\Delta y \approx dy = f'(x) \cdot \Delta x$$

**Approximate Value:**
$$f(x + \Delta x) \approx f(x) + f'(x) \cdot \Delta x$$

**Relative Error:**
$$\text{Relative Error in } y = \frac{\Delta y}{y} \approx \frac{dy}{y}$$

**Percentage Error:**
$$\text{Percentage Error in } y = \frac{\Delta y}{y} \times 100\% \approx \frac{dy}{y} \times 100\%$$

### Common Approximation Formulas (for small \(x\))

$$(1 + x)^n \approx 1 + nx$$
$$\sqrt{1 + x} \approx 1 + \frac{x}{2}$$
$$\sqrt[n]{1 + x} \approx 1 + \frac{x}{n}$$

### Error Propagation Formulas

For \(y = x^n\):
$$\frac{dy}{y} = n \cdot \frac{dx}{x}$$

For \(y = x_1 \cdot x_2\):
$$\frac{dy}{y} = \frac{dx_1}{x_1} + \frac{dx_2}{x_2}$$

For \(y = \frac{x_1}{x_2}\):
$$\frac{dy}{y} = \frac{dx_1}{x_1} - \frac{dx_2}{x_2}$$

---

## 5. MAXIMA AND MINIMA

### Definitions

**Local Maximum:** A function \(f(x)\) has a local maximum at \(x = c\) if \(f(c) \geq f(x)\) for all \(x\) in some neighborhood of \(c\).

**Local Minimum:** A function \(f(x)\) has a local minimum at \(x = c\) if \(f(c) \leq f(x)\) for all \(x\) in some neighborhood of \(c\).

**Absolute (Global) Maximum:** The greatest value of \(f(x)\) in its entire domain.

**Absolute (Global) Minimum:** The least value of \(f(x)\) in its entire domain.

**Extreme Value:** Either a maximum or minimum value.

**Critical Point:** A point \(c\) in the domain of \(f\) where either \(f'(c) = 0\) or \(f'(c)\) does not exist.

**Stationary Point:** A point where \(f'(x) = 0\).

**Point of Inflection:** A point where the curve changes its concavity. At this point, \(f''(x) = 0\) or does not exist, and \(f''(x)\) changes sign.

### First Derivative Test

Let \(f\) be continuous at a critical point \(c\).

If \(f'(x)\) changes from positive to negative as \(x\) increases through \(c\), then \(c\) is a point of local maximum.

If \(f'(x)\) changes from negative to positive as \(x\) increases through \(c\), then \(c\) is a point of local minimum.

If \(f'(x)\) does not change sign as \(x\) increases through \(c\), then \(c\) is a point of inflection.

### Second Derivative Test

Let \(f\) be a function defined on an interval \(I\) and \(c \in I\). Let \(f\) be twice differentiable at \(c\).

If \(f'(c) = 0\) and \(f''(c) < 0\), then \(x = c\) is a point of local maximum, and the local maximum value is \(f(c)\).

If \(f'(c) = 0\) and \(f''(c) > 0\), then \(x = c\) is a point of local minimum, and the local minimum value is \(f(c)\).

If \(f'(c) = 0\) and \(f''(c) = 0\), then the test fails. Use the first derivative test or higher-order derivatives.

### Higher Order Derivative Test

If \(f'(c) = f''(c) = f'''(c) = \ldots = f^{(n-1)}(c) = 0\) and \(f^{(n)}(c) \neq 0\), then:

If \(n\) is even and \(f^{(n)}(c) < 0\), then \(x = c\) is a local maximum.

If \(n\) is even and \(f^{(n)}(c) > 0\), then \(x = c\) is a local minimum.

If \(n\) is odd, then \(x = c\) is a point of inflection.

### Finding Absolute Maximum and Minimum on \([a, b]\)

First, find all critical points of \(f\) in \((a, b)\). Second, evaluate \(f\) at all critical points and at the endpoints \(a\) and \(b\). Third, the largest value is the absolute maximum, and the smallest value is the absolute minimum.

### Concavity

**Concave Upward:** \(f''(x) > 0\) (curve opens upward, holds water)

**Concave Downward:** \(f''(x) < 0\) (curve opens downward, spills water)

### Properties of Maxima and Minima

Between two local maxima, there must be at least one local minimum, and vice versa.

If a continuous function has only one critical point and it is a local maximum (or minimum), then it is also the absolute maximum (or minimum).

A polynomial of degree \(n\) can have at most \((n-1)\) critical points.

---

## 6. MEAN VALUE THEOREMS

### Rolle's Theorem

**Statement:** If a function \(f\) is continuous on the closed interval \([a, b]\), differentiable on the open interval \((a, b)\), and \(f(a) = f(b)\), then there exists at least one point \(c \in (a, b)\) such that:
$$f'(c) = 0$$

**Geometric Interpretation:** There exists at least one point on the curve where the tangent is parallel to the x-axis (horizontal tangent).

**Conditions:**
The function must be continuous on \([a, b]\), differentiable on \((a, b)\), and the function values at the endpoints must be equal, that is \(f(a) = f(b)\).

### Lagrange's Mean Value Theorem (LMVT)

**Statement:** If a function \(f\) is continuous on the closed interval \([a, b]\) and differentiable on the open interval \((a, b)\), then there exists at least one point \(c \in (a, b)\) such that:
$$f'(c) = \frac{f(b) - f(a)}{b - a}$$

**Geometric Interpretation:** There exists at least one point on the curve where the tangent is parallel to the chord joining the points \((a, f(a))\) and \((b, f(b))\).

**Another Form:**
$$f(b) = f(a) + (b - a) \cdot f'(c)$$

for some \(c \in (a, b)\)

**Note:** Rolle's Theorem is a special case of LMVT when \(f(a) = f(b)\).

### Important Results from Mean Value Theorems

If \(f'(x) = 0\) for all \(x\) in an interval \((a, b)\), then \(f\) is constant on \((a, b)\).

If \(f'(x) = g'(x)\) for all \(x\) in \((a, b)\), then \(f(x) = g(x) + c\) for some constant \(c\).

---

## 7. IMPORTANT OPTIMIZATION PROBLEMS FORMULAS

### Geometric Formulas for Optimization

**Rectangle:** For a rectangle with perimeter \(P\), the maximum area is achieved when it is a square with side \(\frac{P}{4}\), giving maximum area \(= \frac{P^2}{16}\).

**Rectangle inscribed in a circle:** For maximum area, the rectangle is a square.

**Cylinder inscribed in a sphere of radius \(R\):** For maximum volume, \(h = \frac{2R}{\sqrt{3}}\) and \(r = R\sqrt{\frac{2}{3}}\).

**Cone inscribed in a sphere of radius \(R\):** For maximum volume, \(h = \frac{4R}{3}\).

**Open box from a square sheet:** When cutting squares of side \(x\) from corners of a square sheet of side \(a\), maximum volume occurs when \(x = \frac{a}{6}\).

---

## 8. SUMMARY OF IMPORTANT FORMULAS

| Concept | Formula |
|---------|---------|
| Rate of change | \(\frac{dy}{dx} = f'(x)\) |
| Slope of tangent | \(m = f'(x_1)\) |
| Slope of normal | \(m = -\frac{1}{f'(x_1)}\) |
| Equation of tangent | \(y - y_1 = f'(x_1)(x - x_1)\) |
| Equation of normal | \(y - y_1 = -\frac{1}{f'(x_1)}(x - x_1)\) |
| Approximation | \(f(x + \Delta x) \approx f(x) + f'(x)\Delta x\) |
| LMVT | \(f'(c) = \frac{f(b) - f(a)}{b - a}\) |
| Angle between curves | \(\tan\theta = \left\|\frac{m_1 - m_2}{1 + m_1 m_2}\right\|\) |

---

## 9. TIPS FOR ISC BOARD EXAMINATION

Always verify that the conditions for theorems (like Rolle's or LMVT) are satisfied before applying them. In optimization problems, check endpoints and confirm whether the critical point gives maximum or minimum using the second derivative test. For rate of change problems, clearly identify the variables and their relationships before differentiating. When finding intervals of increase or decrease, use a sign chart for the first derivative. In tangent and normal problems, always find the point of contact if not given. Remember to write proper units in rate of change problems.

---

These notes cover the complete syllabus for Applications of Derivatives as per the ISC Class 12 Board requirements. Practice problems from each section to master the concepts!