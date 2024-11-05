## General

## Structure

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

### 2 - Calculate button

Pressing the Calculate button runs the [[last ply failure analysis|Last ply failure analysis]].

It shall be noted that the results are not updated automatically if the input data is changed. In this case, the result views will be initialized without data and a new calculation has to be performed by pressing the Calculate button.

### 3 - Expert section

The expert section allows to define settings for advanced users.

In this section it is possible to define

* the ultimate load factor $`j_{A}`$ (default: 1.0),
* the degradation factor $`f_{deg}`$ used for degradation of stiffness properties in case of matrix or fiber failure (default: 1.0E-6),
* the maximum allowable strain $`\varepsilon_{Allow}`$ (default: 0.003).

As an additional option, the checkbox _reduce all stiffnesses on fibre failure_ allows to (de)activate the reduction of all stiffnesses on fiber failure. If this option is active, all stiffness values are degraded in case of a fiber failure. This leads to rather conservative results regarding the last ply failure analysis and is therefore set as the default option in eLamX².

### 4 - Results
