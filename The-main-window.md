## Structure

[[/images/main_window.png|The main window]]

### 1 - File management

The file management options include creating a new project, opening an existing project and saving a created project. The projects are saved as files with the extension “.elamx” at an arbitrary location on the user's machine. Only all input variables are saved in the file, but no results. Results can be exported separately. The eLamX² files are XML files that can be edited with any text or XML editor if required. It is not necessary to save the project in order to carry out calculations.

[[/images/filenew24.png]] - New project

[[/images/fileopen24.png]] - Open project

[[/images/save24.png]] - Save project

### 2 - Export

With these functions it is possible to export the data or images created with eLamX². All diagrams and 3D views can be saved as a PNG file and the numerical values of the diagrams can be written out as a text file. In this way, the data can be used for other programs or documents.

[[/images/snapshot24.png]] - Screenshot

[[/images/export24.png]] - Raw data export

### 3 - Material management

This button can be used to create new materials. These materials are then required for the definition of laminate layers or micromechanical materials.

[[/images/addfibre24.png]] - Add fiber material

[[/images/addmatrix24.png]] - Add matrix material

[[/images/addmicromechanicmaterial24.png]] - Add micromechanical material (defined via matrix, fiber material and fiber volume content)

[[/images/addmaterial24.png]] - Add material

### 4 - Laminate management

This button can be used to create or delete new laminates.

[[/images/addlaminate24.png]] - Add laminate

[[/images/deletelaminate24.png]] - Delete laminate

### 5 - General modules

The desired modules for the created laminate can be selected in the menu bar. These are represented by symbols. From left to right, these are

[[/images/puck24.png]] - Module for 3D representation of failure criteria in the stress space,

[[/images/micromechanics24.png]] - Module for comparing micromechanical models,

[[/images/optimization24.png]] - Module for optimization.

Depending on the module type, pressing the corresponding button adds a new sub-item in the laminate (e.g. calculation) or opens a new window (e.g. failure criteria).

### 6 - Modules for materials

[[/images/carpetplot24.png]] - Module for creating carpet plots (can only be selected if the material is selected)

### 7 - Modules for laminates

[[/images/kcalc24.png]] - Calculation module,

[[/images/LastPlyFailureAnalysis24.png]] - Last ply failure analysis module,

[[/images/buckling24.png]] - Stability module,

[[/images/deformation24.png]] - Deformation module,

[[/images/vibration24.png]] - Natural frequency analysis module,

[[/images/cutout24.png]] - Module for calculating the stress around holes,

[[/images/pressurevessel24.png]] - Module for calculating cylindrical pressure tanks

[[/images/springin24.png]] - Module for calculating the spring-in of angles,

[[/images/laminatversagenskoerper24.png]] - Module for creating a failure body,

[[/images/polarchart24.png]] - Module for creating a polar diagram.

### 8 - Project explorer

All materials and laminates created are listed in this subwindow.

### 9 - Properties window

If an element, e.g. a material, is selected in the project explorer or in another sub-window, all input variables defined for this element are displayed in this window and can be edited.

### 10 - Editor area

In this area of the main window, all other sub-windows are displayed, such as the laminate editor.

### 11 - Progress bar

The progress of some more complex calculations is displayed in this area.

## General remarks

Entering a negative value as the elastic modulus, shear modulus or Poisson's ratio of a material leads to a user warning (see below). Calculations will still be performed, but may lead to questionable or physically implausible results. In this case, the user is therefore urgently requested to check both the input as well as the results for plausibility.

[[/images/warning_negative_elastic_modulus.png|Warning negative elastic modulus]]