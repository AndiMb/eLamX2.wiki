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

### 4 - Results
