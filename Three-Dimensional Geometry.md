

<think>

The user is asking for detailed notes on Three-Dimensional Geometry for Class 12 ISC board. This is a comprehensive topic that includes direction cosines, direction ratios, equations of lines and planes, angles between lines and planes, distance formulas, etc.

I need to provide comprehensive notes with all definitions, formulas, and properties. Since this is educational content and the user is asking for detailed notes, I should provide thorough coverage with proper mathematical formatting.

Let me organize this systematically:

1. Introduction to 3D Coordinate System
2. Direction Cosines and Direction Ratios
3. Straight Line in 3D
4. Plane in 3D
5. Angle between various elements
6. Distance formulas
7. Coplanarity
8. Skew lines and shortest distance

I'll use proper LaTeX formatting as specified - \(...\) for inline and $$...$$ for display formulas.

</think>

# Three-Dimensional Geometry
## Complete Notes for Class 12 ISC Board

---

# 1. COORDINATE SYSTEM IN THREE DIMENSIONS

## 1.1 The Three-Dimensional Coordinate System

In three-dimensional geometry, we use three mutually perpendicular axes: the x-axis, y-axis, and z-axis. These axes intersect at a point called the **origin (O)**. Any point P in space is represented by an ordered triplet \((x, y, z)\).

## 1.2 Octants

The three coordinate planes (XY-plane, YZ-plane, and XZ-plane) divide space into **eight regions** called octants.

| Octant | x | y | z |
|--------|---|---|---|
| I | + | + | + |
| II | − | + | + |
| III | − | − | + |
| IV | + | − | + |
| V | + | + | − |
| VI | − | + | − |
| VII | − | − | − |
| VIII | + | − | − |

## 1.3 Distance Formula

The distance between two points \(P(x_1, y_1, z_1)\) and \(Q(x_2, y_2, z_2)\) is:

$$
PQ = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}
$$

The distance of point \(P(x, y, z)\) from origin:

$$
OP = \sqrt{x^2 + y^2 + z^2}
$$

## 1.4 Section Formula

**Internal Division:** If point P divides the line joining \(A(x_1, y_1, z_1)\) and \(B(x_2, y_2, z_2)\) internally in ratio \(m:n\), then:

$$
P = \left(\frac{mx_2 + nx_1}{m+n}, \frac{my_2 + ny_1}{m+n}, \frac{mz_2 + nz_1}{m+n}\right)
$$

**External Division:** If P divides AB externally in ratio \(m:n\):

$$
P = \left(\frac{mx_2 - nx_1}{m-n}, \frac{my_2 - ny_1}{m-n}, \frac{mz_2 - nz_1}{m-n}\right)
$$

**Mid-Point Formula:** The midpoint of AB is:

$$
M = \left(\frac{x_1+x_2}{2}, \frac{y_1+y_2}{2}, \frac{z_1+z_2}{2}\right)
$$

## 1.5 Centroid of a Triangle

For a triangle with vertices \(A(x_1, y_1, z_1)\), \(B(x_2, y_2, z_2)\), and \(C(x_3, y_3, z_3)\):

$$
G = \left(\frac{x_1+x_2+x_3}{3}, \frac{y_1+y_2+y_3}{3}, \frac{z_1+z_2+z_3}{3}\right)
$$

---

# 2. DIRECTION COSINES AND DIRECTION RATIOS

## 2.1 Direction Cosines (DC's)

**Definition:** If a directed line OP makes angles \(\alpha\), \(\beta\), and \(\gamma\) with the positive directions of x-axis, y-axis, and z-axis respectively, then \(\cos\alpha\), \(\cos\beta\), and \(\cos\gamma\) are called the **direction cosines** of the line.

They are denoted as:
$$
l = \cos\alpha, \quad m = \cos\beta, \quad n = \cos\gamma
$$

### Fundamental Relation of Direction Cosines:

$$
\boxed{l^2 + m^2 + n^2 = 1}
$$

Or equivalently:
$$
\cos^2\alpha + \cos^2\beta + \cos^2\gamma = 1
$$

