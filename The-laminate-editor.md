## General

The laminate editor is opened automatically when a new laminate is created. If you want to open the laminate editor manually, you can do this by double-clicking on the desired laminate or by right-clicking on the laminate and selecting _Edit_.

By default, the numbering/listing of the individual layers and the global coordinate system are related as follows:

1. layer
2. layer
3. layer
4. layer +z

---------------------Reference plane

5. layer -z
6. layer
7. layer
8. layer

As detailed in section [4 - Orientation of z-axis](#4---orientation-of-z-axis), the numbering can be inverted in order to ensure layer 1 being at the most negative z-coordinate:

1. layer
2. layer
3. layer
4. layer -z

---------------------Reference plane

5. layer +z
6. layer
7. layer
8. layer

## Structure

[[images/laminate_editor.png|Main window]]

### 1 - Laminate structure

In the center of the laminate editor, the assembled laminate or its individual layers including all layer information (z-postition of midplane, name, angle, thickness, material, failure criterion) is displayed in tabular form. Despite the $z$-postition of midplane, which is calculated automatically based on layer thickness and offset, all cells in the table can be edited so that adjustments can be made directly in the row of the corresponding layer. 

Individual layers can be selected using the mouse and then moved in the laminate structure. This is also possible with several layers (using the CTRL or SHIFT key when marking the layers).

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

### 4 - Orientation of z-axis

In order to allow an an intuitive editing of the laminate in the tabular-based laminate editor, the standard layer numbering in eLamX² starts with the first layer being on the top of the laminate. For allowing a consistent numbering with HSB (Handbuch für Strukturberechnung, e.g. [[1]](#1)) and other literature, starting with layer number on the bottom of the laminate, the standard numbering can be inverted by selecting the checkbox _First layer at most negative z-coordinate_ in the laminate editor (see figure below - 4a). This effects the z-position of all layers, as visible in the column _z-Position Layer Midsurface_ in the center of the laminate editor (see figure below - 4b), starting from 1 at the laminate bottom can be realized. When the invert z-axis option is activated, new layers will be added at the top of the laminate in the laminate editor.

[[images/laminate_editor_invert_z-axis.png|Laminate editor with option "first layer at most negative z-coordinate" activated]]

Setting the invert z-axis option as the default mode in eLamX² can be realized in the format tab of the option window (see figure below - 4c) by activating the checkbox _Set first layer at most negative z coordinate (according to HSB) as default_. For navigating to this window, select _Tools_ - _Options_ in the tool bar, then select tab _Format_.

[[images/format_settings_invert_z-axis_default.png|Set first layer at most negative z-coordinate as default for laminate editor]]

### 5 - Edit laminate structure

The laminate structure entered can be modified using these buttons. The buttons are explained below.

[[images/loop.png]] - Invert stack: The order of the laminate layers is inverted. For symmetrical laminates, this only applies to the part above the symmetry plane.

[[images/rotate_16.png]] - Rotate the entire laminate: The button can be used to rotate the entire laminate by a specific angle (-90° ≤ angle ≤ 90°).

[[images/bottom.png]] - Add selected layers: Adds all selected layers in the desired number again at the end of the laminate or at the symmetry plane.

### 5 - Laminate information

This section of the window provides some information about the laminate:

* total thickness of the laminate,
* number of layers.

<a id="1">[1]</a> *Arbeitskreis Industrieausschuss Strukturberechnungsunterlagen (IASB)*.
**HSB 37103-01, Issue D**.
2017.
