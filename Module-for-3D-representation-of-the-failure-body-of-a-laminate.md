## General

There are no closed-form analytical solutions for calculating the failure loads of multidimensionally loaded fiber composite laminates. Therefore, empirical and semi-empirical models have been developed over time, which attempt to describe the failure of such composites. Some of the failure models differ greatly in their approaches.

In the module implemented in eLamX² for displaying the failure bodies of laminates, it is possible to display the earliest failure mode, the first occurrence of intermediate fiber breaks, of each layer of a self-assembled laminate with arbitrary strengths and the failure body for the occurrence of fiber breakage. To calculate the failure bodies, all parts of the stiffness matrix $\mathbf{A}$, $\mathbf{B}$ and $\mathbf{D}$ are considered.

## Structure

[[images/versagenskoerper_laminat.png|Failure body of the laminate]]

### 1 - Selection of the failure type

At this point, you can select whether the failure body should be calculated for the first intermediate fiber break or the first fiber break. 

In the case of the intermediate fiber break, the point at which the first reserve factor is 1 is used for each combination of $n_x$, $n_y$ and $n_{xy}$. This therefore also includes the fiber break and can be understood as a linear calculation.

In the case of fiber breakage, the calculation is iterative. The first step is the same as in the case of intermediate fiber breakage. If the failure criterion now allows a distinction to be made between fiber breakage and intermediate fiber breakage, the following stiffness properties are adjusted as follows for the affected layers in the case of intermediate fiber breakage:

* $E_{\perp} = 0.0$,
* $\nu_{\parallel \perp} = 0.0$,
* $G_{\parallel \perp} = 0.0$.

The ABD matrix is then recalculated and the process starts again until the first fiber break occurs. In addition, the iteration is also aborted if a zero element occurs on the main diagonal of the ABD matrix.

### 2 - Display

When this button is pressed, the failure body is calculated and then displayed.

### 3 - Legend

This table provides an overview of the laminate structure and shows the colors of the individual layers. This allows the areas of the failure body to be assigned to the individual layers. If several layers fail at the same time, rounding errors determine the color representation.

### 4 - three-dimensional representation of the failure body

The three-dimensional representation of the failure body is shown here. The boundary surfaces are displayed in color, whereby each color is assigned to a layer in the laminate. The representation is in $n_x$ - $n_y$ - $n_{xy}$ space, as stresses are not defined over the entire laminate thickness.

### 5 - View options

These buttons can be used to edit the view of the failure body.

[[images/x-y.png]] - View of the x-y plane

[[images/x-z.png]] - View of the x-z plane

[[images/y-z.png]] - View of the y-z plane

[[images/diag.png]] - Isometric representation

[[images/fit.png]] - Adaptation to window size

## Notes on raw data export

When exporting raw data, the surface of the failure body is exported as a quadrilateral element. The file has the following structure:

Line 1 Heading

Line 2 Coordinates 1st point 1st element

Line 3 Coordinates 2nd point 1st element

Line 4 Coordinates 3rd point 1st element

Line 5 Coordinates 4th point 1st element

Line 6 Coordinates 1st point 2nd element

Line 7 Coordinates 2nd point 2nd element

Line 8 Coordinates 3rd point 2nd element

Line 9 Coordinates 4th point 2nd element

...