## 2.2 Direction Ratios (DR's)

**Definition:** Any three numbers \(a, b, c\) proportional to the direction cosines \(l, m, n\) are called **direction ratios** of the line.

If \(a, b, c\) are direction ratios, then:
$$
\frac{l}{a} = \frac{m}{b} = \frac{n}{c}
$$

### Converting DR's to DC's:

$$
l = \frac{a}{\sqrt{a^2+b^2+c^2}}, \quad m = \frac{b}{\sqrt{a^2+b^2+c^2}}, \quad n = \frac{c}{\sqrt{a^2+b^2+c^2}}
$$

Or more compactly:
$$
l = \frac{\pm a}{\sqrt{a^2+b^2+c^2}}, \quad m = \frac{\pm b}{\sqrt{a^2+b^2+c^2}}, \quad n = \frac{\pm c}{\sqrt{a^2+b^2+c^2}}
$$

**Note:** Direction cosines are unique (except for sign), but direction ratios are not unique.

## 2.3 Direction Ratios of a Line Joining Two Points

The direction ratios of a line joining points \(P(x_1, y_1, z_1)\) and \(Q(x_2, y_2, z_2)\) are:

$$
\boxed{(x_2-x_1), (y_2-y_1), (z_2-z_1)}
$$

The direction cosines are:
$$
l = \frac{x_2-x_1}{|PQ|}, \quad m = \frac{y_2-y_1}{|PQ|}, \quad n = \frac{z_2-z_1}{|PQ|}
$$

where \(|PQ| = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}\)

## 2.4 Important Properties

**Property 1:** If \(l, m, n\) are DC's of a line, then \(-l, -m, -n\) are also DC's of the same line (opposite direction).

**Property 2:** A line has infinitely many sets of direction ratios but only two sets of direction cosines.

**Property 3:** DC's of coordinate axes:
- x-axis: \((1, 0, 0)\)
- y-axis: \((0, 1, 0)\)
- z-axis: \((0, 0, 1)\)

---

# 3. STRAIGHT LINE IN THREE DIMENSIONS

## 3.1 Equation of a Line Through a Given Point and Parallel to a Given Vector

### Vector Form:

If a line passes through point A with position vector \(\vec{a}\) and is parallel to vector \(\vec{b}\), then:

$$
\boxed{\vec{r} = \vec{a} + \lambda\vec{b}}
$$

where \(\lambda\) is a scalar parameter.

### Cartesian Form (Symmetric Form):

If the line passes through \((x_1, y_1, z_1)\) and has direction ratios \(a, b, c\):

$$
\boxed{\frac{x-x_1}{a} = \frac{y-y_1}{b} = \frac{z-z_1}{c}}
$$

This is also called the **symmetric form** or **canonical form**.

## 3.2 Equation of a Line Through Two Given Points

### Vector Form:

If a line passes through two points with position vectors \(\vec{a}\) and \(\vec{b}\):

$$
\boxed{\vec{r} = \vec{a} + \lambda(\vec{b} - \vec{a})}
$$

### Cartesian Form:

If the line passes through \(A(x_1, y_1, z_1)\) and \(B(x_2, y_2, z_2)\):

$$
\boxed{\frac{x-x_1}{x_2-x_1} = \frac{y-y_1}{y_2-y_1} = \frac{z-z_1}{z_2-z_1}}
$$

## 3.3 Parametric Equations of a Line

From \(\frac{x-x_1}{a} = \frac{y-y_1}{b} = \frac{z-z_1}{c} = t\) (parameter), we get:

$$
x = x_1 + at, \quad y = y_1 + bt, \quad z = z_1 + ct
$$

## 3.4 Special Cases in Symmetric Form

If any direction ratio is zero, say \(a = 0\):
$$
\frac{x-x_1}{0} = \frac{y-y_1}{b} = \frac{z-z_1}{c}
$$

This means \(x = x_1\) (line is parallel to YZ-plane).

---

# 4. ANGLE BETWEEN TWO LINES

## 4.1 Using Direction Cosines

