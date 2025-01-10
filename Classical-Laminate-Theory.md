eLamX² is primarily based on the Classical Laminate Theory in order to evaluate the stiffness of a plane composite plate. The underlying theory is briefly explained in the following.

## Input data

A laminate with $N$ layers is considered. Each layer $i = 1, 2, \ldots, N$ is defined the following stiffness properties

* layer stiffness in fiber direction $E_{\parallel,i}$,
* layer stiffness orthogonal to fiber direction $E_{\perp,i}$,
* Poisson’s ratio $\nu_{\parallel \perp,i}$,
* layer shear modulus $G_{\parallel \perp,i}$,

as well as

* thickness of the layer $t_i$,
* orientation of the layer $\varphi_i$.

## Local layer stiffness matrix

Based on the input data, the local layer stiffness matrix $\mathbf{Q}_{loc,i}$ is calculated for each layer:

```math
\mathbf{Q}_{loc,i} = \frac{1}{1 - \nu_{\parallel \perp,i} \cdot \nu_{\perp \parallel,i}} \cdot \left[\begin{array}{ccc}
E_{\parallel,i} & E_{\parallel,i} \cdot \nu_{\perp \parallel,i} & 0 \\
E_{\perp,i} \cdot \nu_{\parallel \perp,i} & E_{\perp,i} & 0 \\
0 & 0 & G_{\parallel \perp,i}
\end{array}\right]
= \frac{1}{1 - \nu_{\parallel \perp,i} \cdot \nu_{\perp \parallel,i}} \cdot \left[\begin{array}{ccc}
E_{\parallel,i} & E_{\parallel,i} \cdot \nu_{\perp \parallel,i} & 0 \\
E_{\parallel,i} \cdot \nu_{\perp \parallel,i} & E_{\perp,i} & 0 \\
0 & 0 & G_{\parallel \perp,i}
\end{array}\right] \ .
```

## Global layer stiffness matrix

Next, the local layer stiffness matrices are transformed to the global layer stiffness matrices $\mathbf{Q}_{glob,i}$

```math
\mathbf{Q}_{glob,i} = \mathbf{T}_{i} \cdot \mathbf{Q}_{loc,i} \cdot \mathbf{T}_{i}^{\top} \ ,
```

using the transformation matrix

```math
\mathbf{T} = \left[\begin{array}{ccc}
  \cos \left(\varphi_i\right)^2 & \sin \left(\varphi_i\right)^2 & -2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right)^2 & \cos \left(\varphi_i\right)^2 &  2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & -\sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & \cos 
  \left(\varphi_i\right)^2 - \sin \left(\varphi_i\right)^2
\end{array}\right] \ .
```

## Laminate stiffness matrix

In the next step, the laminate stiffness matrices $\mathbf{A}$, $\mathbf{B}$ and $\mathbf{D}$ are calculated

```math
\mathbf{A} = \sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot t_{i}\right) \ ,
```

```math
\mathbf{B} = \sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot t_{i} \cdot \left( z_{m,i} + z_{offset} \right) \right) \ ,
```

```math
\mathbf{D} = \sum_{i=1}^{N} \left[\mathbf{Q}_{glob,i} \cdot t_{i} \cdot \left(\frac{t_{i}^2}{12} + \left(z_{m,i} + z_{offset}\right)^2 \right) \right] \ ,
```

where $`z_{m,i}`$ defines the through-thickness coordinate $`z`$ of the midplane of layer $`i`$ with reference to the midsurface. Transformation to the reference surface is done by the offset $`z_{offset}`$, representing an offset of the laminate in the z-direction as specified in the laminate editor ($`z_{offset} = 0`$ by default). For $`z_{offset} = 0 `$, the reference surface is at the midsurface of the laminate. Depending on the sorting of the laminate in the laminate editor of eLamX² (see [[laminate editor|The laminate editor]]), layer $i = 1$ is either on the top or bottom of the laminate, as detailed in the figure below.

[[/images/layer_sorting_offset_1.png|Illustration of z-axis orientation depending on settings in laminate editor with offset]]

[[/images/layer_sorting_offset_2.png|Illustration of z-axis orientation depending on settings in laminate editor with offset]]

## Constitutive equation

Finally, the $\mathbf{A}$, $\mathbf{B}$ and $\mathbf{D}$ matrix define the relation between section forces/moments and strains/curvatures of the laminate

```math
\left[\begin{array}{c}
  n_x \\
  n_y \\
  n_{xy} \\
  m_x \\
  m_y \\
  m_{xy}
\end{array}
\right] +

\left[\begin{array}{c}
n_{x,hygrotherm} \\
n_{y,hygrotherm} \\
n_{xy,hygrotherm} \\
m_{x,hygrotherm} \\
m_{y,hygrotherm} \\
m_{xy,hygrotherm}
\end{array}\right] =

\left[\begin{array}{cc}
\mathbf{A} & \mathbf{B} \\
\mathbf{B} & \mathbf{D}
\end{array}\right] \cdot

\left[\begin{array}{c}
\varepsilon_{x} \\
\varepsilon_{y} \\
\gamma_{xy} \\
\kappa_{x} \\
\kappa_{y} \\
\kappa_{xy}
\end{array}\right]
```

with the section forces and moments defined positive as in the following figure.

[[/images/section_forces_and_moments.png|Definition of section forces and moments]]

