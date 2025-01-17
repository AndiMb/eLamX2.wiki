eLamX² allows the calculation of eigenvalues and eigenmodes of buckling for plane plates of given laminates by means of the “linearized prebuckling” method ([[1]](#1), [[2]](#2), [[3]](#3)).

The theory implemented in eLamX² is outlined in the following article.

## General remark

In eLamX², the origin of the coordinate system is in the center of the plate. Therefore, the coordinate's ranges are

```math
\begin{array}{c}
-\frac{L}{2} \leq x \leq \frac{L}{2} \ , \\
-\frac{W}{2} \leq y \leq \frac{W}{2} \ ,
\end{array}
```

with $`L`$ being the length and $`W`$ being the width of the plate.

For simplification, in the following a coordinate system with its origin at the lower left corner of the plate is used instead:

```math
\begin{array}{c}
0 \leq x \leq a \ , \\
0 \leq y \leq b \ .
\end{array}
```

## Basics

Basis is the weak form according to the principle of the minimum virtual energy of a rectangular composite plate with symmetric layup [[1]](#1). For the stability analysis, the basic equation is formed by the Eigenvalue problem

```math
\left(\mathbf{K} - \lambda\mathbf{K}^{G}\right) \mathbf{c} = \mathbf{0} \ ,
```

with $`\mathbf{K} \in \mathbb{R}^{m \cdot n \times m \cdot n}`$ being the elastic and $`\mathbf{K}^{G} \in \mathbb{R}^{m \cdot n \times m \cdot n}`$ the geometric stiffness matrix, the Eigenvalue $`\lambda`$ and the Eigenvector $`\mathbf{c}`$.

Entries of the elastic stiffness matrix are defined as

```math
\begin{array}{c}
\mathbf{K}_{\left(ij\right)\left(kl\right)} = & \int_{0}^{a} \int_{0}^{b} \left\lbrace k_{11} + k_{12} + k_{22} + k_{66} + k_{16} + k_{26} \right\rbrace \mathbf{d}y \mathbf{d} x \\
& + \int_{0}^{a} \left( E I_{yy} \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2}  Y_{j} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} + G I_{t} \frac{\mathrm{d} X_{i}}{\mathrm{d} x} \frac{\mathrm{d} Y_{j}}{\mathrm{d} y} \frac{\mathrm{d} X_{k}}{\mathrm{d} x} \frac{\mathrm{d} Y_{l}}{\mathrm{d} y} \right) \mathbf{d} x
\end{array} \ ,
```

with

```math
k_{11} = D_{11} \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2} Y_{j} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} \ ,
```

```math
k_{12} = D_{12} \left(X_{i} \frac{\mathrm{d}^2 Y_{j}}{\mathrm{d} y^2} \frac{\mathrm{d}^2 X_{k}}{\mathrm{d} x^2} Y_{l} + \frac{\mathrm{d}^2 X_{i}}{\mathrm{d} x^2} Y_{j} X_{k} \frac{\mathrm{d}^2 Y_{l}}{\mathrm{d} y^2} \right) \ ,
```

```math
k_{22} = D_{22} X_{i} \frac{\mathrm{d}^2 Y_{j}}{\mathrm{d} y^2} X_{k} \frac{\mathrm{d}^2 Y_{l}}{\mathrm{d} y^2} \ ,
```

```math
k_{66} = 4 D_{66} \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \ ,
```

```math
k_{16} = 2 D_{16} \left( \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} \frac{\mathbf{d}^2 X_{k}}{\mathbf{d}x^2}Y_{l} + \frac{\mathbf{d}^2 X_{i}}{\mathbf{d}x^2} Y_{j} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) \ ,
```

```math
k_{26} = 2 D_{26} \left( \frac{\mathbf{d} X_{i}}{\mathbf{d}x} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} X_{k} \frac{\mathbf{d}^2 Y_{l}}{\mathbf{d}y^2}Y_{l} +  X_{i} \frac{\mathbf{d}^2 Y_{j}}{\mathbf{d}y^2} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) \ ,
```

where $`X_{i} \left(x\right)`$ and $`Y_{j} \left(y\right)`$ are arbitrary functions suited for the specific problem. These result from the Ritz method for describing the vertical displacement $`w \left(x,y\right)`$, where $x$ and $y$ are the spatial coordinates in the plane of the plate [[1]](#1)

```math
w\left(x,y\right) \approx w_{nm}\left(x,y\right) = \sum_{i=1}^{m} \sum_{j=1}^{n} c_{ij} \varphi_{ij} \left(x,y\right) \ ,
```

where

```math
\varphi_{ij} \left(x,y\right) \coloneqq X_{i} \left(x\right) Y_{j}\left(y\right) \ .
```

An additional stiffener is taken into account by the beam properties $`E`$ (elastic modulus), $`G`$ (shear modulus), $`I_{yy}`$ (bending moment of inertia) and $`I_{t}`$ (torsional moment of inertia).

The geometric stiffness matrix is formed as

```math
\ \mathbf{K}^{G}_{\left(ij\right)\left(kl\right)} = \int_{0}^{a} \int_{0}^{b} \left[ n_{x}^{0} \frac{\mathbf{d} X_{i}}{\mathbf{d}x} Y_{j} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} Y_{l} + n_{xy}^{0} \left( X_{i} \frac{\mathbf{d} Y_{i}}{\mathbf{d}y} \frac{\mathbf{d} X_{k}}{\mathbf{d}x} Y_{l} + \frac{\mathbf{d} X_{i}}{\mathbf{d}x} Y_{j} X_{k} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right) + n_{y}^{0} X_{i} \frac{\mathbf{d} Y_{j}}{\mathbf{d}y} X_{k} \frac{\mathbf{d} Y_{l}}{\mathbf{d}y} \right] \mathbf{d}y \mathbf{d}x \ ,
```

with the initial loading defined by the section forces $`n_{x}^{0}`$, $`n_{y}^{0}`$, $`n_{xy}^{0}`$.

## Trial functions

For solving the Eigenvalue problem described in section [Basics](#basics), suitable trial functions have to be chosen, depending on the boundary conditions. Basis are the trial functions

```math
\begin{array}{rl}
X_{i} \left(x\right) &= c_{1x_{i}} \sin \left(\lambda_{i}x\right) +  c_{2x_{i}} \cos \left(\lambda_{i}x\right) +  c_{3x_{i}} \sinh \left(\lambda_{i}x\right) +  c_{4x_{i}} \cosh \left(\lambda_{i}x\right) +  c_{5x_{i}} \\
Y_{j} \left(y\right) &= c_{1y_{j}} \sin \left(\lambda_{j}y\right) +  c_{2y_{j}} \cos \left(\lambda_{j}y\right) +  c_{3y_{j}} \sinh \left(\lambda_{j}y\right) +  c_{4y_{j}} \cosh \left(\lambda_{j}y\right) +  c_{5y_{j}}
\end{array}
```

Depending on the boundary combinations, the respective boundary conditions, coefficients and characteristic equations are given below.

### SS (simply supported - simply supported)

#### Boundary conditions

```math
\begin{array}{c}
X_{i} \left(0,a\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(0,a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} \neq 0 \\
c_{2_{i}} = c_{3_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\sin\left(\lambda_{i} a \right) = 0 \\
\lambda_{i} a = i \pi
\end{array}
```

### CC (clamped - clamped)

#### Boundary conditions

```math
\begin{array}{c}
X_{i} \left(0,a\right) = 0 \\
\frac{\partial X_{i}}{\partial x} \left(0,a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} = -c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) - \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = -c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) - \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 0
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = 1 \\
\lambda_{i} a = 4.730, 7.853, 10.996, \ldots
\end{array}
```

### CF (clamped - free)

#### Boundary conditions

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial X_{i}}{\partial x} \left(0\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(a\right) = \frac{\partial^3 X_{i}}{\partial x^3} \left(a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} = -c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) + \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = -c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) + \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 0
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = -1 \\
\lambda_{i} a = 1.875, 4.694, 7.855, \ldots
\end{array}
```

### FF (free - free)

#### Boundary conditions

```math
\begin{array}{c}
\frac{\partial^2 X_{i}}{\partial x^2} \left(0,a\right) = 0 \\
\frac{\partial^3 X_{i}}{\partial x^3} \left(0,a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} = c_{3_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right) - \sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = \frac{1}{\cosh\left(\lambda_{i} a\right) + \cos\left(\lambda_{i} a\right)} \\
c_{5_{i}} = 1
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\cos\left(\lambda_{i} a \right) \cosh\left(\lambda_{i} a\right) = 1 \\
\lambda_{i} a = 4.730, 7.853, 10.966, \ldots
\end{array}
```

### SC (simply supported - clamped)

#### Boundary conditions

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial^2 X_{i}}{\partial x^2} \left(0\right) = 0 \\
X_{i}\left(a\right) = \frac{\partial X_{i}}{\partial x} \left(a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right)} \\
c_{3_{i}} = \frac{1}{\sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\tan\left(\lambda_{i} a \right) - \tanh\left(\lambda_{i} a\right) = 0 \\
\lambda_{i} a = 3.926, 7.068, 10.21, \ldots
\end{array}
```

### SF (simply supported - free)

#### Boundary conditions

```math
\begin{array}{c}
X_{i}\left(0\right) = \frac{\partial^2 X_{i}}{\partial x^2} \left(0\right) = 0 \\
\frac{\partial^2 X_{i}}{\partial x^2} \left(a\right) = \frac{\partial^3 X_{i}}{\partial x^3} \left(a\right) = 0
\end{array}
```

#### Coefficients

```math
\begin{array}{c}
c_{1_{i}} = \frac{1}{\sin\left(\lambda_{i} a\right)} \\
c_{3_{i}} = \frac{1}{\sinh\left(\lambda_{i} a\right)} \\
c_{2_{i}} = c_{4_{i}} = c_{5_{i}} = 0
\end{array}
```

#### Characteristic equation

```math
\begin{array}{c}
\tan\left(\lambda_{i} a \right) - \tanh\left(\lambda_{i} a\right) = 0 \\
\lambda_{i} a = 2.365, 3.926, 7.068, \ldots
\end{array}
```

## Solving

With the [basic formulation](#basics) and the [trial functions](#trial-functions), the solution can be obtained by solving the Eigenvalue problem

```math
\left(\mathbf{K} - \lambda\mathbf{K}^{G}\right) \mathbf{c} = \mathbf{0} \ .
```

By that, the Eigenvalue $`\lambda`$ and the Eigenvector $`\mathbf{c}`$ are obtained. Hereby, $`\lambda`$ defines the factor between the initial loading and the cricital loading:

```math
\left[ \begin{array}{c}
n_{x}^{crit} \\
n_{y}^{crit} \\
n_{xy}^{crit}
\end{array}\right] = 
\lambda \left[ \begin{array}{c}
n_{x}^{0} \\
n_{y}^{0} \\
n_{xy}^{0}
\end{array}\right] \ .
```

Accuracy of the solution can be adjusted by setting the number of trail functions in $`x`$- and $`y`$-direction $`m`$ and $`n`$, respectively. Due to the limited machine precision, numerical instabilities have been encountered for for specific boundary conditions. Due to the hyperbolicus function, stiffness matrices may result which have differing values only on the very last digits. As they are subtracted during the solution process, artificial zeros may result. Therefore, in the present implementation of eLamX², the maximum number of trial functions in $`x`$- and $`y`$-direction is limited to 20.

<a id="1">[1]</a> *J.N. Reddy*.
**Mechanics of Laminated Composite Plates and Shells- Theory and Analysis**.
CRC Press, Boca Raton, 2. auflage edition, 2003.

<a id="2">[2]</a> *M. Rädel*.
**Erweiterung des Moduls zur Stabilitätsbetrachtung von Faser-Kunststoff-Verbunden des Programms eLamX**.
ILR –LFT G 09-10, Technische Universität Dresden, Juni 2009.

<a id="3">[3]</a> *A. Hauffe*.
**Neue Methode zur schnellen Beulberechnung von geschichteten Platten**.
ILR-LFT 09-13IR, Technische Universität Dresden, July 2009.