If two lines have direction cosines \((l_1, m_1, n_1)\) and \((l_2, m_2, n_2)\), the angle \(\theta\) between them is:

$$
\boxed{\cos\theta = l_1l_2 + m_1m_2 + n_1n_2}
$$

## 4.2 Using Direction Ratios

If two lines have direction ratios \((a_1, b_1, c_1)\) and \((a_2, b_2, c_2)\):

$$
\boxed{\cos\theta = \frac{a_1a_2 + b_1b_2 + c_1c_2}{\sqrt{a_1^2+b_1^2+c_1^2} \cdot \sqrt{a_2^2+b_2^2+c_2^2}}}
$$

## 4.3 Using Vector Form

If lines are parallel to vectors \(\vec{b_1}\) and \(\vec{b_2}\):

$$
\cos\theta = \frac{|\vec{b_1} \cdot \vec{b_2}|}{|\vec{b_1}||\vec{b_2}|}
$$

## 4.4 Conditions for Parallel and Perpendicular Lines

### Parallel Lines:

$$
\boxed{\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}}
$$

Or in vector form: \(\vec{b_1} = \lambda\vec{b_2}\) (vectors are collinear)

### Perpendicular Lines:

$$
\boxed{a_1a_2 + b_1b_2 + c_1c_2 = 0}
$$

Or equivalently: \(l_1l_2 + m_1m_2 + n_1n_2 = 0\)

Or in vector form: \(\vec{b_1} \cdot \vec{b_2} = 0\)

---

# 5. THE PLANE

## 5.1 Definition

A **plane** is a surface such that if any two points are taken on it, the line segment joining them lies completely on the surface.

## 5.2 General Equation of a Plane

The general equation of a plane is:

$$
\boxed{ax + by + cz + d = 0}
$$

where \(a, b, c\) are not all zero simultaneously.

**Important:** \((a, b, c)\) are the direction ratios of the **normal** to the plane.

## 5.3 Different Forms of Equation of a Plane

### (i) Normal Form (Vector):

$$
\boxed{\vec{r} \cdot \hat{n} = d}
$$

where \(\hat{n}\) is the unit normal vector and \(d\) is the perpendicular distance from origin.

### (ii) Normal Form (Cartesian):

$$
\boxed{lx + my + nz = p}
$$

where \((l, m, n)\) are direction cosines of normal and \(p\) is perpendicular distance from origin.

### (iii) Point-Normal Form:

**Vector Form:** Plane through point with position vector \(\vec{a}\) and normal \(\vec{n}\):

$$
\boxed{(\vec{r} - \vec{a}) \cdot \vec{n} = 0}
$$

**Cartesian Form:** Plane through \((x_1, y_1, z_1)\) with normal having DR's \((a, b, c)\):

$$
\boxed{a(x-x_1) + b(y-y_1) + c(z-z_1) = 0}
$$

### (iv) Intercept Form:

Plane making intercepts \(a, b, c\) on x, y, z axes respectively:

$$
\boxed{\frac{x}{a} + \frac{y}{b} + \frac{z}{c} = 1}
$$

### (v) Three-Point Form:

Plane through three non-collinear points \((x_1, y_1, z_1)\), \((x_2, y_2, z_2)\), \((x_3, y_3, z_3)\):

$$
\boxed{\begin{vmatrix} x-x_1 & y-y_1 & z-z_1 \\ x_2-x_1 & y_2-y_1 & z_2-z_1 \\ x_3-x_1 & y_3-y_1 & z_3-z_1 \end{vmatrix} = 0}
$$

## 5.4 Equation of Coordinate Planes

- **XY-plane:** \(z = 0\)
- **YZ-plane:** \(x = 0\)
- **XZ-plane:** \(y = 0\)

## 5.5 Planes Parallel to Coordinate Planes

- Parallel to XY-plane: \(z = c\)
- Parallel to YZ-plane: \(x = a\)
- Parallel to XZ-plane: \(y = b\)

## 5.6 Planes Parallel to Coordinate Axes