The hygrothermal forces and moments are calculated as explained in the following. First, the vector of the thermal and hygral expansion coefficients are determined for each layer $i$ on basis of the layer's parallel thermal and hygral expansion coefficient $\alpha_{\parallel,i}$ and $\beta_{\parallel,i}$, as well as the vertical thermal and hygral expansion coefficient $\alpha_{\perp,i}$ and $\beta_{\perp,i}$:

```math
\vec{r}_{i} =
\left[\begin{array}{c}
\alpha_{\parallel,i} \cdot \cos\left(\varphi_{i}\right)^2 + \alpha_{\perp,i} \cdot \sin\left(\varphi_{i}\right)^2 \\
\alpha_{\parallel,i} \cdot \sin\left(\varphi_{i}\right)^2 + \alpha_{\perp,i} \cdot \cos\left(\varphi_{i}\right)^2 \\
2 \cdot \left(\alpha_{\parallel,i} - \alpha_{\perp,i} \right) \cdot \sin\left(\varphi_{i}\right) \cdot \cos\left(\varphi_{i}\right)
\end{array}\right] \cdot \Delta T +

\left[\begin{array}{c}
\beta_{\parallel,i} \cdot \cos\left(\varphi_{i}\right)^2 + \beta_{\perp,i} \cdot \sin\left(\varphi_{i}\right)^2 \\
\beta_{\parallel,i} \cdot \sin\left(\varphi_{i}\right)^2 + \beta_{\perp,i} \cdot \cos\left(\varphi_{i}\right)^2 \\
2 \cdot \left(\beta_{\parallel,i} - \beta_{\perp,i} \right) \cdot \sin\left(\varphi_{i}\right) \cdot \cos\left(\varphi_{i}\right)
\end{array}\right] \cdot \Delta c \ .
```

On this basis, the hygrothermal forces are calculated using the global layer stiffness matrices $`\mathbf{Q}_{glob,i}`$ and the layer thickness $t_{i}$

```math
\left[\begin{array}{c}
n_{x,hygrotherm} \\
n_{y,hygrotherm} \\
n_{xy,hygrotherm}
\end{array}\right] =
\sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot \vec{r}_{i} \cdot t_{i} \right)
```

as well as the hygrothermal moments

```math
\left[\begin{array}{c}
m_{x,hygrotherm} \\
m_{y,hygrotherm} \\
m_{xy,hygrotherm}
\end{array}\right] =
\sum_{i=1}^{N} \left[\mathbf{Q}_{glob,i} \cdot \vec{r}_{i} \cdot t_{i} \cdot \left(z_{m,i} + z_{offset}\right) \right] \ .
```

Using the correlation of section forces/moments and strains by the $\mathbf{ABD}$ matrix, the equation system is solved for unknown foces/moments or strains. In order to solve the equation system, eLamX² uses a LU factorization.

## Layerwise strains and stresses

Based on the global strain vector determined by the [constitutive equation](#constitutive-equation), the locals strains and stresses are calculated in each layer $i$.

### Global layerwise strains

First, the global strains are determined at the vertical position $z$:

```math
\vec{\varepsilon}_{glob} \left(z\right) = 
\left[\begin{array}{c}
\varepsilon_{x} \\
\varepsilon_{y} \\
\gamma_{xy}
\end{array}\right] + 
\left[\begin{array}{c}
\kappa_{x} \\
\kappa_{y} \\
\kappa_{xy}
\end{array}\right] \cdot z \ .
```

### Local layerwise strains

Next, the global strains are transformed to the local layer coordinate system by using the transformation matrix depending on the layer angle $\varphi$:

```math
\mathbf{T}_{\varepsilon} \left(\varphi\right) = 
\left[\begin{array}{ccc}
\cos \left(\varphi\right)^2 & \sin \left(\varphi\right)^2 & \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) \\
\sin \left(\varphi\right)^2 & \cos \left(\varphi\right)^2 & -\sin \left(\varphi\right) \cdot \cos \left(\varphi\right) \\
-2 \cdot \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) & 2 \cdot \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) & \cos \left(\varphi\right)^2 - \sin \left(\varphi\right)^2 \\
\end{array}\right] \ .
```

By that, the local strains are obtained for each layer $i$:

```math
\vec{\varepsilon}_{loc,i} \left(z\right) = \mathbf{T}_{\varepsilon} \left(\varphi_{i}\right) \cdot \vec{\varepsilon}_{glob} \left(z\right) \ .
```

### Local layerwise stresses

On this basis, the local stresses at position $z$ in each layer $i$ are determined

```math
\vec{\sigma}_{loc,i} \left(z\right) = \mathbf{Q}_{loc,i} \cdot \left\lbrace \vec{\varepsilon}_{loc,i} \left(z\right) -
\left[\begin{array}{c}
\alpha_{\parallel,i}  \\
\alpha_{\perp,i}  \\
0
\end{array}\right] \cdot \Delta T -
\left[\begin{array}{c}
\beta_{\parallel,i}  \\
\beta_{\perp,i}  \\
0
\end{array}\right] \cdot \Delta c \right\rbrace \ ,

```

taking the [local layer stiffness matrix](#local-layer-stiffness-matrix) $`\mathbf{Q}_{loc,i}`$ into account. In eLamX², the stresses and strains are evaluated at the top and bottom of each layer.

### Global layerwise stresses

Finally, the global stresses of each layer at position $z$ are obtained by:

```math
\vec{\sigma}_{glob,i} \left(z\right) = \mathbf{T}_{\varepsilon}^{\top} \left(\varphi_{i}\right) \cdot \vec{\sigma}_{loc,i} \left(z\right) \ .
```
