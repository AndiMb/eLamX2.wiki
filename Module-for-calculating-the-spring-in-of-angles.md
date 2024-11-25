## General

The Spring-In module can be used to estimate the angular change during the curing of fiber composite components.

The following models are currently implemented in eLamX²:

* simple Radford model (equation (1) from [[1]](#1))
* extended Radford model (equation (3) from [[1]](#1))

## Structure

[[images/spring-in_module.png|SpringIn module]]

### 1 - Input variables

In this area, the general inputs are made independently of the laminate.

First, the model must be selected here and the corresponding model parameters specified. In addition, variables such as the initial angle, the initial radius, the coefficient of thermal expansion in the thickness direction $\alpha_{T,thickness}$, the base temperature or room temperature $T_{base}$ and the curing temperature $T_{curing}$ must be specified. During the calculation, it is assumed that the hardening temperature $T_{hardening}$ is cooled down to the base temperature $T_{base}$.

Finally, the direction of the laminate must be specified as the circumferential direction of the radius. It is possible to choose between the 0° and 90° direction. 

### 2 - Calculate button

Pressing the Calculate button provides the angle change and the new angle.

If the laminate is asymmetrical, the following warning message is displayed.

[[images/warning_asymmetrical.png]]

Despite the warning message, the Spring-In module of eLamX² can also be called up for asymmetrical laminates. In this case, the user is responsible for checking the plausibility of the results.

### 3 - Result output

The numerical values of the angle change and the new angle are output at this point.

### 4 - Graphical result output

The new deformed geometry and the initial geometry are displayed in this area. The display shows the real deformation.

<a id="1">[1]</a> *D. W. Radford and T. S. Rennick*.
**Separating sources of manufacturing distortion in laminated composites**.
Journal of Reinforced Plastics and Composites, 19(8):621-641, 2000. [![DOI:10.1177/073168440001900802](https://zenodo.org/badge/DOI/10.1177/073168440001900802.svg)](https://doi.org/10.1177/073168440001900802)
