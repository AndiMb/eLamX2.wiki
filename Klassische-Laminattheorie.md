eLamX² basiert in erster Linie auf der Klassischen Laminattheorie, um die Steifigkeit einer ebenen Verbundplatte zu berechnen. Die zugrunde liegende Theorie wird im Folgenden kurz erläutert.

## Eingabedaten

Es wird ein Laminat mit $N$ Schichten betrachtet. Für jede Schicht $i = 1, 2, \ldots, N$ sind die folgenden Steifigkeitseigenschaften definiert

* Schichtsteifigkeit in Faserrichtung $E_{\parallel,i}$,
* Schichtsteifigkeit orthogonal zur Faserrichtung $E_{\perp,i}$,
* Poissonzahl $\nu_{\parallel \perp,i}$,
* Schermodul der Schicht $G_{\parallel \perp,i}$,

sowie

* Dicke der Schicht $t_i$,
* Orientierung der Schicht $\varphi_i$.

## Lokale Schichtsteifigkeitsmatrix

Ausgehend von den Eingabedaten wird für jede Schicht die lokale Schichtsteifigkeitsmatrix $\mathbf{Q}_{loc,i}$ berechnet:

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

## Globale Schichtsteifigkeitsmatrix

Als nächstes werden die lokalen Schichtsteifigkeitsmatrizen in die globalen Schichtsteifigkeitsmatrizen $\mathbf{Q}_{glob,i}$ transformiert

```math
\mathbf{Q}_{glob,i} = \mathbf{T}_{i} \cdot \mathbf{Q}_{loc,i} \cdot \mathbf{T}_{i}^{\top} \ ,
```

unter Nutzung der Transformationsmatrix

```math
\mathbf{T} = \left[\begin{array}{ccc}
  \cos \left(\varphi_i\right)^2 & \sin \left(\varphi_i\right)^2 & -2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right)^2 & \cos \left(\varphi_i\right)^2 &  2 \cdot \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) \\
  \sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & -\sin \left(\varphi_i\right) \cdot \cos \left(\varphi_i\right) & \cos 
  \left(\varphi_i\right)^2 - \sin \left(\varphi_i\right)^2
\end{array}\right] \ .
```

## Laminat-Steifigkeitsmatrix

Im nächsten Schritt werden die Laminatsteifigkeitsmatrizen $\mathbf{A}$, $\mathbf{B}$ und $\mathbf{D}$ berechnet

```math
\mathbf{A} = \sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot t_{i}\right) \ ,
```

```math
\mathbf{B} = \sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot t_{i} \cdot \left( z_{m,i} + z_{offset} \right) \right) \ ,
```

```math
\mathbf{D} = \sum_{i=1}^{N} \left[\mathbf{Q}_{glob,i} \cdot t_{i} \cdot \left(\frac{t_{i}^2}{12} + \left(z_{m,i} + z_{offset}\right)^2 \right) \right] \ ,
```

wobei $`z_{m,i}`$ die durch die Dicke verlaufende Koordinate $`z`$ der Mittelebene der Schicht $`i`$ mit Bezug auf die Mittelfläche definiert. Die Transformation zur Referenzfläche erfolgt durch den Offset $`z_{offset}`$, der einen Versatz des Laminats in z-Richtung darstellt, wie er im Laminat-Editor angegeben ist ($`z_{offset} = 0`$ als Standard). Für $`z_{offset} = 0`$ liegt die Referenzfläche in der Mitte des Laminats. Abhängig von der Sortierung des Laminats im Laminat-Editor von eLamX² (siehe [[Laminateditor|Der Laminateditor]]) befindet sich die Schicht $i = 1$ entweder auf der Ober- oder Unterseite des Laminats, wie in der Abbildung unten dargestellt.

[[/images/layer_sorting_offset_1.png|Illustration of z-axis orientation depending on settings in laminate editor with offset]]

[[/images/layer_sorting_offset_2.png|Illustration of z-axis orientation depending on settings in laminate editor with offset]]

## Werkstoffgesetz

Schließlich definieren die $\mathbf{A}$-, $\mathbf{B}$- und $\mathbf{D}$-Matrix die Beziehung zwischen Schnittkräften/Momenten und Dehnungen/Krümmungen des Laminats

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

