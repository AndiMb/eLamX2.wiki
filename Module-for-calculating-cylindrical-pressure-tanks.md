## General

The module for calculating cylindrical pressure tanks is used to estimate the strength or optimize the layer structure of circular cylindrical shell surfaces that are loaded in the axial and radial direction as a result of internal pressure. The desired pressure and the radius of the circular cylinder must be specified for the calculation. The radius can be the inner or outer radius or the mean radius.

## Theory

All calculations are based on classical laminate theory and the boiler formula. The following equations are used to calculate the loads $$$$

```math
\begin{align}
  n_x & = \frac{p \bar r}{2} \\ 
  n_y & = p \bar r \\ 
  n_{xy} & = 0 \ .
\end{align}
```

The mean radius required for this can be determined from the specified radius and the thickness of the laminate under consideration. For example, if the outer radius $r_a$ is specified, the mean radius is calculated using the laminate thickness $t_{laminate}$ by

```math
\bar r = r_a - \frac{t_{laminate}}{2} \ .
```

For the calculation using classical laminate theory, the curvatures are set to zero due to the rotational symmetry

```math
\kappa_{x} = \kappa_{y} = \kappa_{xy} = 0 \ .
```

Thus, the strains $\epsilon_x$, $\epsilon_y$ and $\epsilon_{xy}$ and the moment fluxes $m_x$, $m_y$ and $m_{xy}$ of the laminate center surface are calculated.

```math
\begin{equation}
 \left(
  \begin{array}{c}
     n_x \\
     n_y \\
     0 \\
     m_x \\
     m_y \\
     m_{xy} \\
  \end{array}
 \right) =
 \left[
  \begin{array}{ccc}
     A_{11} & A_{12} & A_{13} & B_{11} & B_{12} & B_{13} \\
     A_{21} & A_{22} & A_{23} & B_{21} & B_{22} & B_{23} \\
     A_{31} & A_{32} & A_{33} & B_{31} & B_{32} & B_{33} \\
     B_{11} & B_{12} & B_{13} & D_{11} & D_{12} & D_{13} \\
     B_{21} & B_{22} & B_{23} & D_{21} & D_{22} & D_{23} \\
     B_{31} & B_{32} & B_{33} & D_{31} & D_{32} & D_{33} \\
  \end{array}
 \right]
 \left(
  \begin{array}{c}
     \epsilon_{x} \\
     \epsilon_{y} \\
     \gamma_{xy} \\
     0 \\
     0 \\
     0
  \end{array}
 \right) \ .
\end{equation}
```

To calculate the ply strains, a correction is made to calculate the strain in the circumferential direction so that even small ratios of radius to laminate thickness can be taken into account.

```math
\begin{align}
  w & = \epsilon_y \bar r \\
  \epsilon^*_y & = \frac{w}{\bar r + z}
\end{align}
```

Note that the $ABD$ matrix of the plane laminate is used. This means that a higher proportion of outer layers of a curved laminate in the overall stiffness in the axial direction is not taken into account.

## Structure

[[images/zylinderfoermigen_Drucktanks.png|Main window]]

### 1 - Input sizes

The model sizes are entered for radius, radius type and pressure.

### 2 - Layer sizes in the local fiber coordinate system

After a calculation, the stresses or strains of the cylindrical pressure tank are calculated in this part of the window, depending on the selection.
