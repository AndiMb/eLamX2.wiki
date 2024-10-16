eLamX² is primarily based on the Classical Laminate Theory in order to evaluate the stiffness of a plane composite plate. The underlying theory is briefly explained in the following.

A laminate with $N$ layers is considered. Each layer $i = 1, 2, \ldots, N$ is defined the following stiffness properties

* layer stiffness in fiber direction $E_{\perp,i}$,
* layer stiffness orthogonal to fiber direction $E_{\parallel,i}$,
* Poisson’s ratio $\nu_{\parallel \perp,i}$,
* layer shear modulus $G_{\parallel \perp,i}$,

as well as

* thickness of the layer $t_i$,
* orientation of the layer $\varphi_i$.

On this basis, the local layer stiffness matrix $\mathbf{Q}_{loc,i}$ is calculated for each layer:

```math
\mathbf{Q}_{loc,i} = \frac{1}{1 - \nu_{\parallel \perp,i} \cdot \nu_{\perp \parallel,i}} \cdot \left[\begin{array}
E_{\parallel,i} & E_{\parallel,i} \cdot \nu_{\perp \parallel,i} & 0 \\
E_{\parallel,i} \cdot \nu_{\perp \parallel,i} & E_{\perp,i} & 0 \\
0 & 0 & G_{\parallel \perp,i}
\end{array}\right] \ .
```

Next, the local layer stiffness matrices are transformed to the global layer stiffness matrices $\mathbf{Q}_{glob,i}$

```math
\mathbf{Q}_{glob,i} = \mathbf{T}_{i} \cdot \mathbf{Q}_{loc,i} \cdot \mathbf{T}_{i}^{\top} \ ,
```

using the transformation matrix

```math
\mathbf{T} = \left[\begin{array}
\ \cos \left(\varphi_i\right)^2 & \sin \left(\varphi_i\right)^2 & -2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right)^2 & \cos \left(\varphi_i\right)^2 &  2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & -\sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & \cos 
  \left(\varphi_i\right)^2 - \sin \left(\varphi_i\right)^2
\end{array}\right] \ .
```
In the next step, the laminate stiffness matrices $\mathbf{A}$, $\mathbf{B}$ and $\mathbf{D}$ are calculated

```math
\mathbf{A} = \sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot t_{i}\right) \ ,
```

```math
\mathbf{B} = \sum_{i=1}^{N} \left[\mathbf{Q}_{glob,i} \cdot t_{i} \cdot \left(\frac{t_{i}^2}{12} + \left(z_{m,i} + z_{offset}\right)^2 \right) \right] \ ,
```
where $z_i$ defines the through-thickness coordinate $z$ of the midplane of layer $i$ and zoffset is an offset of the laminate in z-direction specified in the laminate editor ($z_{offset} = 0$ by default). Depending on the sorting of the laminate in the laminate editor of eLamX² (see [[laminate editor|The laminate editor]]), layer $i = 1$ is either on the top or bottom of the laminate, as detailed in Figure 4.

Finally, the $\mathbf{A}$, $\mathbf{B}$ and $\mathbf{D}$ matrix define the relation between section forces/moments and strains/curvatures of the laminate:

```math
\left[\begin{array}
\ n_x \\
n_y \\
n_{xy} \\
m_x \\
m_y \\
m_{xy}
\end{array}\right] +

\left[\begin{array}
\ n_{x,hygrotherm} \\
n_{y,hygrotherm} \\
n_{xy,hygrotherm} \\
m_{x,hygrotherm} \\
m_{y,hygrotherm} \\
m_{xy,hygrotherm}
\end{array}\right] =

\left[\begin{array}
\mathbf{A} & \mathbf{B} \\
\mathbf{B} & \mathbf{D}
\end{array}\right] \cdot

\left[\begin{array}
\ \varepsilon_{x} \\
\varepsilon_{y} \\
\gamma_{xy} \\
\kappa_{x} \\
\kappa_{y} \\
\kappa_{xy}
\end{array}\right]
```