- Parallel to x-axis: \(by + cz + d = 0\)
- Parallel to y-axis: \(ax + cz + d = 0\)
- Parallel to z-axis: \(ax + by + d = 0\)

---

# 6. ANGLE BETWEEN TWO PLANES

## 6.1 Definition

The angle between two planes is defined as the angle between their normals.

## 6.2 Formula

For planes \(a_1x + b_1y + c_1z + d_1 = 0\) and \(a_2x + b_2y + c_2z + d_2 = 0\):

$$
\boxed{\cos\theta = \frac{|a_1a_2 + b_1b_2 + c_1c_2|}{\sqrt{a_1^2+b_1^2+c_1^2} \cdot \sqrt{a_2^2+b_2^2+c_2^2}}}
$$

**Vector Form:** For planes \(\vec{r} \cdot \vec{n_1} = d_1\) and \(\vec{r} \cdot \vec{n_2} = d_2\):

$$
\cos\theta = \frac{|\vec{n_1} \cdot \vec{n_2}|}{|\vec{n_1}||\vec{n_2}|}
$$

## 6.3 Conditions for Parallel and Perpendicular Planes

### Parallel Planes:

$$
\boxed{\frac{a_1}{a_2} = \frac{b_1}{b_2} = \frac{c_1}{c_2}}
$$

### Perpendicular Planes:

$$
\boxed{a_1a_2 + b_1b_2 + c_1c_2 = 0}
$$

---

# 7. DISTANCE OF A POINT FROM A PLANE

## 7.1 Perpendicular Distance Formula

The perpendicular distance of point \(P(x_1, y_1, z_1)\) from plane \(ax + by + cz + d = 0\) is:

$$
\boxed{D = \frac{|ax_1 + by_1 + cz_1 + d|}{\sqrt{a^2 + b^2 + c^2}}}
$$

**Vector Form:** Distance of point with position vector \(\vec{a}\) from plane \(\vec{r} \cdot \vec{n} = d\):

$$
D = \frac{|\vec{a} \cdot \vec{n} - d|}{|\vec{n}|}
$$

## 7.2 Distance Between Two Parallel Planes

For parallel planes \(ax + by + cz + d_1 = 0\) and \(ax + by + cz + d_2 = 0\):

$$
\boxed{D = \frac{|d_1 - d_2|}{\sqrt{a^2 + b^2 + c^2}}}
$$

---

# 8. ANGLE BETWEEN A LINE AND A PLANE

## 8.1 Definition

The angle between a line and a plane is the **complement** of the angle between the line and the normal to the plane.

## 8.2 Formula

For line \(\frac{x-x_1}{a} = \frac{y-y_1}{b} = \frac{z-z_1}{c}\) and plane \(Ax + By + Cz + D = 0\):

$$
\boxed{\sin\theta = \frac{|aA + bB + cC|}{\sqrt{a^2+b^2+c^2} \cdot \sqrt{A^2+B^2+C^2}}}
$$

**Vector Form:** For line \(\vec{r} = \vec{a} + \lambda\vec{b}\) and plane \(\vec{r} \cdot \vec{n} = d\):

$$
\sin\theta = \frac{|\vec{b} \cdot \vec{n}|}{|\vec{b}||\vec{n}|}
$$

## 8.3 Special Cases

**Line parallel to plane:** \(aA + bB + cC = 0\) (i.e., \(\theta = 0°\))

**Line perpendicular to plane:** \(\frac{a}{A} = \frac{b}{B} = \frac{c}{C}\) (i.e., \(\theta = 90°\))

---

# 9. COPLANARITY OF TWO LINES

## 9.1 Definition

Two lines are **coplanar** if they lie in the same plane. This happens when the lines either intersect or are parallel.

## 9.2 Condition for Coplanarity

### Vector Form:

Lines \(\vec{r} = \vec{a_1} + \lambda\vec{b_1}\) and \(\vec{r} = \vec{a_2} + \mu\vec{b_2}\) are coplanar if:

$$
\boxed{(\vec{a_2} - \vec{a_1}) \cdot (\vec{b_1} \times \vec{b_2}) = 0}
$$

