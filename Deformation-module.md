## General

The deformation module is used to calculate the deformations and the resulting stresses of flat panels due to loading perpendicular to the panel plane ([[1]](#1), [[2]](#2), [[3]](#3)). As with the modulus of stability, the calculations only provide correct results for symmetrical laminates due to the approaches used. The mechanical behavior of the panel is illustrated using the same approach functions as in the consideration of the stability behavior. It is possible to add stiffening elements to the panel. In the current version, a constant surface load can be applied to the entire area of the panel or point loads can be applied to the panel. These loads can also be combined.

Due to the assumed symmetry of the laminate, the calculations in the deformation modulus of eLamX² are based exclusively on the bending stiffness matrix $D$ of the composite.

## Structure

[[images/deformation_window.png|Deformation window]]

### 1 - Input variables

The model sizes are entered separately for the panel made of the defined laminate and the additionally applied stiffening elements.

[[images/deformation_input_general.png|Input general]] [[images/deformation_inputstiffener.png|Input stiffener]]

First, a flat rectangular panel is modeled from the specified laminate by specifying the length and width. The desired boundary conditions must then be specified. The default setting is for the panel to be hinged on all sides. In addition, further boundary conditions can be selected by clicking on the drop-down menu, which are indicated by corresponding symbols. The normal loads acting on the plate must be specified below. A combination of loads is possible, which can be defined in the load dialog.

In the current version of eLamX², point loads and constant surface loads can be defined as loads on the plate. 

[[images/deformation_input_load_type.png|Input load type]]

The load is applied exclusively to the plate. Any stiffening elements applied have no influence on the load definition. The effective direction of the load corresponds to the orientation of the z-axis. A positive load acts in the positive z-direction, a negative load in the negative z-direction. It should be noted at this point that the underlying calculation approach is based on the assumptions of Kirchhoff's plate theory. Small deflections and corresponding loads are therefore assumed. A load position corresponding to the plate coordinate system must be specified for the point load.

[[images/deformation_input_load_data.png|Input load data]]

The position specification is absolute with its origin ($`x = 0`$, $`y = 0`$) at the center of the plate. Incorrect entries, for example load application positions outside the plate area, are not yet intercepted.

The surface load acts constantly on the entire panel area. The force to be specified corresponds to the force per unit area. As in the stability module, the scoring method is used to calculate the deformation of the plate by using global approach functions. Increasing the number of terms to be specified for the approach functions increases the accuracy, but also the calculation time. To ensure sufficient calculation accuracy, the number of terms should not be set too low. The number of terms used should be selected so that it is greater than the larger value of the aspect ratio length/width or width/length.

The calculations are performed with consideration of the bending-drilling coupling within the laminate.

The loads can be edited, copied or deleted by right-clicking on the corresponding load.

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

Pressing the Calculate button starts the calculation within the deformation module. Before the calculation, the ABD matrix of the defined laminate is automatically calculated and checked to see whether the laminate is symmetrical with respect to the center plane. In the case of an asymmetrical laminate structure, the following warning message is displayed, unless the option for using the $\widetilde{D}$ approximation has been chosen.

[[images/warning_asymmetrical.png]]

Despite the warning message, the deformation module of eLamX² can also be called up for asymmetrical laminates. In this case, the user is responsible for checking the meaningfulness of the results.

### 4 - Result output

The minimum and maximum deflection of the plate are given as standard as the result of the calculations with the eLamX² deformation module. Using the selection list shown
further results will be made available for display in future versions of eLamX².

It is also possible to specify a scaling factor for the deflection in the graphical output. By default, this value is one. This corresponds to the normalization to the
maximum value occurring in the plate.

### 5 - Graphical result output

In addition to the numerical output, the selected result is displayed graphically. The display is three-dimensional according to the Cartesian coordinate system shown.
Here x and y denote the axes of the plate plane. The z-axis points in the thickness direction of the laminate. The stiffening elements are shown in gray. In the graphical output, the stiffeners are positioned as shown in the model. Their center of gravity is in the middle plane of the panel.
The deflection is displayed in colors ranging from red to blue. The color red indicates the largest deflection in the positive z-direction and blue the largest deflection in the negative z-direction. This results in different color distributions depending on the direction of the applied load.

The model can be moved, rotated and zoomed to any position by holding down the mouse buttons.

[[images/maus_links.png]] - Turning

[[images/maus_mitte.png]] - Zoom

[[images/maus_rechts.png]] - Move

### 6 - View options

These buttons can be used to edit the result view of the rectangular plate. The top three buttons can be used to display the three planes of the three-dimensional Cartesian coordinate system. In addition, an isometric display and an adjustment of the display to the existing window size are possible.

[[images/x-y.png]] - View of the x-y plane

[[images/x-z.png]] - View of the x-z plane

[[images/y-z.png]] - View of the y-z plane

[[images/diag.png]] - Isometric representation

[[images/fit.png]] - Adaptation to window size

[[images/force.png]] - Display of the acting forces

[[images/legend24.png]] - Show the legend or information box

## Definition of stiffening elements

[[images/stiffener_assistant_1.png|Stiffener assistant 1]]

The stiffening wizard is used to define stiffening elements. You must first select the cross-section of the stiffener. The following cross-sections are available for this:

[[images/FreieEingabeVersteifung.png]] - Free stiffener cross-section by defining the elastic modulus E, the second-order moment of inertia I, shear modulus G and torsional area moment J

[[images/IVersteifung.png]] - I-cross-section defined by height, width, elastic modulus E and shear modulus G

[[images/TVersteifung.png]] - T-cross-section defined by flange height, flange width, web height, web width, elastic modulus E and shear modulus G

The further modeling of the stiffening elements depends on the respective type. 

[[images/stiffener_assistant_2.png|Stiffener assistant 2]]

[[images/stiffener_assistant_3.png|Stiffener assistant 3]]

In general, the direction of the reinforcement must be specified. The orientation indicates the axis of the plate to which the stiffening element should run parallel. In addition to the mechanical and geometric characteristics of the stiffening elements, their position must also be specified. This value is absolute and therefore not linked to the size of the plate. They refer to the coordinate system shown in the 3D view. If the dimensions of the plate are changed, the position of the stiffening elements remains constant. Only arrangements of stiffening elements within the plate geometry make sense. If stringers are nevertheless defined outside the plate boundaries, these are initially displayed in the table of stiffening elements and in the 3D view, but are not taken into account during the calculation.

It is possible to subsequently change the position, direction or the entered data within the table display or the properties window in the main window. Right-click on the stiffener to edit, copy or delete it.

If a stiffener without torsional stiffness is to be modeled, this is done by setting G, J or both to zero. Each stiffening element can have different material and geometry parameters.

<a id="1">[1]</a> *J.N. Reddy*.
**Mechanics of Laminated Composite Plates and Shells- Theory and Analysis**.
CRC Press, Boca Raton, 2. auflage edition, 2003.

<a id="2">[2]</a> *O. Hennig*.
**Umsetzung eines Moduls zur Beschreibung des mechanischen Verhaltens von Compositeplatten für das Programm eLamX**.
ILR –LFT G 08-07, Technische Universität Dresden, Mai 2009.

<a id="3">[3]</a> *A. Hauffe*.
**Neue Methode zur schnellen Beulberechnung von geschichteten Platten**.
ILR-LFT 09-13IR, Technische Universität Dresden, July 2009.