wobei die Schnittkräfte und -momente wie in der folgenden Abbildung positiv definiert sind.

[[/images/section_forces_and_moments.png|Definition of section forces and moments]]

Die hygrothermalen Kräfte und Momente werden wie im Folgenden erläutert berechnet. Zunächst wird für jede Schicht $i$ der Vektor der thermischen und hygrischen Ausdehnungskoeffizienten auf der Basis des schichtparallelen thermischen und hygrischen Ausdehnungskoeffizienten $\alpha_{\parallel,i}$ und $\beta_{\parallel,i}$ sowie des vertikalen thermischen und hygrischen Ausdehnungskoeffizienten $\alpha_{\perp,i}$ und $\beta_{\perp,i}$ bestimmt:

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

Auf dieser Grundlage werden die hygrothermischen Kräfte unter Verwendung der globalen Schichtsteifigkeitsmatrizen $`\mathbf{Q}_{glob,i}`$ und der Schichtdicke $t_{i}$ berechnet

```math
\left[\begin{array}{c}
n_{x,hygrotherm} \\
n_{y,hygrotherm} \\
n_{xy,hygrotherm}
\end{array}\right] =
\sum_{i=1}^{N} \left(\mathbf{Q}_{glob,i} \cdot \vec{r}_{i} \cdot t_{i} \right)
```

sowie die hygrothermalen Momente

```math
\left[\begin{array}{c}
m_{x,hygrotherm} \\
m_{y,hygrotherm} \\
m_{xy,hygrotherm}
\end{array}\right] =
\sum_{i=1}^{N} \left[\mathbf{Q}_{glob,i} \cdot \vec{r}_{i} \cdot t_{i} \cdot \left(z_{m,i} + z_{offset}\right) \right] \ .
```

Unter Verwendung der Korrelation von Schnittkräften/-momenten und Dehnungen durch die $\mathbf{ABD}$-Matrix wird das Gleichungssystem für unbekannte Kräfte/Momente oder Dehnungen gelöst. Um das Gleichungssystem zu lösen, verwendet eLamX² eine LU-Faktorisierung.

## Schichtweise Dehnungen und Spannungen

Basierend auf dem globalen Dehnungsvektor, der durch das [Werkstoffgesetz](#werkstoffgesetz) bestimmt wird, werden die lokalen Dehnungen und Spannungen in jeder Schicht $i$ berechnet.

### Globale schichtweise Dehnungen

Zunächst werden die globalen Dehnungen an der vertikalen Position $z$ bestimmt:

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

### Lokale schichtweise Dehnungen

Anschließend werden die globalen Dehnungen mit Hilfe der Transformationsmatrix in Abhängigkeit vom Schichtwinkel $\varphi$ in das lokale Schichtkoordinatensystem transformiert:

```math
\mathbf{T}_{\varepsilon} \left(\varphi\right) = 
\left[\begin{array}{ccc}
\cos \left(\varphi\right)^2 & \sin \left(\varphi\right)^2 & \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) \\
\sin \left(\varphi\right)^2 & \cos \left(\varphi\right)^2 & -\sin \left(\varphi\right) \cdot \cos \left(\varphi\right) \\
-2 \cdot \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) & 2 \cdot \sin \left(\varphi\right) \cdot \cos \left(\varphi\right) & \cos \left(\varphi\right)^2 - \sin \left(\varphi\right)^2 \\
\end{array}\right] \ .
```

Auf diese Weise erhält man die lokalen Dehnungen für jede Schicht $i$:

```math
\vec{\varepsilon}_{loc,i} \left(z\right) = \mathbf{T}_{\varepsilon} \left(\varphi_{i}\right) \cdot \vec{\varepsilon}_{glob} \left(z\right) \ .
```

### Lokale schichtweise Spannungen

Auf dieser Grundlage werden die lokalen Spannungen an der Position $z$ in jeder Schicht $i$ bestimmt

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

unter Berücksichtigung der [lokalen Schichtsteifigkeitsmatrix](#lokale-schichtsteifigkeitsmatrix) $`\mathbf{Q}_{loc,i}`$. In eLamX² werden die Spannungen und Dehnungen an der Ober- und Unterseite jeder Schicht ausgewertet.

### Globale schichtweise Spannungen

Schließlich erhält man die globalen Spannungen jeder Schicht an der Position $z$ durch:
