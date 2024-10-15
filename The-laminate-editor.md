## General

The laminate editor is opened automatically when a new laminate is created. If you want to open the laminate editor manually, you can do this by double-clicking on the desired laminate or by right-clicking on the laminate and selecting “Edit”.

The numbering/listing of the individual layers and the global coordinate system are generally related as follows:

1st layer
2nd layer
3rd layer
4th layer +z

---------------------Referenzebene

5th layer -z
6th layer
7th layer
8th layer

## Structure

[[images/laminateditor.png|Main window]]

### 1 - Laminate structure

In the center of the laminate editor, the assembled laminate or its individual layers including all layer information (name, angle, thickness, material, failure criterion) is displayed in tabular form. All cells in the table can be edited so that adjustments can be made directly in the row of the corresponding layer. 

Individual layers can be selected using the mouse and then moved in the laminate structure. This is also possible with several layers (using the SRTG or SHIFT key when marking the layers).

Further editing or information functions can be used by right-clicking on the relevant layer. In this way  
* the stiffness matrix $\mathbf{Q}$ and the compliance matrix $\mathbf{S}$ of the individual layer can be displayed in the local and global coordinate system,
* a selection of layers can be added n times to the previous structure,
* the selected layers can be deleted.

If several layers are selected, they can all be edited together via the properties window.

### 2 - Properties of a composite layer

In this window area, new individual layers are defined via a name, the material, the failure criterion, the thickness and the angle. This layer can be added at the end by pressing the Enter key or the “Add” button. The cursor immediately jumps back to the angle field so that a layer with the same properties except for the angle can be created and only the angle is changed. At the end, simply press Enter to create the layer.

### 3 - Symmetry options

Due to the lack of coupling between membrane and bending properties, symmetrical laminates are often used in practice. These are laminates that have the same structure in the positive and negative thickness directions when viewed from the center plane. To facilitate the creation of such laminates, two checkboxes can be used to select the creation of a symmetrical laminate with or without a center layer. If the first option is selected, the laminate created so far is mirrored on the last layer created, whereby the center plane of this layer also marks the center plane of the resulting symmetrical laminate. When creating a symmetrical laminate without a center layer, all previously created layers are mirrored. In this case, the symmetry plane lies between the two middle layers.

The properties of the individual layers can only be edited for those layers that are created before mirroring. The option to create a symmetrical laminate can be deselected by clicking on the desired option again.

### 4 - Edit laminate structure

The laminate structure entered can be modified using these buttons. The buttons are explained below.

[images/loop.png]] - Invert stack: The order of the laminate layers is inverted. For symmetrical laminates, this only applies to the part above the symmetry plane.

[[images/rotate_16.png]] - Rotate the entire laminate: The button can be used to rotate the entire laminate by a specific angle (-90° ≤ angle ≤ 90°).

[[images/bottom.png]] - Add selected layers: Adds all selected layers in the desired number again at the end of the laminate or at the symmetry plane.

### 5 - Laminate information

This section of the window provides some information about the laminate.