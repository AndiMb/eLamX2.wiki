
This article describes the implementation of the Failure Mode Concept (FMC) criterion developed by Cuntze [[1]](#1), [[2]](#2) in eLamX².

## Input values

As input values, the following laminate properties have to be set:

* longitudinal tensile strength $`X_{t}`$,
* longitudinal compression strength $`X_{c}`$,
* transverse tensile strength $`Y_{t}`$,
* transverse compression strength $`Y_{c}`$,
* shear strength $`SC`$,
* additional FMC value $`\mu_{\perp\parallel}`$,
* additional FMC value $`m`$.

## Failure criterion

The failure criterion is evaluated for each laminate layer $i$ individually. Basis are the layer stress in longitudinal direction $\sigma_{\parallel,i}$ and transverse direction $\sigma_{\perp,i}$, as well as the shear stress $\tau_{i}$. These are obtained by the [[Classical Laminate Theory]]

```math
\vec{\sigma}_{loc,i} =
\left[\begin{array}{c}
\sigma_{\parallel,i} \\
\sigma_{\perp,i} \\
\tau_{i}
\end{array}\right]
```

at the top and bottom surface of the laminate. In the following, evaluation of the failure criterion is done at the top and bottom of each layer.

First, the failure functions are calculated for fiber failure

```math
F_{\parallel,i} =
\begin{cases}
    \left(\frac{\sigma_{\parallel,i}}{X_{t,i}}\right)^m & \text{if } \sigma_{\parallel,i} \geq 0 \\
    \left(\frac{-\sigma_{\parallel,i}}{X_{c,i}}\right)^m & \text{otherwise}
\end{cases}
```

and inter-fiber failure

```math
F_{\perp,i} =
\begin{cases}
    \left(\frac{\sigma_{\perp,i}}{Y_{t,i}}\right)^m & \text{if } \sigma_{\perp,i} \geq 0 \\
    \left(\frac{-\sigma_{\perp,i}}{Y_{c,i}}\right)^m & \text{otherwise}
\end{cases} \ .
```

In the next step, the matrix shear failure function is applied. Hereby, the implementation in eLamX² differs from [[1]](#1). In contrast to [[1]](#1), equation (10b) (see [[1]](#1), page 1087) is used instead of equation (11a) (see [[1]](#1), page 1087). Both equations are identical only for a reserve factor of 1, representing the actual failure condition. In case of using equation (11a), it is no longer possible to factor out the reserve factor when multiplying all stress components by a reserve factor. As an example, it is not possible to multiply all loads by a factor of 10 in the case of a reserve factor of 0.1 and thus achieve a reserve factor of 1. Therefore, the failure criterion becomes non-linear through the use of equation (11a). It is assumed that eLamX² users do not expect a non-linear behavior of the failure criterion, therefore it is linearized by using equation (10b) of [[1]](#1), as given below. Besides this modification, a check is introduced which ensures a positive numerator in order to avoid mathematically impermissible operations during the exponentiation with $m$ and therefore ensure a robust behavior of eLamX².

```math
F_{\perp\parallel,i} =
\begin{cases}
    \left(\frac{\left\vert \tau_{i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{\perp,i}}{SC}\right)^m & \text{if } \left\vert \tau_{i} \right\vert \neq 0 \text{ and } \left(\left\vert \tau_{i} \right\vert + \mu_{\perp\parallel}\cdot\sigma_{\perp,i}\right) > 0 \\
    0 & \text{otherwise}
\end{cases} \ .
```

Then, the failure mode for layer $i$ is determined as follows:

* if $`F_{\parallel,i} > F_{\perp,i}`$ and $`F_{\parallel,i} > F_{\perp\parallel,i}`$ with $`\sigma_{\parallel,i} \geq 0`$: _fiber failure tension_,
* if $`F_{\parallel,i} > F_{\perp,i}`$ and $`F_{\parallel,i} > F_{\perp\parallel,i}`$ with $`\sigma_{\parallel,i} < 0`$: _fiber failure compression_,
* if $`F_{\parallel,i} > F_{\perp,i}`$ and $`F_{\parallel,i} \leq F_{\perp\parallel,i}`$: _matrix failure shear_,
* if $`F_{\parallel,i} \leq F_{\perp,i}`$ and $`F_{\perp,i} > F_{\perp\parallel,i}`$ with $`\sigma_{\perp,i} \geq 0`$: _matrix failure tension_,
* if $`F_{\parallel,i} \leq F_{\perp,i}`$ and $`F_{\perp,i} > F_{\perp\parallel,i}`$ with $`\sigma_{\perp,i} < 0`$: _matrix failure compression_,
* if $`F_{\parallel,i} \leq F_{\perp,i}`$ and $`F_{\perp,i} \leq F_{\perp\parallel,i}`$: _matrix failure shear_.

The total reserve factor for layer $i$ is finally determined as:

```math
F_{i} = \frac{1}{\sqrt[m]{F_{\parallel,i} + F_{\perp,i} + F_{\perp\parallel,i}}} \ .
```

## Output values

As results, both the failure mode and the total reserve factor are given as output for each layer $i$.


<a id="1">[1]</a> *R.G. Cuntze*.
**Efficient 3d and 2d failure conditions for ud laminae and their application within the verification of the laminate design**.
Composites Science and Technology, 66:1081-1096, 2006. [![DOI:10.1016/j.compscitech.2004.12.046](https://zenodo.org/badge/DOI/10.1016/j.compscitech.2004.12.046.svg)](https://doi.org/10.1016/j.compscitech.2004.12.046)

<a id="2">[2]</a> *R.G. Cuntze and A. Freund*.
**The predictive capability of failure mode concept-based strength criteria for multidirectional laminates**.
Composites Science and Technology, 64:343-377, 2004. [![DOI:10.1016/S0266-3538(03)00218-5](https://zenodo.org/badge/DOI/10.1016/S0266-3538(03)00218-5.svg)](https://doi.org/10.1016/S0266-3538(03)00218-5)
