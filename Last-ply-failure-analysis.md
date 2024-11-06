## Background

The last ply failure analysis allows to perform a degradation analysis by successive [[Classical Laminate Theory]] calculations. Target is to evaluate the potential residual strength of a laminate after failure of individual layers.

## Analysis process

The general procedure is shown in the flowchart below.

Based on this, the iterative analysis process is explained in the following. Hereby, the flowchart is referred by roman numerals given in green dots.

[[images/Last_Ply_Failure_Analysis_Flowchart.png|Last ply failure analysis flowchart]]

### I - Input data

Aim of the last ply failure analysis is to determine the strength of a laminate after squential failure of individual plies. Therefore, a laminate and a load case is required as input data. Additionally, optional settings can be defined, as explained in the following.

#### Required input

In order to perform a last ply failure analysis, a laminate has to be defined. For full functionality, a failure criterion allowing to distinguish between failure modes shall be used. A suggested option is the [[Failure Mode Concept (FMC) criterion]].

Furthermore, a load case has to be defined by section forces and moments:

```math
\left[\begin{array}{c}
  n_x \\
  n_y \\
  n_{xy} \\
  m_x \\
  m_y \\
  m_{xy}
\end{array}
\right] \ .
```

#### Optional input

As optional inputs, the following parameters and settings can be defined:

* Ultimate load factor $`j_{A}`$ (default: 1.0),
* Degradation factor $`f_{deg}`$ (default: 1.0E-6),
* Maximum allowable strain $`\varepsilon_{Allow}`$ (default: 0.003),
* Option, if all stiffness values are degraded on fiber failure (default: true).

### II - Iterative CLT analysis

Based on the laminate and load case defined, an iterative [[CLT|Classical Laminate Theory]] analysis is peformed. For the first itertation ($`i = 0`$), the pristine laminate is assumed. For subsequent iterations ($`i \geq 1`$), the laminate may be degraded due to preceeding failure, as explained below.

### III - Result of CLT analysis

From each [[CLT|Classical Laminate Theory]] analysis $`i`$, the following results are used for the failure evaluation and the determination of resulting reserve factors:

* Minimum reserve factor $`RF_{min,i}`$ at the critical layer $`j_{crit}`$, determined as the minimum  over all layers $`j`$ $`\left(RF_{min,i} = RF_{j_{crit}} = \min\limits_{j} \left(RF_{j}\right)\right)`$.
* Maximum absolute strain $`\varepsilon_{Abs,i}`$ determined as the maximum strain in fiber direction over all layers $`j`$, taking the top and bottom of the layer into account: $`\varepsilon_{Abs,i} = \max\left(\left\vert \max\limits_{j} \left\vert \varepsilon_{\parallel,j}^{top} \right\vert \right\vert, \left\vert \max\limits_{j} \left\vert \varepsilon_{\parallel,j}^{bottom} \right\vert \right\vert\right)`$.

### IV - Stopping criterion

The iterative CLT analysis is stopped on basis of the following stopping criteria.

1. The 


### V - Strain reserve factor


### VI - Determination of failure type


### VII - Reserve factor on first fiber failure


### VIII - Reserve factor on first inter-fiber failure


### IX - Degradation of stiffnesses due to fiber failure


### X - Degradation of stiffnesses due to inter-fiber failure


### XI - Exceedance factor


### XII - End of last ply failure analysis

