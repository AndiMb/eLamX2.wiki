## Units

Input data, for example layer stiffnesses, strengths or loads, are required for the use of eLamX². eLamX² works independently of unit systems. The user must ensure that the data entered originates from a common, consistent system of units, such as the SI or imperial system of units. The following table lists some common consistent unit systems.

|   Value         |   SI      |   CGS      |   MPA         |   BFT        |   BIN                   |
| --------------- | --------- | ---------- | ------------- | ------------ | ----------------------- |
| Mass            | [kg]      | [g]        | [ton]         | [slug]       | ([lbf][sec]²)/[in]      |
| Length          | [m]       | [cm]       | [mm]          | [ft]         | [in]                    |
| Time            | [s]       | [s]        | [s]           | [sec]        | [sec]                   |
| Temperature     | [K]       | [K]        | [K]           | [°R]         | [°R]                    |
| Velocity        | [m]/[s]   | [cm]/[s]   | [mm]/[s]      | [ft]/[sec]   | [in]/[sec]              |
| Acceleration    | [m]/[s]²  | [cm]/[s]²  | [mm]/[s]²     | [ft]/[sec]²  | [in]/[sec]²             |
| Force           | [N]       | [dyn]      | [N]           | [lbf]        | [lbf]                   |
| Moment          | [N] [m]   | [dyn] [cm] | [N] [mm]      | [ft] [lbf]   | [in] [lbf]              |
| Pressure        | [Pa]      | [Ba]       | [MPa]         | [lbf]/[ft]²  | [psi]                   |
| Density         | [kg]/[m]³ | [g]/[cm]³  | [ton]/[mm]³   | [slug]/[ft]³ | ([lbf][sec]²/[in])/[in]³|
| Energy          | [J]       | [erg]      | [mJ]          | [ft]/[lbf]   | [in]/[lbf]              |

The units specified in the tooltips correspond to the MPA system. Results of calculations are given in the unit derived from the unit system used.

### Units of input and output values in MPA system

In the following table, the units of eLamX² input and output values are exemplified for the MPA system.

|   Quantity                    |   Symbol   |   Unit according to MPA system |
| ----------------------------- | ---------- | ------------------------------ |
| Elastic modulus               | $E$        | [MPA]                          |
| Shear modulus                 | $G$        | [MPA]                          |
| Posson's ratio                | $\nu$      | [-]                            |
| Thermal expansion coefficient | $\alpha$   | 1/[K]                          |
| Hygral expansion coefficient  | $\beta$    | [-]                            |
| Section force                 | $n$        | [N]/[mm]                       |
| Section moment                | $m$        | [N]                            |
| Temperature difference        | $\Delta T$ | [K]                            |
| Humidity difference           | $\Delta c$ | [%]                            |
| A-matrix entries              | $A_{ij}$   | [N]/[mm]                       |
| B-matrix entries              | $B_{ij}$   | [N]                            |
| D-matrix entries              | $C_{ij}$   | [N][mm]                        |

## Coordinate systems

The direction-dependent properties of fiber composites make it necessary to define coordinate systems. Two coordinate systems are used within eLamX². The properties of the individual unidirectional layer are marked with the indices &#8741; and &#10178; and form the local coordinate system. The symbols reflect the properties along and across the fiber direction of the individual layer. All variables relating to the overall composite are given the directional indices _x_ and _y_. Here _x_ stands for the 0° direction and _y_ for the 90° direction of the global coordinate system of the multilayer composite.

## Transverse contraction numbers

In which order (German or Anglo-Saxon) is the transverse contraction number indexed?

The first index of the transverse contraction number indicates the direction of loading, the second index shows the direction in which the transverse contraction acts. Thus $\nu_{\parallel \perp}$ is the larger of the two transverse contraction numbers and the following applies

$$E_{\parallel} \nu_{\perp \parallel} = E_{\perp} \nu_{\parallel \perp}$$