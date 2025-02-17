## General

This module allows to perform a last ply failure analysis, as described in the respective [[theory section|Last ply failure analysis]]. Its usage is described in the following sections.

## Structure

The figure below gives an overview of the user interface of the last ply failure analysis module. The individual items marked in red are explained below.

[[images/last-ply-failure-analysis_module.png|Last ply failure analysis module]]

### 1 - Input data

Section forces and moments can be specified as loads. According to [[Classical Laminate Theory]], the following applies to mechanical loads and distortions

```math
{\left(\begin{array}
  \ \underline{n} \\
  \underline{m}
\end{array}\right)}_{mech} = 
\left[\begin{array}
  \ \mathbf{A} & \mathbf{B} \\
  \mathbf{B} & \mathbf{D}
\end{array}\right]
\left(\begin{array}
  \ \underline{\varepsilon} \\
  \underline{\kappa}
\end{array}\right)
```

As detailed in the [[theory section|Last ply failure analysis]], the loads are interpreted as ultimate loads (UL).

### 2 - Calculate button

Pressing the Calculate button runs the [[last ply failure analysis|Last ply failure analysis]].

It shall be noted that the results are not updated automatically if the input data is changed. In this case, the result views will be initialized without data and a new calculation has to be performed by pressing the Calculate button.

### 3 - Expert section

The expert section allows to define settings for advanced users.

In this section it is possible to define

* the ultimate load factor $`j_{A}`$ (default: 1.0),
* the degradation factor $`f_{deg}`$ used for degradation of stiffness properties in case of matrix or fiber failure (default: 1.0E-6),
* the maximum allowable strain $`\varepsilon_{Allow}`$ (default: 0.003).

As an additional option, the checkbox _reduce all stiffnesses on fibre failure_ allows to (de)activate the reduction of all stiffnesses on fiber failure. If this option is active, all stiffness values are degraded in case of a fiber failure. This leads to rather conservative results regarding the last ply failure analysis and is therefore set as the default option in eLamX². Details are explained in the [[theory section|Last-ply-failure-analysis#ix---degradation-of-stiffnesses-due-to-fiber-failure]].

### 4 - Results

The results of the last ply failure analysis are shown in the views and diagrams explained below.

#### 4a - Overview of iteration results

This section gives information on the results of the present iteration. The following information is given:

* Iteration number: number of the current iteration (starting from zero for the iteration with a pristine laminate).
* Layer number: layer number with minimum reserve factor of current iteration (see details on $`j_{crit}`$ in [[theory section|Last-ply-failure-analysis#iii---result-of-clt-analysis]]).
* RF<sub>iteration</sub>: mimimum reserve factor of current iteration (see details on $`RF_{min,i}`$ in [[theory section|Last-ply-failure-analysis#iii---result-of-clt-analysis]]).
* Failure type: type of failure related to minimum reserve factor of current iteration, abbreviated (FF: fiber failure, IFF: inter-fiber failure, GMF: general material failure - see notes in [[theory section|Last-ply-failure-analysis#vi---determination-of-failure-type]]).

#### 4b - Minimum reserve factor over iteration number

In this section, a chart view shows the development of the minimum reserve factor RF<sub>iteration</sub> (see details on $`RF_{min,i}`$ in [[theory section|Last-ply-failure-analysis#iii---result-of-clt-analysis]]) over the iteration number. As noted [above](#4a---overview-of-iteration-results), the iteration number starts from zero for the first iteration with a pristine laminate.

The currently selected iteration with details given in the [overview of iteration results](#4a---overview-of-iteration-results) is marked by a red dot in the chart.

#### 4c - Tabular view of layer information

In the result table, details on the selected iteration are given on layer level in the local UD coordinate system. For each layer, the following information is given:

* layer number,
* layer name,
* angle,
* $`z`$-coordinate of midsurface,
* $`z`$-coordinate of top and bottom,
* stress in fiber direction $`\sigma_{\parallel}`$ at top ad bottom,
* stress perpendicular to fiber direction $`\sigma_{\perp}`$ at top ad bottom,
* shear stress $`\tau_{\parallel\perp}`$ at top ad bottom,
* failure criterion,
* minimum reserve factor of layer $`RF_{min}`$ at top and bottom,
* failure type of layer at top and bottom.

The rows of layers which are failed up to the current iteration are highlighted in red or orange. The meaning of the coloring scheme used is explained below.

##### Coloring scheme for row highlighting

For visualizing the failed layers in each iteration, the table rows of failed layers are highlighted red or orange.

Red color is used for fiber failure, orange color for matrix failure. Hereby, the first failure experienced by the layer is relevant. Different red and orange tones are used for visual separation of the layer rows and have no further meaning.

In the following, some examples are shown:

_Layer 1 failed due to fiber failure_

[[images/last-ply-failure-analysis_fiber_failure_1.png|Table coloring: fiber failure of layer 1]]

_Layer 1, 4 and 5 failed due to fiber failure; layer 2 failed due to matrix failure_

[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_2.png|Table coloring: fiber failure of layer 1, 4 and 5; matrix failure of layer 2]]

_All layers failed: layer 1, 4, 5 and 8 due to fiber failure; layer 2, 3, 6 and 7 due to matrix failure (first failure mode)_
_Layer 1 failed due to fiber failure_

[[images/last-ply-failure-analysis_fiber_failure_1.png|Table coloring: fiber failure of layer 1]]

_Layer 1, 4 and 5 failed due to fiber failure; layer 2 failed due to matrix failure_

[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_2.png|Table coloring: fiber failure of layer 1, 4 and 5; matrix failure of layer 2]]

_All fibers failed: layer 1, 4, 5 and 8 due to fiber failure; layer 2, 3, 6 and 7 due to matrix failure (first failure mode)_

[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_3.png|Table coloring: fiber failure of layer 1, 4, 5 and 8; matrix failure of layer 2, 3, 6 and 7]]
[[images/last-ply-failure-analysis_fiber_failure+matrix_failure_3.png|Table coloring: fiber failure of layer 1, 4, 5 and 8; matrix failure of layer 2, 3, 6 and 7]]

#### 4d - Button for previous iteration number

By pressing this button, the results of the previous iteration number will be shown.

#### 4e - Button for next iteration number

By pressing this button, the results of the next iteration number will be shown.