### Cartesian Form:

Lines \(\frac{x-x_1}{a_1} = \frac{y-y_1}{b_1} = \frac{z-z_1}{c_1}\) and \(\frac{x-x_2}{a_2} = \frac{y-y_2}{b_2} = \frac{z-z_2}{c_2}\) are coplanar if:

$$
\boxed{\begin{vmatrix} x_2-x_1 & y_2-y_1 & z_2-z_1 \\ a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \end{vmatrix} = 0}
$$

## 9.3 Equation of Plane Containing Two Coplanar Lines

$$
\begin{vmatrix} x-x_1 & y-y_1 & z-z_1 \\ a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \end{vmatrix} = 0
$$

---

# 10. SKEW LINES AND SHORTEST DISTANCE

## 10.1 Definition of Skew Lines

Two lines in space are called **skew lines** if they:
- Do not intersect
- Are not parallel
- Do not lie in the same plane

## 10.2 Shortest Distance Between Two Skew Lines

### Vector Form:

For lines \(\vec{r} = \vec{a_1} + \lambda\vec{b_1}\) and \(\vec{r} = \vec{a_2} + \mu\vec{b_2}\):

$$
\boxed{S.D. = \frac{|(\vec{a_2} - \vec{a_1}) \cdot (\vec{b_1} \times \vec{b_2})|}{|\vec{b_1} \times \vec{b_2}|}}
$$

### Cartesian Form:

For lines \(\frac{x-x_1}{a_1} = \frac{y-y_1}{b_1} = \frac{z-z_1}{c_1}\) and \(\frac{x-x_2}{a_2} = \frac{y-y_2}{b_2} = \frac{z-z_2}{c_2}\):

$$
\boxed{S.D. = \frac{\begin{vmatrix} x_2-x_1 & y_2-y_1 & z_2-z_1 \\ a_1 & b_1 & c_1 \\ a_2 & b_2 & c_2 \end{vmatrix}}{\sqrt{(b_1c_2-b_2c_1)^2 + (c_1a_2-c_2a_1)^2 + (a_1b_2-a_2b_1)^2}}}
$$

## 10.3 Shortest Distance Between Parallel Lines

For parallel lines \(\vec{r} = \vec{a_1} + \lambda\vec{b}\) and \(\vec{r} = \vec{a_2} + \mu\vec{b}\):

$$
\boxed{S.D. = \frac{|(\vec{a_2} - \vec{a_1}) \times \vec{b}|}{|\vec{b}|}}
$$

## 10.4 Condition for Lines to Intersect

Two lines intersect if and only if the shortest distance between them is **zero**.

$$
(\vec{a_2} - \vec{a_1}) \cdot (\vec{b_1} \times \vec{b_2}) = 0
$$

---

# 11. EQUATION OF A PLANE PASSING THROUGH THE INTERSECTION OF TWO PLANES

## 11.1 Cartesian Form

If \(P_1: a_1x + b_1y + c_1z + d_1 = 0\) and \(P_2: a_2x + b_2y + c_2z + d_2 = 0\) are two planes, then the equation of any plane through their intersection is:

$$
\boxed{(a_1x + b_1y + c_1z + d_1) + \lambda(a_2x + b_2y + c_2z + d_2) = 0}
$$

## 11.2 Vector Form

For planes \(\vec{r} \cdot \vec{n_1} = d_1\) and \(\vec{r} \cdot \vec{n_2} = d_2\):

$$
\boxed{\vec{r} \cdot (\vec{n_1} + \lambda\vec{n_2}) = d_1 + \lambda d_2}
$$

---

# 12. FOOT OF PERPENDICULAR AND IMAGE

## 12.1 Foot of Perpendicular from a Point to a Line

To find the foot of perpendicular from point \(P(x_1, y_1, z_1)\) to line \(\frac{x-a}{l} = \frac{y-b}{m} = \frac{z-c}{n}\):

**Step 1:** Let the foot be \(F = (a + l\lambda, b + m\lambda, c + n\lambda)\)

