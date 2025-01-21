## General

The natural frequency analysis module of eLamX² allows to calculate the natural frequencies and mode shapes of a flat plate made of given laminates ([[1]](#1), [[2]](#2), [[3]](#3)). Due to the approaches used, the calculations only provide correct results for symmetrical laminates. They are based on the principle of virtual displacements using global trial functions by means of a Ritz approach. It is also possible to add stiffening elements to the panel. Based on the laminate defined in the main menu of eLamX², the $\mathbf{ABD}$ matrix of the composite is automatically calculated when the module is initiated. During this process, the system checks whether the laminate has a symmetric layup. In this, the coupling stiffness matrix $\mathbf{B}$ consists only of zeros. If this is not the case, a warning message is issued.

Due to the assumed symmetry of the laminate, the calculations in the natural frequency analysis module of eLamX² are based exclusively on the bending stiffness matrix $\mathbf{D}$ of the composite.

In contrast to many other modules in eLamX², it is necessary to enter the density of all materials used to determine the inertias.

## Structure

[[images/frequency_module.png|Module Natural Frequency Analysis]]

The model variables are entered separately for the panel made of the defined laminate and the additionally applied stiffening elements. It basically corresponds to that of the [stability module](Stability-module) and the [deformation module](Deformation-module).

[[images/frequency_input_general.png|Input general]] [[images/frequency_input_stiffener.png|Input Stiffener]]

First, a flat rectangular panel is modeled using the specified laminate by defining its length and width. The desired boundary conditions must then be specified. The default setting is a simple support on all sides. In addition, further boundary conditions can be selected by clicking on the drop-down menu, which are indicated by corresponding symbols.

* SS - simple support on both sides
* CC - fixed clamping on both sides
* CF - fixed clamping on one side and free support on one side
* FF - free bearing on both sides
* SC - simple support on one side and fixed clamping on one side
* SF - simple support on one side and free support on one side

In principle, any combination of boundary conditions can be calculated with the natural frequency analysis module of eLamX². The number of terms used in the trial functions can be specified individually for $x$- and $y$-direction, accounting for plates with high aspect ratio. To ensure sufficient calculation accuracy, it should not be set too low, but it has a significant influence on the calculation time for higher values. The number of calculated natural frequencies and shapes is also linked to the set number of terms. The number of terms used should be selected so that it is greater than the larger value of the aspect ratio length/width or width/length.

Stiffeners can be added. These are modeled as one-dimensional isotropic Bernoulli beams and therefore take bending and torsional stiffness into account. The supporting influence of any stringer flanges is not taken into account. According to the model concept used, the centers of gravity of the stringer cross-sections are located in the center or symmetry plane of the plate.

### 2 - D matrix options

Analoguous to the [stability module](Stability-module#d-matrix-options), the dropbox _D matrix options_ allows to set various options regarding the bending stiffness matrix $\mathbf{D}$ of the composite used in the numerical stability analysis. Currently, three options are implemented. The actual matrix used can be shown by pressing the button _Show matrix_.

#### Original

With the option _Original_, the original bending stiffness matrix $\mathbf{D}$ is used without further modifications. In this case, a warning message will occur in case of an asymmetrical laminate.

#### neglect $D_{16}$, $D_{26}$

To ensure closed-form analytical solutions, orthotropic or quasiorthotropic material behavior is assumed in many calculation methods and literature. In these methods, the influence of the bending-drilling coupling through the terms $D_{16}$ and $D_{26}$ of the bending stiffness matrix $\mathbf{D}$ is therefore not taken into account. In order to make the results of eLamX² comparable with those of the relevant literature, this option allows to neglect the aforementioned components in eLamX². This also makes it possible to estimate the influence of the anisotropic properties of a laminate and to make a statement about the usefulness of neglecting the terms mentioned. With this option, a warning message will occur in case of an asymmetrical laminate.

#### $\widetilde{D}$ approximation

With this option, the bending stiffness matrix $\mathbf{D}$ will be replaced by the approximation $\widetilde{\mathbf{D}}$:

```math
\widetilde{\mathbf{D}} = \mathbf{D} - \mathbf{B} \mathbf{A}^{-1} \mathbf{B} \ .
```

This option allows to treat asymmetrical laminates with an approximate solution. For symmetric laminates, the option has no effect compared to the _Original_ option, as $`\widetilde{\mathbf{D}} = \mathbf{D}`$ due to $`\mathbf{B} = 0`$.

### 3 - Calculate button

Pressing the Calculate button provides the natural frequencies and mode shapes of the model.

In the case of an asymmetrical laminate structure, the following warning message is displayed, unless the option for using the $\widetilde{D}$ approximation has been chosen.

[[images/warning_asymmetrical.png]]

Despite the warning message, the natural frequency analysis module of eLamX² can also be initiated for asymmetrical laminates. In this case, the user is responsible for checking the meaningfulness of the results. The graphical user interface has the appearance shown below.

In addition, a warning is displayed if the density of one of the materials used is not greater than 0.0.

[[images/warning_missing_density.png]]

### 4 - Result output

The results of the calculations with the natural frequency analysis module of eLamX² are natural frequencies and eigenvectors. First, the smallest natural frequency of the plate under consideration is output.

In addition to the specification of the lowest natural frequency, a sorted output of all calculated natural frequencies of the plate is provided. The graphical output of the corresponding eigenmode is controlled via the combo box shown.

It is also possible to specify the scaling of the resulting deflection of the mode shapes in their graphical output. By default, this value is one. This corresponds to the normalization of the deflection to the maximum value occurring in the plate.

It is also possible to animate the mode shape and display the vibration behavior visually.

### 5 - Graphical eigenmode output

In addition to the numerical output of the natural frequencies, the resulting mode shape for the selected natural frequency is displayed graphically.

The representation is three-dimensional according to the Cartesian coordinate system shown. Here x and y denote the axes of the plate plane. The z-axis points in the thickness direction of the laminate. The stiffening elements are shown in gray. In the graphical output, the stiffeners are positioned as shown in the model. Their center of gravity is in the middle plane of the panel. The model can be moved, rotated and zoomed to any position by holding down the mouse buttons.

[[images/maus_links.png]] - Rotate

[[images/maus_mitte.png]] - Zoom

[[images/maus_rechts.png]] - Move

### 6 - View options

These buttons can be used to edit the view of the rectangular plate's inherent shapes. The top three buttons can be used to display the three planes of the three-dimensional Cartesian coordinate system. In addition, an isometric display and an adaptation of the display of the bulge shapes to the existing window size are possible.

[[images/x-y.png]] - View of the x-y plane

[[images/x-z.png]] - View of the x-z plane

[[images/y-z.png]] - View of the y-z plane

[[images/diag.png]] - Isometric representation

[[images/fit.png]] - Adaptation to window size

[[images/legend24.png]] - Show the legend or information box

## Definition of stiffening elements

[[images/stiffener_assistant_1.png|Stiffener assistant 1]]

The stiffening wizard is used to define stiffening elements. You must first select the cross-section of the stiffener. The following cross-sections are available for this:

[[images/FreieEingabeVersteifung.png]] - Arbitrary stiffener cross-section by defining the modulus of elasticity E, the second-order moment of inertia I, shear modulus G and torsional area moment J

[[images/IVersteifung.png]] - I-cross-section defined by height, width, modulus of elasticity E and shear modulus G

[[images/TVersteifung.png]] - T-cross-section defined by base height, base width, web height, web width, modulus of elasticity E and shear modulus G

The further modeling of the stiffening elements depends on the respective type. 

[[images/stiffener_assistant_2.png|Stiffening assistant 2]]

[[images/stiffener_assistant_3.png|Stiffening assistant 3]]

In general, the direction of the stiffener must be specified. The orientation indicates the axis of the plate to which the stiffening element should run parallel. In addition to the mechanical and geometric characteristics of the stiffening elements, their position must also be specified. This value is absolute and therefore not linked to the size of the plate. They refer to the coordinate system shown in the 3D view. If the dimensions of the plate are changed, the position of the stiffening elements remains constant. Only arrangements of stiffening elements within the plate geometry make sense. If stringers are nevertheless defined outside the plate boundaries, these are initially displayed in the table of stiffening elements and in the 3D view, but are not taken into account during the calculation.

It is possible to subsequently change the position, direction or the entered data within the table display or the properties window in the main window. Right-click on the stiffener to edit, copy or delete it.

If a stiffener without torsional stiffness is to be modeled, this is done by setting G, J or both to zero. Each stiffening element can have different material and geometry parameters.

<a id="1">[1]</a> *J.N. Reddy*.
**Mechanics of Laminated Composite Plates and Shells- Theory and Analysis**.
CRC Press, Boca Raton, 2. auflage edition, 2003.

<a id="2">[2]</a> *A. Dorl*.
**Entwicklung eines Moduls zur Berechnung der Eigenfrequenzen von Faserverbundplatten und-schalen für das Programm eLamX**.
ILR-LFT G 12-12, Technische Universität Dresden, April 2013.

<a id="3">[3]</a> *A. Hauffe*.
**Neue Methode zur schnellen Beulberechnung von geschichteten Platten**.
ILR-LFT 09-13IR, Technische Universität Dresden, July 2009.
