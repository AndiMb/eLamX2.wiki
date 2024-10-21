This article describes the implementation of the Failure Mode Concept (FMC) criterion developed by Cuntze [[1]](#1), [[2]](#2) in eLamX².

## Input values

As input values, the following laminate properties have to be set:

* longitudinal tensile strength $X_{t}$,
* longitudinal compression strength $X_{c}$,
* transverse tensile strength $Y_{t}$,
* transverse compression strength $Y_{c}$,
* shear strength $SC$,
* additional FMC value $\mu_{\perp\parallel}$,
* additional FMC value $m$.

## Failure criterion

The failure criterion is evaluated for each laminate layer $i$ individually. Basis are the layer stress in longitudinal direction $\sigma_{1,i}$ and transverse direction $\sigma_{2,i}$, as well as the shear stress $\tau_{i}$.

First, the failure functions are calculated:

```math
F_{\parallel,i} =
\begin{cases}
    \left(\frac{\sigma_{1,i}}{X_{t,i}}\right)^m & \text{if } \sigma_{1,i} \geq 0 \\
    \left(\frac{-\sigma_{1,i}}{X_{c,i}}\right)^m & \text{otherwise}
\end{cases} \ ,
```

```math
F_{\perp,i} =
\begin{cases}
    \left(\frac{\sigma_{2,i}}{Y_{t,i}}\right)^m & \text{if } \sigma_{2,i} \geq 0 \\
    \left(\frac{-\sigma_{2,i}}{Y_{c,i}}\right)^m & \text{otherwise}
\end{cases} \ ,
```

```math
F_{\perp\parallel,i} =
\begin{cases}
    \left(\frac{\left\vert \sigma_{2,i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{1,i}}{SC}\right)^m & \text{if } \left\vert \sigma_{2,i} \right\vert \neq 0 \text{ and } \left(\left\vert \sigma_{2,i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{1,i}\right) > 0 \\
    0 & \text{otherwise}
\end{cases} \ .
```

<a id="1">[1]</a> *R.G. Cuntze*.
**Efficient 3d and 2d failure conditions for ud laminae and their application within the verification of the laminate design**.
Composites Science and Technology, 66:1081-1096, 2006. [![DOI:10.1016/j.compscitech.2004.12.046](https://zenodo.org/badge/DOI/10.1016/j.compscitech.2004.12.046.svg)](https://doi.org/10.1016/j.compscitech.2004.12.046)

<a id="2">[2]</a> *R.G. Cuntze and A. Freund*.
**The predictive capability of failure mode concept-based strength criteria for multidirectional laminates**.
Composites Science and Technology, 64:343-377, 2004. [![DOI:10.1016/S0266-3538(03)00218-5](https://zenodo.org/badge/DOI/10.1016/S0266-3538(03)00218-5.svg)](https://doi.org/10.1016/S0266-3538(03)00218-5)