**Step 2:** Direction ratios of PF are \((a + l\lambda - x_1, b + m\lambda - y_1, c + n\lambda - z_1)\)

**Step 3:** Since PF ⊥ line: \(l(a + l\lambda - x_1) + m(b + m\lambda - y_1) + n(c + n\lambda - z_1) = 0\)

**Step 4:** Solve for \(\lambda\) and substitute back.

## 12.2 Image of a Point in a Plane

To find image of point \(P(x_1, y_1, z_1)\) in plane \(ax + by + cz + d = 0\):

$$
\boxed{\frac{x - x_1}{a} = \frac{y - y_1}{b} = \frac{z - z_1}{c} = \frac{-2(ax_1 + by_1 + cz_1 + d)}{a^2 + b^2 + c^2}}
$$

## 12.3 Foot of Perpendicular from a Point to a Plane

$$
\boxed{\frac{x - x_1}{a} = \frac{y - y_1}{b} = \frac{z - z_1}{c} = \frac{-(ax_1 + by_1 + cz_1 + d)}{a^2 + b^2 + c^2}}
$$

---

# 13. IMPORTANT RESULTS AND PROPERTIES

## 13.1 Properties of Direction Cosines

| Property | Formula |
|----------|---------|
| Sum of squares | \(l^2 + m^2 + n^2 = 1\) |
| DC's of opposite direction | \(-l, -m, -n\) |
| If \(\alpha = \beta = \gamma\) | \(l = m = n = \pm\frac{1}{\sqrt{3}}\) |

## 13.2 Projection of a Line Segment

The projection of line segment joining \(P(x_1, y_1, z_1)\) and \(Q(x_2, y_2, z_2)\) on a line with DC's \((l, m, n)\):

$$
\boxed{\text{Projection} = l(x_2-x_1) + m(y_2-y_1) + n(z_2-z_1)}
$$

## 13.3 Condition for a Line to Lie in a Plane

Line \(\frac{x-x_1}{a} = \frac{y-y_1}{b} = \frac{z-z_1}{c}\) lies in plane \(Ax + By + Cz + D = 0\) if:

**Condition 1:** \(aA + bB + cC = 0\) (line parallel to plane)

**Condition 2:** \(Ax_1 + By_1 + Cz_1 + D = 0\) (point lies on plane)

## 13.4 Summary of Key Formulas

| Concept | Formula |
|---------|---------|
| Distance between points | \(\sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}\) |
| Angle between lines | \(\cos\theta = l_1l_2 + m_1m_2 + n_1n_2\) |
| Angle between planes | \(\cos\theta = \frac{a_1a_2 + b_1b_2 + c_1c_2}{\sqrt{a_1^2+b_1^2+c_1^2}\sqrt{a_2^2+b_2^2+c_2^2}}\) |
| Angle between line and plane | \(\sin\theta = \frac{aA + bB + cC}{\sqrt{a^2+b^2+c^2}\sqrt{A^2+B^2+C^2}}\) |
| Distance from point to plane | \(\frac{\|ax_1 + by_1 + cz_1 + d\|}{\sqrt{a^2+b^2+c^2}}\) |

---

# 14. TIPS FOR SOLVING PROBLEMS

1. **Converting between forms:** Always be ready to convert between vector and Cartesian forms.

2. **Finding normal to a plane:** The coefficients of \(x, y, z\) in \(ax + by + cz + d = 0\) give DR's of normal.

3. **Cross product usage:** Normal to a plane containing two vectors \(\vec{a}\) and \(\vec{b}\) is \(\vec{a} \times \vec{b}\).

4. **Parallel vs Perpendicular:** Remember that for perpendicular, use dot product = 0; for parallel, ratios are equal.

5. **Sign conventions:** For distance formulas, always use absolute value in numerator.

6. **Checking coplanarity:** Use the determinant condition; if determinant = 0, lines are coplanar.

---

These notes cover the complete syllabus for Three-Dimensional Geometry as per Class 12 ISC Board. Practice problems from each section to strengthen your understanding!