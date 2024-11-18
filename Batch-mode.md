Since version v3.0.0, eLamX² can be run in batch mode. Its usage is explained in the following article.

## Prerequisites

If not done yet, please download and install eLamX² on your machine according to the [[installation instructions|Installation instructions]]. Take note of your installation directory.

## General usage

In the following, the environment variable `$ELAMX_EXEC` will refer with full path to the eLamX² executable for the respective operating system.

Generally, eLamX² is called in batch mode by executing the command

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt"

where `INPUT.elamx` is the filename of a regular eLamX² file (ending `*.elamx`) to be processed and `OUTPUT.txt` the filename of the output file to which the reults are written.

If the argument `-i` is omitted, the results are directly written to the standard output.

## Input files

There are two options for defining the input in eLamX² batch-mode. The first option is to use a regular input file, the second option is a reduced input file for batch mode usage.

### Regular eLamX² file

In standard usage, a regular eLamX² file can be used as an input. In the easiest way, it is created in eLamX² (GUI mode) and saved. As it is an ASCII xml-file, it can easily be modified. By that, all options supported by eLamX² in GUI mode can be used in batch mode.

### Reduced input file

For using the reduced input file, the additional argument `-b` has to be used. Ending convention of the reduced input file is `*.elamxb`. An exemplary call of eLamX² using a reduced input file is:

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --nosplash --nogui -J-Djava.awt.headless=true -b -i"REDUCED_INPUT.elamx" -o"OUTPUT.txt"

#### General file organization    

The reduced input file is organized as a xml-file. In contrast to the regular eLamX² files, the ordering of the xml elements has a syntactical meaning. Therefore, the ordering of the elements may not be altered, as they build upon each other.

An exemplary reduced input file is shown below.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<elamx version="1">
    <materials>
        <material name="HSB 37103-01" >
            <Epar>132700.0</Epar>
            <Enor>9300.0</Enor>
            <nue12>0.28</nue12>
            <G>4600.0</G>
            <G13>0.0</G13>
            <G23>0.0</G23>
            <rho>1.7E-9</rho>
            <RParTen>1500.0</RParTen>
            <RParCom>1000.0</RParCom>
            <RNorTen>180.0</RNorTen>
            <RNorCom>240.0</RNorCom>
            <RShear>150.0</RShear>
            <criterion>de.elamx.laminate.addFailureCriteria.FMC</criterion>
            <FMC.muesp>0.15</FMC.muesp>
            <FMC.m>3.1</FMC.m>
            <thickness>0.125</thickness>
            <buckling>
                <Epar>106160.0</Epar>
                <Enor>7440.0</Enor>
                <nue12>0.28</nue12>
                <G>3680.0</G>
                <G13>0.0</G13>
                <G23>0.0</G23>
            </buckling>
        </material>
    </materials>
    <laminates>
        <laminate name="Laminate HSB 37103-01" offset="0.0" symmetric="false" with_middle_layer="false" invert_z="false">
            <layer name="Layer 1" >
                <angle>70.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <layer name="Layer 2" >
                <angle>90.0</angle>
                <material>HSB 37103-01</material>
                <criterion>de.elamx.laminate.addFailureCriteria.FMC</criterion>
                <thickness>0.3</thickness>
            </layer>
            <layer name="Layer 3" >
                <angle>10.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <layer name="Layer 4" >
                <angle>0.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <loadcase name="Load Case A1">
                <n_x>100.0</n_x>
                <n_y>0.0</n_y>
                <n_xy>10.0</n_xy>
                <m_x>15.0</m_x>
                <m_y>0.0</m_y>
                <m_xy>0.0</m_xy>
                <deltat>0.0</deltat>
                <deltah>0.0</deltah>
                <ul_factor>1.5</ul_factor>
            </loadcase>
            <calculation name="Calculation A1">
                <loadcase>Load Case A1</loadcase>
            </calculation>
            <buckling name="Buckling A1">
                <loadcase>Load Case A1</loadcase>
                <length>500.0</length>
                <width>400.0</width>
                <bcx>1</bcx>
                <bcy>0</bcy>
                <m>6</m>
                <n>10</n>
            </buckling>
            <lastplyfailure name="LastPlyFailure A1" degrade_all_on_fibre_failure="false">
                <loadcase>Load Case A1</loadcase>
                <degradationFactor>1.0E-6</degradationFactor>
                <epsilon_crit>0.003</epsilon_crit>
            </lastplyfailure>
        </laminate>
    </laminates>
</elamx>
```

The file consists of two main blocks, the [materials block](#materials-block)

```xml
    <materials>
        ...
    </materials>
```

and the [laminates block](#laminates-block)

```xml
    <laminates>
        ...
    </laminates>
```

Details on both are explained in the subsequent sections.

##### General remarks

###### Missing values

Missing values in the reduced input file are generally implicitly defined by the standard values from the GUI mode. Therefore, the user shall pay attention to define all values needed for the calculation performed, as missing values generally do not result in a runtime error but may lead to unintended results.

##### Materials block

The _materials_ block is the first block of the reduced input file. It starts with `<materials>` and is ended by `</materials>`. In between, material properties of composite layers can be specified.

Mandatory and optional elements are explained by the following example:

```xml
        <material name="HSB 37103-01" >
            <Epar>132700.0</Epar>
            <Enor>9300.0</Enor>
            <nue12>0.28</nue12>
            <G>4600.0</G>
            <G13>0.0</G13>
            <G23>0.0</G23>
            <rho>1.7E-9</rho>
            <RParTen>1500.0</RParTen>
            <RParCom>1000.0</RParCom>
            <RNorTen>180.0</RNorTen>
            <RNorCom>240.0</RNorCom>
            <RShear>150.0</RShear>
            <criterion>de.elamx.laminate.addFailureCriteria.FMC</criterion>
            <FMC.muesp>0.15</FMC.muesp>
            <FMC.m>3.1</FMC.m>
            <thickness>0.125</thickness>
            <buckling>
                <Epar>106160.0</Epar>
                <Enor>7440.0</Enor>
                <nue12>0.28</nue12>
                <G>3680.0</G>
                <G13>0.0</G13>
                <G23>0.0</G23>
            </buckling>
        </material>
```

###### Mandatory elements

The definition of a material starts with

```xml
        <material name="MAT_NAME" >
```

where `MAT_NAME` must be replaced by the name of the material. As `MAT_NAME` is later used as the identifier of the name, it has to be unique in each input file.

It is followed by the elements defining the material properties. In the following explanation `????` shall be replaced by the respective value (floating point number), as exemplified above.

* `<Epar>????</Epar>`: Stiffness of the layer in fiber direction (floating point number)

* `<Enor>????</Enor>`: Stiffness of the layer orthogonal to the fiber direction (floating point number)

* `<nue12>????</nue12>`: Poisson's ratio (floating point number)

* `<G>????</G>`: Shear modulus of the layer (floating point number)

* `<G13>????</G13>`: Shear modulus 13 of the layer (floating point number - _currently not used_)

* `<G23>????</G23>`: Shear modulus 23 of the layer (floating point number - _currently not used_)

* `<rho>????</rho>`: Density of the material (floating point number)

* `<RParTen>????</RParTen>`: Longitudinal tensile strength (floating point number)

* `<RParCom>????</RParCom>`: Longitudinal compressive strength (floating point number)

* `<RNorTen>????</RNorTen>`: Transverse tensile strength (floating point number)

* `<RNorCom>????</RNorCom>`: Transverse compressive strength (floating point number)

* `<RShear>????</RShear>`: Shear strength (floating point number)

* `<nue12>????</nue12>`: Poisson's ratio (floating point number)

###### Optional elements

Optionally, a failure criterion can be defined for each material. In this case, the respective failure criterion is used as the default failure criterion for any layer of this material, unless another failure criterion is specified in the layer definition of the laminate. The failure criterion is defined by

    <criterion>CRITERION_ID</criterion>

where `CRITERION_ID` shall be replaced by one of the criterion identifiers explained in the section [failure criteria](#failure-criteria). Depending on the failure criteria chosen, additional failure criterion specific values have to be defined. Those are explained in the respective [failure criteria section](#failure-criteria).

Furthermore, a thickness can be defined for each material. In this case, the thickness is used as the default thickness for any layer of this material, unless it is overwritten in the layer definition of the laminate. The thickness is defined by

    <thickness>????</thickness>

As another option, a _buckling_ block

```FMC
            <buckling>
                ...
            </buckling>
```

can be specified. In this case, a copy of the material is created internally which is then used for buckling calculations of laminates using this material. In the _buckling_ block the following material properties can be defined which then override the original value of the material for buckling calculations (see example above):

* `<Epar>????</Epar>`: Stiffness of the layer in fiber direction (floating point number)

* `<Enor>????</Enor>`: Stiffness of the layer orthogonal to the fiber direction (floating point number)

* `<nue12>????</nue12>`: Poisson's ratio (floating point number)

* `<G>????</G>`: Shear modulus of the layer (floating point number)

* `<G13>????</G13>`: Shear modulus 13 of the layer (floating point number - _currently not used_)

* `<G23>????</G23>`: Shear modulus 23 of the layer (floating point number - _currently not used_)

Material properties which are not specified in the _buckling_ block are copied from the original material's definition. Naming of the material with properties set in the _buckling_ block is "_MAT_NAME_ Buckling" in the GUI and batch-output.

##### Laminates block

The _laminates_ block is the first block of the reduced input file. It starts with `<laminates>` and is ended by `</laminates>`. In between, laminates and calculations can be specified.

Mandatory and optional elements are explained by the following example:

```xml
    <laminates>
        <laminate name="Laminate HSB 37103-01" offset="0.0" symmetric="false" with_middle_layer="false" invert_z="false">
            <layer name="Layer 1" >
                <angle>70.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <layer name="Layer 2" >
                <angle>90.0</angle>
                <material>HSB 37103-01</material>
                <criterion>de.elamx.laminate.addFailureCriteria.FMC</criterion>
                <thickness>0.3</thickness>
            </layer>
            <layer name="Layer 3" >
                <angle>10.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <layer name="Layer 4" >
                <angle>0.0</angle>
                <material>HSB 37103-01</material>
            </layer>
            <loadcase name="Load Case A1">
                <n_x>100.0</n_x>
                <n_y>0.0</n_y>
                <n_xy>10.0</n_xy>
                <m_x>15.0</m_x>
                <m_y>0.0</m_y>
                <m_xy>0.0</m_xy>
                <deltat>0.0</deltat>
                <deltah>0.0</deltah>
                <ul_factor>1.5</ul_factor>
            </loadcase>
            <calculation name="Calculation A1">
                <loadcase>Load Case A1</loadcase>
            </calculation>
            <buckling name="Buckling A1">
                <loadcase>Load Case A1</loadcase>
                <length>500.0</length>
                <width>400.0</width>
                <bcx>1</bcx>
                <bcy>0</bcy>
                <m>6</m>
                <n>10</n>
            </buckling>
            <lastplyfailure name="LastPlyFailure A1" degrade_all_on_fibre_failure="false">
                <loadcase>Load Case A1</loadcase>
                <degradationFactor>1.0E-6</degradationFactor>
                <epsilon_crit>0.003</epsilon_crit>
            </lastplyfailure>
        </laminate>
    </laminates>
```

###### Laminate header

The definition of a laminate starts with

```xml
        <laminate name="LAMINATE_NAME" offset="0.0" symmetric="false" with_middle_layer="false" invert_z="false">
```

where `LAMINATE_NAME` is the name of the laminate. Furthermore, the following options have to be specific in the start tag:

* `offset`: Floating point number defining the offset of the midsurface of the composite from $`z=0`$

* `symmetric`: Boolean value (`true` or `false`) for specifying a symmetric laminate (see remark on [symmetry options](The-laminate-editor#3---symmetry-options))

* `with_middle_layer`: Boolean value (`true` or `false`) for specifying a laminate with a center layer when mirrored by the `symmetric` option (see remark on [symmetry options](The-laminate-editor#3---symmetry-options))

* `invert_z`: Boolean value (`true` or `false`) for specifying a laminate with the first layer at the most negative $z$-coordinate (see remark on [orientation of z-axis](The-laminate-editor#4---orientation-of-z-axis))

*Remark on laminates using materials with buckling-option*

If a material with dedicated material properties for stability analyses (see _buckling_ block in [material defintion](#materials-block)), the laminate will be copied internally. The original laminate will use the standard material properties, whilst the copied laminate used for stability analysis will use the material with properties set in the _buckling_ block. The latter laminate is named "_LAMINATE_NAME_ Buckling" in the GUI and batch-output.

###### Layer definition

As first entries of the laminate, the layers are specified by

```xml
            <layer name="LAYER_NAME" >
        ...
            </layer>
```

where `LAYER_NAME` is the name of the layer.

Mandatory elements of each layer are:

* `<angle>????</angle>`: Layer angle in degree (floating point number)

* `<material>????</material>`: String value representing the name of the layer material, as specified in the [materials block](#materials-block)

Optionally, a failure criterion can be defined for the layer. In this case, the setting overrides an eventual setting in the material definition. The failure criterion is defined by

    <criterion>CRITERION_ID</criterion>

where `CRITERION_ID` shall be replaced by one of the criterion identifiers explained in the section [failure criteria](#failure-criteria). Depending on the failure criteria chosen, additional failure criterion specific values have to be defined. Those are explained in the respective [failure criteria section](#failure-criteria).

Furthermore, the layer thickness can be defined. In this case, the value overrides an eventual thickness of the material definition. The thickness (floating point number) is defined by

    <thickness>????</thickness>


###### Load case definition

Load cases allow to apply the same loading conditions to multiple analysis modules. A load case is specified by

```xml
            <loadcase name="LOAD_CASE_NAME">
        ...
            </loadcase>
```

where `LOAD_CASE_NAME` has to be a unique name of the load case as it is used as an identifier in the analysis module definitons.

Mandatory elements of each layer are (refers to [load definition of constitutive equation](Classical-Laminate-Theory#constitutive-equation)):

* `<n_x>????</n_x>`: Section force $`n_{x}`$ (floating point number)

* `<n_y>????</n_y>`: Section force $`n_{y}`$ (floating point number)

* `<n_xy>????</n_xy>`: Section force $`n_{xy}`$ (floating point number)

* `<m_x>????</m_x>`: Section moment $`m_{x}`$ (floating point number)

* `<m_y>????</m_y>`: Section moment $`m_{y}`$ (floating point number)

* `<m_xy>????</m_xy>`: Section moment $`m_{xy}`$ (floating point number)

* `<deltat>????</deltat>`: Temperature difference $`\Delta T`$ (floating point number)

* `<deltah>????</deltah>`: Relative moisture difference $`\Delta c`$ (floating point number)

As an optional entry an ultimate load factor (floating point number) can be defined by

    <ul_factor>????</ul_factor>

which is used in the last ply failure analysis.

###### Calculation definition

The definition of a calculation using the [[calculation module|Calculation module]] is specified by

```xml
            <calculation name="CALCULATION_NAME">
        ...
            </calculation>
```

where `CALCULATION_NAME` is an arbitrary name of the calculation.

The load is specified by a [loadcase](#load-case-defintion), which has to be defined before, by referring its name:

```xml
                <loadcase>LOAD_CASE_NAME</loadcase>
```

###### Buckling analysis definition

The definition of a buckling analysis using the [[stability module|Stability module]] is specified by

```xml
            <buckling name="BUCKLING_NAME">
        ...
            </buckling>
```

where `BUCKLING_NAME` is an arbitrary name of the buckling analysis.

The load is specified by a [loadcase](#load-case-defintion), which has to be defined before, by referring to its name:

```xml
                <loadcase>LOAD_CASE_NAME</loadcase>
```

Mandatory elements of defining the buckling analysis are:

* `<length>????</length>`: Length of the plate (floating point number)

* `<width>????</width>`: Width of the plate (floating point number)

* `<bcx>????</bcx>`: Boundary condition at edges $x = x_{min}$, $x = x_{max}$ (integer, see remark below)

* `<bcy>????</bcy>`: Boundary condition at edges $y = y_{min}$, $y = y_{max}$ (integer, see remark below)

* `<m>????</m>`: Number of terms in $x$-direction (integer $\leq$ 20)

* `<n>????</n>`: Number of terms in $y$-direction (integer $\leq$ 20)

The boundary conditions specified by `bcx` and `bcy` are coded as:

* `0`: SS (simply supported - simply supported)
* `1`: CC (clamped - clamped)
* `2`: CF (clamped - free)
* `3`: CF (free - free)
* `4`: CF (simply supported - clamped)
* `5`: CF (simply supported - free)

*Remark on dedicated buckling material properties*

In case of a [laminate](#laminates-block) using materials with dedicated [buckling material properties](#materials-block), the stability analysis will be performed on the respective laminate named "_LAMINATE_NAME_ Buckling".

*Remark on asymmetrical laminates*

In case of an asymmetrical laminate, wo stability analyses will be created internally. Besides a [[stability analysis|Stability analysis]] with the [original D-matrix](stability-module#original), a second analysis using the [D-tilde approximation](stability-module#widetilded-approximation) for asymmetrical laminates will be performed. Naming of the latter is set as "_BUCKLING_NAME_ Dtilde-option" in the GUI and batch-output.

###### Last ply failure analysis definition

The definition of a last ply failure analysis using the [[module for last ply failure analysis|Module for last ply failure analysis]] is specified by

```xml
            <lastplyfailure name="LAST_PLY_FAILURE_ANALYSIS_NAME" degrade_all_on_fibre_failure="false">
        ...
            </lastplyfailure>
```



            <lastplyfailure name="LastPlyFailure A1" degrade_all_on_fibre_failure="false">
                <loadcase>Load Case A1</loadcase>
                <degradationFactor>1.0E-6</degradationFactor>
                <epsilon_crit>0.003</epsilon_crit>
            </lastplyfailure>

where `LAST_PLY_FAILURE_ANALYSIS_NAME` is an arbitrary name of the last ply failure analysis. Furthermore, the following option has to be specific in the start tag:

* `degrade_all_on_fibre_failure`: Boolean value (`true` or `false`) specifiying if all stiffness values are reduced in case of a fiber failure

The load is specified by a [loadcase](#load-case-defintion), which has to be defined before, by referring to its name:

```xml
                <loadcase>LOAD_CASE_NAME</loadcase>
```

If an ultimate load factor is specified in the [loadcase](#load-case-defintion), it is used as the load factor $`j_{A}`$ in the last ply failure analysis. Otherwise, $`j_{A} = 1.0`$ is assumed.

Furthermore, the following elements define the last ply failure analysis:

* `<degradationFactor>????</degradationFactor>`: Degradation factor (floating point number)

* `<epsilon_crit>????</epsilon_crit>`: Maximum strain allowable $`\varepsilon_{Allow}`$ (floating point number)
            
##### Failure criteria

###### FMC

[[Theory|Failure Mode Concept (FMC) criterion]]

*Criterion identifier:*

    de.elamx.laminate.addFailureCriteria.FMC

*Additional values*:

* $`\mu_{\perp\parallel}`$: `<FMC.muesp>????</FMC.muesp>` (floating point number)

* $`m`$: `<FMC.m>????</FMC.m>` (floating point number)

###### Puck

*Criterion identifier:*

    de.elamx.laminate.failure.Puck

*Additional values*:

* $`\lambda_{min}`$: `<Puck.lambda_min>????</Puck.lambda_min>` (floating point number)

* $`a_{0}`$: `<Puck.a0>????</Puck.a0>` (floating point number)

* $`p_{\perp\parallel c}`$: `<Puck.pspd>????</Puck.pspd>` (floating point number)

* $`p_{\perp\parallel t}`$: `<Puck.pspz>????</Puck.pspz>` (floating point number)

###### TsaiWu

*Criterion identifier:*

    de.elamx.laminate.addFailureCriteria.TsaiWu

*Additional values*:

* $`F_{12}^{\star}`$: `<Tsai_Wu.f12star>????</Tsai_Wu.f12star>`

#### Loading in GUI

The reduced input file can be loaded in the GUI mode of eLamX² via the toolbar: _File_ - _Reduced input_.

[[images/open_reduced_input_file.png|Open reduced input file]]

By that, the input can be viewed and executed in GUI mode which is useful for checking the input defined.

## Output

In batch mode, two output options exist:

* [Regular output](#regular-output): output as an ASCII file with limited precision

* [HDF5 output](#hdf5-output): output as a binary file in [[HDF5|https://www.hdfgroup.org/solutions/hdf5/]] format with machine precision

### Regular output

As detailed in the [general usage section](#general-usage), the standard output is written to a file provided by the option `-o"FILENAME"`, otherwise it is written to standard output.

The output format is explained sectionwise in the following.

#### Header

As shown below, the first part of the output contains a header including the version number of eLamX², a timestamp of its execution and the absolute path of the processed input file, followed by its MD5-checksum in brackets.

```
eLamX 2 - Module Calculation

Version: eLamX 3.0.0-beta (Build {0})

Technische Universitaet Dresden
Professur fuer Luftfahrzeugtechnik
https://tu-dresden.de/mw/ilr/lft

Timestamp: Mon Nov 18 13:41:10 CET 2024

Processed file (MD5): /mnt/home_ilrw/s1080304/reduced_input_test.elamxb (fb383b7a8fbec26233366aa58f90f6ea)
```

#### Laminate information

After the header, a laminate information section follows. As shown in the example below, it first summarizes the material and laminate data defined in the input.

Furthermore, the following laminate information is given as a result from the [[Classical Laminate Theory]]:

* the stiffness matrix $`\mathbf{ABD}`$,

* the flexibility matrix $`\mathbf{abd} = \left(\mathbf{ABD}\right)^{-1}`$,

* the effective stiffnesses (see [notes on engineering constants](Calculation-module#notes-on-the-engineering-constants)),

* and the non-dimensional parameters $`\beta_{D}`$, $`\delta_{D}`$, $`\nu_{D}`$, $`\gamma_{D}`$ (see [non-dimensional parameters](Calculation-module#5---non-dimensional-parameters)).

```
********************************************************************************
******************************LAMINATE INFORMATION******************************
*****************************Laminate HSB 37103-01******************************
********************************************************************************
Selected Lay-up :
Lay-up is not symmetric
Total number of layers = 4
Total thickness        = 0.675
Layer   name                          thickness           angle
                                      (nominal)           (deg)
         ---top---
   1 :  Layer 1                       0.12500              70.0
   2 :  Layer 2                       0.30000              90.0
   3 :  Layer 3                       0.12500              10.0
   4 :  Layer 4                       0.12500               0.0
         ---bottom---

_______________________________________________________________________________

Material data :
Layer 1 : 
  E11      = 132700.0        E22      = 9300.0    
  v12      = 0.28000         v21      = 0.01962   
  G12      = 4600.0          rho      = 0.00000   
  a11      = 0.0000E+00      a22      = 0.0000E+00
  b11      = 0.0000E+00      b22      = 0.0000E+00
  S11T     = 1500.0          S22T     = 180.0     
  S11C     = 1000.0          S22C     = 240.0     
  S12      = 150.0           Crit.    = FMC                           
  alpha (Autodesk Helius Hashin) = 1.00000   
  G1c(LS-DYNA Daimler-Camanho) = 0.28000   
  lambda_min (Puck)          = 0.50000   
  F12_stern (TsaiWu)         = -0.50000  
  alpha_0 (LaRC03 ANSYS)     = 53.00000  
  p_spd (Puck)               = 0.30000   
  beta (Chang-Chang MAT054 LS-DYNA) = 0.00000   
  F12_stern (ZTL)            = -0.50000  
  G1c(LaRC03 ANSYS)          = 0.28000   
  R_mt (Rotem)               = 50.00000  
  F12_stern (Tsai-Wu Autodesk Helius) = -0.50000  
  eps_x (MaxStrain)          = 0.00300   
  eps_y (MaxStrain)          = 0.00300   
  F12_stern (Tsai-Wu Abaqus) = -0.50000  
  beta (TsaiWu MAT055 LS-DYNA) = 0.00000   
  R_mc (Rotem)               = 50.00000  
  gamma_xy (MaxStrain)       = 0.00600   
  G2c(LS-DYNA Daimler-Camanho) = 0.79000   
  mue_sp (FMC)               = 0.15000   
  sigma_biax (Tsai-Wu Autodesk Helius) = 0.00000   
  G2c(LaRC03 ANSYS)          = 0.79000   
  Global (MaxStrain)         = 0.30000   
  p_spz (Puck)               = 0.35000   
  E_m (Rotem)                = 4500.00000
  alpha_0 (Daimler-Pinho)    = 53.00000  
  m (FMC)                    = 3.10000   
  a0 (Puck)                  = 0.50000   
  R23(Helius Hashin)         = 150.00000 
  sigma_biax (TsaiWu Abaqus) = 0.00000   
Layer 2 : 
  E11      = 132700.0        E22      = 9300.0    
  v12      = 0.28000         v21      = 0.01962   
  G12      = 4600.0          rho      = 0.00000   
  a11      = 0.0000E+00      a22      = 0.0000E+00
  b11      = 0.0000E+00      b22      = 0.0000E+00
  S11T     = 1500.0          S22T     = 180.0     
  S11C     = 1000.0          S22C     = 240.0     
  S12      = 150.0           Crit.    = FMC                           
  alpha (Autodesk Helius Hashin) = 1.00000   
  G1c(LS-DYNA Daimler-Camanho) = 0.28000   
  lambda_min (Puck)          = 0.50000   
  F12_stern (TsaiWu)         = -0.50000  
  alpha_0 (LaRC03 ANSYS)     = 53.00000  
  p_spd (Puck)               = 0.30000   
  beta (Chang-Chang MAT054 LS-DYNA) = 0.00000   
  F12_stern (ZTL)            = -0.50000  
  G1c(LaRC03 ANSYS)          = 0.28000   
  R_mt (Rotem)               = 50.00000  
  F12_stern (Tsai-Wu Autodesk Helius) = -0.50000  
  eps_x (MaxStrain)          = 0.00300   
  eps_y (MaxStrain)          = 0.00300   
  F12_stern (Tsai-Wu Abaqus) = -0.50000  
  beta (TsaiWu MAT055 LS-DYNA) = 0.00000   
  R_mc (Rotem)               = 50.00000  
  gamma_xy (MaxStrain)       = 0.00600   
  G2c(LS-DYNA Daimler-Camanho) = 0.79000   
  mue_sp (FMC)               = 0.15000   
  sigma_biax (Tsai-Wu Autodesk Helius) = 0.00000   
  G2c(LaRC03 ANSYS)          = 0.79000   
  Global (MaxStrain)         = 0.30000   
  p_spz (Puck)               = 0.35000   
  E_m (Rotem)                = 4500.00000
  alpha_0 (Daimler-Pinho)    = 53.00000  
  m (FMC)                    = 3.10000   
  a0 (Puck)                  = 0.50000   
  R23(Helius Hashin)         = 150.00000 
  sigma_biax (TsaiWu Abaqus) = 0.00000   
Layer 3 : 
  E11      = 132700.0        E22      = 9300.0    
  v12      = 0.28000         v21      = 0.01962   
  G12      = 4600.0          rho      = 0.00000   
  a11      = 0.0000E+00      a22      = 0.0000E+00
  b11      = 0.0000E+00      b22      = 0.0000E+00
  S11T     = 1500.0          S22T     = 180.0     
  S11C     = 1000.0          S22C     = 240.0     
  S12      = 150.0           Crit.    = FMC                           
  alpha (Autodesk Helius Hashin) = 1.00000   
  G1c(LS-DYNA Daimler-Camanho) = 0.28000   
  lambda_min (Puck)          = 0.50000   
  F12_stern (TsaiWu)         = -0.50000  
  alpha_0 (LaRC03 ANSYS)     = 53.00000  
  p_spd (Puck)               = 0.30000   
  beta (Chang-Chang MAT054 LS-DYNA) = 0.00000   
  F12_stern (ZTL)            = -0.50000  
  G1c(LaRC03 ANSYS)          = 0.28000   
  R_mt (Rotem)               = 50.00000  
  F12_stern (Tsai-Wu Autodesk Helius) = -0.50000  
  eps_x (MaxStrain)          = 0.00300   
  eps_y (MaxStrain)          = 0.00300   
  F12_stern (Tsai-Wu Abaqus) = -0.50000  
  beta (TsaiWu MAT055 LS-DYNA) = 0.00000   
  R_mc (Rotem)               = 50.00000  
  gamma_xy (MaxStrain)       = 0.00600   
  G2c(LS-DYNA Daimler-Camanho) = 0.79000   
  mue_sp (FMC)               = 0.15000   
  sigma_biax (Tsai-Wu Autodesk Helius) = 0.00000   
  G2c(LaRC03 ANSYS)          = 0.79000   
  Global (MaxStrain)         = 0.30000   
  p_spz (Puck)               = 0.35000   
  E_m (Rotem)                = 4500.00000
  alpha_0 (Daimler-Pinho)    = 53.00000  
  m (FMC)                    = 3.10000   
  a0 (Puck)                  = 0.50000   
  R23(Helius Hashin)         = 150.00000 
  sigma_biax (TsaiWu Abaqus) = 0.00000   
Layer 4 : 
  E11      = 132700.0        E22      = 9300.0    
  v12      = 0.28000         v21      = 0.01962   
  G12      = 4600.0          rho      = 0.00000   
  a11      = 0.0000E+00      a22      = 0.0000E+00
  b11      = 0.0000E+00      b22      = 0.0000E+00
  S11T     = 1500.0          S22T     = 180.0     
  S11C     = 1000.0          S22C     = 240.0     
  S12      = 150.0           Crit.    = FMC                           
  alpha (Autodesk Helius Hashin) = 1.00000   
  G1c(LS-DYNA Daimler-Camanho) = 0.28000   
  lambda_min (Puck)          = 0.50000   
  F12_stern (TsaiWu)         = -0.50000  
  alpha_0 (LaRC03 ANSYS)     = 53.00000  
  p_spd (Puck)               = 0.30000   
  beta (Chang-Chang MAT054 LS-DYNA) = 0.00000   
  F12_stern (ZTL)            = -0.50000  
  G1c(LaRC03 ANSYS)          = 0.28000   
  R_mt (Rotem)               = 50.00000  
  F12_stern (Tsai-Wu Autodesk Helius) = -0.50000  
  eps_x (MaxStrain)          = 0.00300   
  eps_y (MaxStrain)          = 0.00300   
  F12_stern (Tsai-Wu Abaqus) = -0.50000  
  beta (TsaiWu MAT055 LS-DYNA) = 0.00000   
  R_mc (Rotem)               = 50.00000  
  gamma_xy (MaxStrain)       = 0.00600   
  G2c(LS-DYNA Daimler-Camanho) = 0.79000   
  mue_sp (FMC)               = 0.15000   
  sigma_biax (Tsai-Wu Autodesk Helius) = 0.00000   
  G2c(LaRC03 ANSYS)          = 0.79000   
  Global (MaxStrain)         = 0.30000   
  p_spz (Puck)               = 0.35000   
  E_m (Rotem)                = 4500.00000
  alpha_0 (Daimler-Pinho)    = 53.00000  
  m (FMC)                    = 3.10000   
  a0 (Puck)                  = 0.50000   
  R23(Helius Hashin)         = 150.00000 
  sigma_biax (TsaiWu Abaqus) = 0.00000   

_______________________________________________________________________________

ABD-Matrix (Stiffness matrix):
     36705.3        3741.4        3181.9       -6380.5         357.7        -197.2
      3741.4       55726.3        4455.4         357.7        5665.0        1170.2
      3181.9        4455.4        5079.0        -197.2        1170.2         357.7
     -6380.5         357.7        -197.2        1801.7         195.8         110.7
       357.7        5665.0        1170.2         195.8        1600.3         335.9
      -197.2        1170.2         357.7         110.7         335.9         246.6

_______________________________________________________________________________

abd-Matrix (Flexiblity matrix):
   7.9017654757E-05    -2.5664997320E-06    -3.2968059879E-05     2.7744791821E-04    -2.5379124533E-05     3.3152809839E-05
  -2.5664997320E-06     2.8179049633E-05    -6.7498232452E-07    -4.1291599729E-06    -9.8413636681E-05     1.0996153412E-06
  -3.2968059879E-05    -6.7498232452E-07     2.5972656157E-04    -6.2015987038E-05    -1.3230247211E-04    -1.9188561712E-04
   2.7744791821E-04    -4.1291599729E-06    -6.2015987038E-05     1.5582647056E-03    -1.6161384314E-04    -1.4828402970E-04
  -2.5379124533E-05    -9.8413636681E-05    -1.3230247211E-04    -1.6161384314E-04     1.3249345540E-03    -1.0932705560E-03
   3.3152809839E-05     1.0996153412E-06    -1.9188561712E-04    -1.4828402970E-04    -1.0932705560E-03     5.9102575527E-03

_______________________________________________________________________________

Effective Stiffness :

          with Poisson effect        without Poisson effect
         Membrane      Flexural      Membrane      Flexural
  Exx  = 18748.7       25039.7       54378.3       70300.5   
  Eyy  = 52573.9       29449.3       82557.5       62439.7   
  Gxy  = 5704.0        6601.8        7524.4        9622.1    
  vxy  = 0.03248       0.10371       -             -         
  vyx  = 0.09108       0.12198       -             -         

Non-dimensional parameters :
  beta_D   =  4.0578636040E-01
  nu_D     =  1.1532245254E-01
  gamma_D  =  6.3317114369E-02
  delta_D  =  2.0374649490E-01
```

#### Calculation module output

For each [calculation](#calculation-definition) defined, an output is given as shown in the example below.

First, the specified mechanical and hygrothermal loads are given.

As results, the global strains ae followed by the local layer results. With reference to the [Classical Laminate Theory section](Classical-Laminate-Theory#layerwise-strains-and-stresses), the columns of the local layer results are:

* `zmi`: z-coordinate of the midsurface of the layer,
* `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
* `s22`: local layerwise transverse stress $`\sigma_{22}`$,
* `s12`: local layerwise shear stress $`\tau_{12}`$,
* `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
* `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
* `e12`: local layerwise shear strain $`\gamma_{12}`$,
* `RF`: layerwise reserve factor according to the failure criterion defined.

```
********************************************************************************
************************CLASSICAL LAMINATED PLATE THEORY************************
*********************************Calculation A1*********************************
********************************************************************************

Mechanical loads :

  nxx  = 1.0000000000E+02 
  nyy  = 0.0000000000E+00 
  nxy  = 1.0000000000E+01 
  mxx  = 1.5000000000E+01 
  myy  = 0.0000000000E+00 
  mxy  = 0.0000000000E+00 

_______________________________________________________________________________

Hygrothermal loads :

nxx,th = 0.0000000000E+00 
nyy,th = 0.0000000000E+00 
nxy,th = 0.0000000000E+00 
mxx,th = 0.0000000000E+00 
myy,th = 0.0000000000E+00 
mxy,th = 0.0000000000E+00 

deltaT = 0.0000000000E+00 
deltac = 0.0000000000E+00  %

_______________________________________________________________________________

Global strains :

  exx  = 1.1733803650E-02 
  eyy  = -3.2533719604E-04
  gxy  = -1.6297801778E-03
  kxx  = 5.0498602535E-02 
  kyy  = -6.2851448215E-03
  kxy  = -8.2783563266E-04

_______________________________________________________________________________

Local layer results :

  No.      zmi                 s11          s22          s12          e11          e22          e12          RF
    1   2.75000E-01 upper  1.46425E+02  2.42239E+02 -8.55953E+01  5.92303E-04  2.57382E-02 -1.86077E-02  6.98785E-01
                    lower  1.30463E+02  1.90633E+02 -6.49725E+01  5.80900E-04  2.02229E-02 -1.41244E-02  8.91677E-01
    2   6.25000E-02 upper -1.62802E+02  2.05728E+02  8.30620E+00 -1.66093E-03  2.24648E-02  1.80570E-03  8.71399E-01
                    lower  4.91248E+01  6.89951E+01  7.16378E+00  2.24613E-04  7.31518E-03  1.55734E-03  2.58771E+00
    3  -1.50000E-01 upper  9.13867E+02  2.44871E+01 -1.78873E+01  6.83505E-03  7.04741E-04 -3.88854E-03  1.63044E+00
                    lower  1.03964E+02  1.37456E+01 -6.27281E+00  7.54448E-04  1.25866E-03 -1.36365E-03  1.02864E+01
    4  -2.75000E-01 upper  1.36459E+02  1.20731E+01 -6.68778E+00  1.00285E-03  1.01026E-03 -1.45387E-03  9.40972E+00
                    lower -7.03758E+02  2.89188E+00 -6.21177E+00 -5.30947E-03  1.79590E-03 -1.35039E-03  1.42085E+00
```

#### Stability module output

For each [buckling analysis](#buckling-analysis-definition) defined, an output is given as shown in the example below.

First, information on the buckling analysis are given:

* `Laminat`: name of laminate

* `D-matrix option`: Chosen option for $`\mathbf{D}`$-matrix (see remark in [stability module](Stability-module#d-matrix-options))

* `D-matrix used`: $`\mathbf{D}`$-matrix used for [[stability analysis|Stability analysis]]

Next, the effective aspect ratio $`\bar{\alpha}`$ (see [stability module](Stability-module#4---info)) is given unless stiffeners were specified. If stiffeners are specified, an explanatory remark is given.

It is followed by the lenght and width of the plate, the boundary conditions and the number of terms in x- and y-direction.

Then, the critical load is printed (see [stability analysis theory](Stability-analysis#solving)):

* `nx_crit`: critical load $n_{x}^{crit}$,

* `ny_crit`: critical load $n_{y}^{crit}$,

* `nxy_crit`: critical load $n_{xy}^{crit}$.

Finally, the first 60 Eigenvalues are printed in ascending order.

```
********************************************************************************
************************************BUCKLING************************************
**********************************Buckling A1***********************************
********************************************************************************

Laminate: Laminate HSB 37103-01 Buckling

D-matrix option: Original D matrix
D-matrix used:
      1441.4         156.7          88.6
       156.7        1280.2         268.7
        88.6         268.7         197.3

Effective aspect ratio:
  alpha_bar  =  1.2134881740E+00

Plate geometry:
  length     =  5.0000000000E+02
  width      =  4.0000000000E+02

Boundary conditions:
  x          : CC
  x          : SS

Number of terms:
  n_x        =   6
  n_y        =  10

critical load
  nx_crit  =  2.5329192594E+04
  ny_crit  =  0.0000000000E+00
  nxy_crit =  2.5329192594E+03

Eigenvalues 1 to 60
  Eigenv001 = -3.7695772433E-03
  Eigenv002 = -5.5083320042E-03
  Eigenv003 = -9.9596727147E-03
  Eigenv004 = -1.0889378656E-02
  Eigenv005 = -1.1834492522E-02
  Eigenv006 = -1.4588056971E-02
  Eigenv007 = -1.7665344311E-02
  Eigenv008 = -1.9622773054E-02
  Eigenv009 = -2.2202300521E-02
  Eigenv010 = -2.2400354786E-02
  Eigenv011 = -2.2852653290E-02
  Eigenv012 = -2.8851052908E-02
  Eigenv013 = -2.9363019151E-02
  Eigenv014 = -2.9760119680E-02
  Eigenv015 = -3.1085601463E-02
  Eigenv016 = -3.2181787009E-02
  Eigenv017 = -3.8332234038E-02
  Eigenv018 = -3.8628725255E-02
  Eigenv019 = -4.2157185416E-02
  Eigenv020 = -4.7017589059E-02
  Eigenv021 = -5.2633486856E-02
  Eigenv022 = -6.0133363541E-02
  Eigenv023 = -6.1654136179E-02
  Eigenv024 = -7.6073712421E-02
  Eigenv025 = -8.6683573150E-02
  Eigenv026 = -8.9863217580E-02
  Eigenv027 = -9.9491397273E-02
  Eigenv028 = -1.0566134515E-01
  Eigenv029 = -1.1745180392E-01
  Eigenv030 = -1.3206890540E-01
  Eigenv031 = -1.3458415647E-01
  Eigenv032 = -1.5940288292E-01
  Eigenv033 = -1.8160558583E-01
  Eigenv034 = -1.9938071223E-01
  Eigenv035 = -2.1149069607E-01
  Eigenv036 = -2.3067786253E-01
  Eigenv037 = -2.5150037653E-01
  Eigenv038 = -2.9085107188E-01
  Eigenv039 = -3.1240048614E-01
  Eigenv040 = -3.5751405370E-01
  Eigenv041 = -3.7363329675E-01
  Eigenv042 = -3.8557284707E-01
  Eigenv043 = -4.2086560433E-01
  Eigenv044 = -4.5715407844E-01
  Eigenv045 = -4.8036784559E-01
  Eigenv046 = -5.5145562951E-01
  Eigenv047 = -6.3051207777E-01
  Eigenv048 = -7.2729221943E-01
  Eigenv049 = -8.6144142344E-01
  Eigenv050 = -9.6273365930E-01
  Eigenv051 = -1.0116729355E+00
  Eigenv052 = -1.2864252206E+00
  Eigenv053 = -1.6011671269E+00
  Eigenv054 = -2.1401351746E+00
  Eigenv055 = -2.9457339664E+00
  Eigenv056 = -3.1620515858E+00
  Eigenv057 = -7.6590790225E+00
  Eigenv058 = -1.2491439810E+01
  Eigenv059 =  2.5329192594E+02
  Eigenv060 =  2.5504749778E+02
```

#### Last ply failure module output

For each [last ply failure analysis](#last-ply_failure-analysis-definition) defined, an output is given as shown in the example below.

First, the input values are summarized:

* mechanical loads,

* `jA`: ultimate load factor $`j_{A}`$,

* `degFac`: degradation factor,

* `epsAllow`: maximum allowable strain $`\varepsilon_{Allow}`$,

* `degAllOnFibreFailure`: flag, if all stiffness properties are degraded on fiber failure (`true`) or only in fiber direction (`false`).

Next, the final reserve factors are given under the section heading `Reserve factors`.

Finally, the results of each iteration are summarized:

* `Layer of failure`: Number of layer with minimum reserve factor
* `RF Iteration`: Minimum reserve factor of iteration
* `Failure Type`: Code of failure type (relevant for minimum reserve factor) in iteration (1 - fiber failure, 2 - inter-fiber failure)
* `Failure Type Short`: Verbosed code of failure type (relevant for minimum reserve factor) in iteration (FF - fiber failure, IFF - inter-fiber failure)
* Tabular summary of layer-wise iteration results
    * `zmi`: z-coordinate of the midsurface of the layer,
    * `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
    * `s22`: local layerwise transverse stress $`\sigma_{22}`$,
    * `s12`: local layerwise shear stress $`\tau_{12}`$,
    * `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
    * `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
    * `e12`: local layerwise shear strain $`\gamma_{12}`$,
    * `RF`: layerwise reserve factor according to the failure criterion defined,
    * `FF`: flag, if fiber failure occured (true) or not (false),
    * `IFF`: flag, if inter-fiber failure occured (true) or not (false).
    
```
********************************************************************************
********************************LAST PLY FAILURE********************************
*******************************LastPlyFailure A1********************************
********************************************************************************

Mechanical loads :

  nxx  = 1.0000000000E+02 
  nyy  = 0.0000000000E+00 
  nxy  = 1.0000000000E+01 
  mxx  = 1.5000000000E+01 
  myy  = 0.0000000000E+00 
  mxy  = 0.0000000000E+00 

Additional Input :

  jA                   = 1.5000000000E+00 
  degFac               = 1.0000000000E-06 
  epsAllow             = 3.0000000000E-03 
  degAllOnFibreFailure = false

Reserve Factors :

  RF_epsilon           = -
  RF_epsilon at iter.  = -
  RF_FF                = 2.9969455260E-01 
  RF_FF at iteration   = 2
  RF_IFF               = 1.0481777545E+00 
  RF_IFF at iteration  = 0
  EF_LPF               = 6.9878516968E-01 
  EF_LPF at iteration  = 0
  FLAG_FF_before_IFF   = false

**********************************Iteration 0***********************************

Local layer results :

Layer of Failure:   1
RF Iteration:        1.04818E+00
Failure Type:       2
Failure Type Short: IFF
  No.      zmi                 s11          s22          s12          e11          e22          e12          RF       FF    IFF
    1   2.75000E-01 upper  1.46425E+02  2.42239E+02 -8.55953E+01  5.92303E-04  2.57382E-02 -1.86077E-02  6.98785E-01 false  true
                    lower  1.30463E+02  1.90633E+02 -6.49725E+01  5.80900E-04  2.02229E-02 -1.41244E-02  8.91677E-01 false  true
    2   6.25000E-02 upper -1.62802E+02  2.05728E+02  8.30620E+00 -1.66093E-03  2.24648E-02  1.80570E-03  8.71399E-01 false false
                    lower  4.91248E+01  6.89951E+01  7.16378E+00  2.24613E-04  7.31518E-03  1.55734E-03  2.58771E+00 false false
    3  -1.50000E-01 upper  9.13867E+02  2.44871E+01 -1.78873E+01  6.83505E-03  7.04741E-04 -3.88854E-03  1.63044E+00 false false
                    lower  1.03964E+02  1.37456E+01 -6.27281E+00  7.54448E-04  1.25866E-03 -1.36365E-03  1.02864E+01 false false
    4  -2.75000E-01 upper  1.36459E+02  1.20731E+01 -6.68778E+00  1.00285E-03  1.01026E-03 -1.45387E-03  9.40972E+00 false false
                    lower -7.03758E+02  2.89188E+00 -6.21177E+00 -5.30947E-03  1.79590E-03 -1.35039E-03  1.42085E+00 false false

**********************************Iteration 1***********************************

Local layer results :

Layer of Failure:   2
RF Iteration:        7.57232E-01
Failure Type:       2
Failure Type Short: IFF
  No.      zmi                 s11          s22          s12          e11          e22          e12          RF       FF    IFF
    1   2.75000E-01 upper  1.53967E+02  4.22359E-04 -1.37153E-04  1.16027E-03  4.50901E-02 -2.98159E-02  9.74232E+00 false  true
                    lower  1.18554E+02  3.31693E-04 -1.02909E-04  8.93397E-04  3.54158E-02 -2.23715E-02  1.26525E+01 false  true
    2   6.25000E-02 upper -2.00350E+02  3.54746E+02  2.32438E+01 -2.25832E-03  3.85675E-02  5.05299E-03  5.04822E-01 false  true
                    lower  5.90613E+01  1.15068E+02  1.94434E+01  2.02279E-04  1.22482E-02  4.22683E-03  1.53934E+00 false  true
    3  -1.50000E-01 upper  1.49278E+03  4.12746E+01 -3.72226E+01  1.11622E-02  1.28834E-03 -8.09187E-03  9.94586E-01 false false
                    lower  8.71857E+01  1.93170E+01 -1.68683E+01  6.16254E-04  1.89313E-03 -3.66702E-03  6.51042E+00 false false
    4  -2.75000E-01 upper  1.74256E+02  1.48355E+01 -1.78599E+01  1.28185E-03  1.22753E-03 -3.88259E-03  6.10697E+00 false false
                    lower -1.28634E+03 -4.29123E+00 -1.62764E+01 -9.68452E-03  2.25278E-03 -3.53835E-03  7.77297E-01 false false

**********************************Iteration 2***********************************

Local layer results :

Layer of Failure:   4
RF Iteration:        2.99695E-01
Failure Type:       1
Failure Type Short: FF
  No.      zmi                 s11          s22          s12          e11          e22          e12          RF       FF    IFF
    1   2.75000E-01 upper  8.47652E+01  1.31662E-03 -2.27759E-04  6.38771E-04  1.41393E-01 -4.95128E-02  1.76959E+01 false  true
                    lower -1.89274E+02  1.03982E-03 -1.60651E-04 -1.42633E-03  1.12208E-01 -3.49241E-02  5.28334E+00 false  true
    2   6.25000E-02 upper  8.51916E+01  1.02597E-03  2.12931E-04  6.41984E-04  1.10140E-01  4.62894E-02  1.76074E+01 false  true
                    lower -8.95722E+01  3.37302E-04  1.43861E-04 -6.74999E-04  3.64580E-02  3.12742E-02  1.11642E+01 false  true
    3  -1.50000E-01 upper  4.01685E+03  1.32697E+02 -1.93606E+02  2.99901E-02  5.79290E-03 -4.20884E-02  3.56037E-01 false false
                    lower  1.77803E+02  3.38541E+01 -1.19125E+02  1.26846E-03  3.26506E-03 -2.58967E-02  1.20286E+00 false false
    4  -2.75000E-01 upper  7.65005E+02  3.63105E+00 -1.15082E+02  5.75726E-03 -1.22374E-03 -2.50178E-02  1.19861E+00  true false
                    lower -3.33293E+03 -8.18870E+01 -8.63026E+01 -2.49435E-02 -1.77248E-03 -1.87614E-02  2.99695E-01  true false

**********************************Iteration 3***********************************

Local layer results :

Layer of Failure:   3
RF Iteration:        9.02625E-02
Failure Type:       1
Failure Type Short: FF
  No.      zmi                 s11          s22          s12          e11          e22          e12          RF       FF    IFF
    1   2.75000E-01 upper  1.40091E+02  7.12815E-03 -1.29541E-03  1.05568E-03  7.66173E-01 -2.81610E-01  1.07073E+01 false  true
                    lower -2.21490E+02  5.34492E-03 -9.41550E-04 -1.66911E-03  5.75190E-01 -2.04685E-01  4.51489E+00 false  true
    2   6.25000E-02 upper  3.46813E+00  5.33357E-03  9.84400E-04  2.61239E-05  5.73494E-01  2.14000E-01  4.32510E+02 false  true
                    lower -3.98830E+00  1.01039E-03  2.99019E-04 -3.00571E-05  1.08652E-01  6.50042E-02  2.50733E+02 false  true
    3  -1.50000E-01 upper  1.26148E+04  3.81123E+02 -4.51975E+02  9.42584E-02  1.43635E-02 -9.82554E-02  1.16203E-01  true false
                    lower -1.10765E+04 -2.37035E+02  1.21063E+02 -8.29697E-02 -2.11610E-03  2.63181E-02  9.02625E-02  true false
    4  -2.75000E-01 upper  2.73977E-05  4.03971E-02 -1.34440E+01 -8.50323E-02 -5.34659E-05 -2.92262E-03  1.11523E+01  true false
                    lower  4.31724E-05  1.32246E-01  2.72131E+02 -2.78717E-01 -7.68747E-05  5.91590E-02  5.51164E-01  true false

**********************************Iteration 4***********************************

Local layer results :

Layer of Failure:   3
RF Iteration:        1.75091E-02
Failure Type:       2
Failure Type Short: IFF
  No.      zmi                 s11          s22          s12          e11          e22          e12          RF       FF    IFF
    1   2.75000E-01 upper  2.24871E+04  2.72183E-01 -5.24793E-02  1.69457E-01  2.92195E+01 -1.14085E+01  6.67050E-02 false  true
                    lower -1.80568E+04  1.94555E-01 -3.41712E-02 -1.36072E-01  2.09580E+01 -7.42851E+00  5.53809E-02 false  true
    2   6.25000E-02 upper -7.43252E+03  1.94019E-01  3.61949E-02 -5.60104E-02  2.08780E+01  7.86845E+00  1.34544E-01 false  true
                    lower  6.24680E+03  2.11264E-03  1.33958E-02  4.70746E-02  2.13985E-01  2.91214E+00  2.40123E-01 false  true
    3  -1.50000E-01 upper -2.60755E-01 -7.94276E-01 -1.28506E+04 -2.89053E-01  5.50113E-01 -2.79360E+00  1.16727E-02  true  true
                    lower  1.01599E-02  3.96277E+00  9.68974E+03 -8.28497E+00 -2.10114E-02  2.10647E+00  1.54793E-02  true  true
    4  -2.75000E-01 upper -4.24712E-02  3.82742E+00 -3.89624E+03 -8.39601E+00  9.00267E-02 -8.47009E-01  3.84930E-02  true false
                    lower -6.26231E-02  7.83597E+00  5.60336E+03 -1.70060E+01  1.32979E-01  1.21812E+00  2.67640E-02  true false

_______________________________________________________________________________
```

### HDF5 output

Using the option `-h"HDF5_OUTPUT.h5"`, a binary HDF5-file is generated as a supplementary output. The HDF5-file contains result values in machine precision of eLamX² and therefore is the suggested output for integrating eLamX² into workflows requiring high precision, e.g., optimization frameworks. Downside is a longer runtime of eLamX², therefore, it is suggested to active the HDF5 output only when necessary.

For viwing HDF5 files, the free [[HDFView Software|https://www.hdfgroup.org/download-hdfview/]] provided by [[HDF Group|https://www.hdfgroup.org/]] is suggested. An online alternative is [[myHDF5|https://myhdf5.hdfgroup.org/]] maintained by the [[European Synchrotron Radiation Facility (ESRF)|https://www.esrf.fr/]].

The HDF5-file created by eLamX² is generally organized as shown [below](#file-organization). The references [#_X_] refer to [explanation](#explanation) _X_ below the chart for details on the items.

#### File organization

```
HDF5_OUTPUT.h5
  |
  +--- elamx version [#1]
  |
  +--- input file [#2]
  |
  +--+ laminates [#3]
  |  |
  |  +--+ LAMINATE_1 [#4]
  |  |  |
  |  |  +--- ABD-Matrix [#5]
  |  |  |
  |  |  +--+ buckling [#6]
  |  |  |  |
  |  |  |  +--+ BUCKLING_1 [#7]
  |  |  |  |  |
  |  |  |  |  +--- D matrix used [#8]
  |  |  |  |  |
  |  |  |  |  +--- Effective aspect ratio [#9]
  |  |  |  |  |
  |  |  |  |  +--- critical load [#10]
  |  |  |  |  |
  |  |  |  |  +--- eigenvalues [#11]
  |  |  |  |  |
  |  |  |  |  +--+ input data [#12]
  |  |  |  |     |
  |  |  |  |     +--- BCx [#13]
  |  |  |  |     |
  |  |  |  |     +--- BCy [#14]
  |  |  |  |     |
  |  |  |  |     +--- plate geometry [#15]
  |  |  |  |     |
  |  |  |  |     +--- term number [#16]
  |  |  |  |
  |  |  |  +--+ BUCKLING_2
  |  |  |  |  |
  |  |  |  :  :
  |  |  |  :  :
  |  |  |
  |  |  +--+ calculation [#17]
  |  |  |  |
  |  |  |  +--+ CALCULATION_1 [#18]
  |  |  |  |  |
  |  |  |  |  +--- global strains [#19]
  |  |  |  |  |
  |  |  |  |  +--- hygrothermal loads [#20]
  |  |  |  |  |
  |  |  |  |  +--+ local layer results [#21]
  |  |  |  |  |  |
  |  |  |  |  |  +--- lower [#22]
  |  |  |  |  |  |
  |  |  |  |  |  +--- upper [#23]
  |  |  |  |  |
  |  |  |  |  +--- mechanical loads [#24]
  |  |  |  |
  |  |  |  +--+ CALCULATION_2
  |  |  |  |  |
  |  |  |  :  :
  |  |  |  :  :
  |  |  |  |
  |  |  |  +--- min RF [#25]
  |  |  |
  |  |  +--+ effective stiffness [#26]
  |  |  |  |
  |  |  |  +--+ with poisson effect [#27]
  |  |  |  |  |
  |  |  |  |  +--- flexural [#28]
  |  |  |  |  |
  |  |  |  |  +--- membrane [#29]
  |  |  |  |
  |  |  |  +--+ without poisson effect [#30]
  |  |  |     |
  |  |  |     +--- flexural [#31]
  |  |  |     |
  |  |  |     +--- membrane [#32]
  |  |  |
  |  |  +--+ last ply failure [#33]
  |  |  |  |
  |  |  |  +--+ LAST_PLY_FAILURE_1 [#34]
  |  |  |  |  |
  |  |  |  |  +--+ RF results [#35]
  |  |  |  |  |  |
  |  |  |  |  |  +--- FF before IFF [#36]
  |  |  |  |  |  |
  |  |  |  |  |  +--- RF first FF [#37]
  |  |  |  |  |  |
  |  |  |  |  |  +--- RF first IFF [#38]
  |  |  |  |  |  |
  |  |  |  |  |  +--- exceedance factor [#39]
  |  |  |  |  |
  |  |  |  |  +--+ input [#40]
  |  |  |  |  |  |
  |  |  |  |  |  +--- degradationfactor [#41]
  |  |  |  |  |  |
  |  |  |  |  |  +--- degradeAllOnFibreFailure [#42]
  |  |  |  |  |  |
  |  |  |  |  |  +--- epsilonAllow [#43]
  |  |  |  |  |  |
  |  |  |  |  |  +--- loads [#44]
  |  |  |  |  |
  |  |  |  |  +--+ iterations [#45]
  |  |  |  |     |
  |  |  |  |     +--+ iteration 0 [#46]
  |  |  |  |     |  |
  |  |  |  |     |  +--- iteration results [#47]
  |  |  |  |     |  |
  |  |  |  |     |  +--+ local layer results [#48]
  |  |  |  |     |     |
  |  |  |  |     |     +--- lower [#49]
  |  |  |  |     |     |
  |  |  |  |     |     +--- upper [#50]
  |  |  |  |     |
  |  |  |  |     +--+ iteration 1
  |  |  |  |     |  |
  |  |  |  |     :  :
  |  |  |  |     :  :
  |  |  |  |
  |  |  |  +--+ LAST_PLY_FAILURE_2
  |  |  |  |  |
  |  |  |  :  :
  |  |  |  :  :
  |  |  |
  |  |  +--+ layup [#51]
  |  |     |
  |  |     +--- angles [#52]
  |  |     |
  |  |     +--- criteria [#53]
  |  |     |
  |  |     +--- materials [#54]
  |  |     |
  |  |     +--- names [#55]
  |  |     |
  |  |     +--- thicknesses [#56]
  |  |     |
  |  |     +--- non-dimensional parameters [#57]
  |  |
  |  +--+ LAMINATE_2
  |  |  |
  |  :  :
  |  :  :
  |
  +--+ materials [#58]
  |  |
  |  +--+ MATERIAL_1 [#59]
  |  |  |
  |  |  +--- properties [#60]
  |  |
  |  +--+ MATERIAL_2
  |  |  |
  |  :  :
  |  :  :
  |
  +--- timestamp [#61]
```

#### Explanations

1. Version of eLamX²

2. Input file used to generate the output

    * _Attributes_
    
        1. `absolute path`: Absolute path of input file
        
        2. `filename`: Filename of input file

        3. `md5 checksum`: MDF5 checksum of input file generated when read by eLamX²

3. Group of laminates

4. Name of first laminate as defined in input

    * _Attributes_
    
        1. `symmetric`: Flag, if laminate is symmtric (true) or not (false)
        
        2. `total number of layers`: Total number of layers

        3. `total thickness`: Total thickness of laminate

5. $`\mathbf{ABD}`$-matrix of laminate

6. Group of buckling analysis results

7. Name of first buckling analysis as defined in input

8. $`\mathbf{D}`$-matrix used for stability analysis

    * _Attributes_
    
        1. `D matrix option`: Chosen option for $`\mathbf{D}`$-matrix (see remark in [stability module](Stability-module#d-matrix-options))

9. Effective aspect ratio $`\bar{\alpha}`$ (see [stability module](Stability-module#4---info)), unless stiffeners were specified. If stiffeners are specified, this variable will not be given.

10. Critical load given by following columns (see [stability analysis theory](Stability-analysis#solving)):

    * `nx_crit`: critical load $n_{x}^{crit}$,

    * `ny_crit`: critical load $n_{y}^{crit}$,

    * `nxy_crit`: critical load $n_{xy}^{crit}$.

11. Eigenvalues given in ascending order

    * _Attributes_
    
        1. `number of eigenvalues`: Number of eigenvalues given as result

12. Group of input data for buckling module

13. Boundary condition in x-direction

14. Boundary condition in y-direction

15. Plate geometry, organized columnwise as:

    * `length`: Length of plate

    * `width`: Width of plate

16. Term number of trial functions, organized columnwise as:

    * `m (x)`: Term number in x-direction

    * `n (y)`: Term number in y-direction

17. Group of calculation module results

18. Name of first calculation as defined in input

19. Global laminate strains, as explained in the [Classical Laminate Theory section](Classical-Laminate-Theory#constitutive-equation), organized columnwise:

    * `exx`: Global strain $\varepsilon_{x}$,

    * `eyy`: Global strain $\varepsilon_{y}$,

    * `gxy`: Global strain $\gamma_{xy}$,

    * `kxx`: Global curvature $\kappa_{x}$,

    * `kxx`: Global curvature $\kappa_{y}$,

    * `kxy`: Global curvature $\kappa_{xy}$.

20. Hygothermal loads (see [Classical Laminate Theory section](Classical-Laminate-Theory#constitutive-equation), organized columnwise:

    * `nxx`: Hygrothermal section force $`n_{x,hygrotherm}`$

    * `nyy`: Hygrothermal section force $`n_{y,hygrotherm}`$

    * `nxy`: Hygrothermal section force $`n_{xy,hygrotherm}`$

    * `mxx`: Hygrothermal section moment $`m_{x,hygrotherm}`$

    * `myy`: Hygrothermal section moment $`m_{y,hygrotherm}`$

    * `mxy`: Hygrothermal section moment $`m_{xy,hygrotherm}`$

    * `deltaT`: Temperature difference $`\Delta T`$

    * `deltac`: Relative moisture difference $`\Delta c`$

21. Group of local layer results

22. Local stresses, strains and reserve factors on the lower side of each layer (rowwise), organized columnwise as:
    
    * `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
    
    * `s22`: local layerwise transverse stress $`\sigma_{22}`$,
    
    * `s12`: local layerwise shear stress $`\tau_{12}`$,
    
    * `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
    
    * `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
    
    * `e12`: local layerwise shear strain $`\gamma_{12}`$,
    
    * `RF`: layerwise reserve factor according to the failure criterion defined.

23. Local stresses, strains and reserve factors on the upper side of each layer (rowwise), organized columnwise as:
    
    * `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
    
    * `s22`: local layerwise transverse stress $`\sigma_{22}`$,
    
    * `s12`: local layerwise shear stress $`\tau_{12}`$,
    
    * `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
    
    * `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
    
    * `e12`: local layerwise shear strain $`\gamma_{12}`$,
    
    * `RF`: layerwise reserve factor according to the failure criterion defined.

24. Mechanical loads (see [Classical Laminate Theory section](Classical-Laminate-Theory#constitutive-equation)), organized columnwise:

    * `nxx`: Section force $`n_{x}`$

    * `nyy`: Section force $`n_{y}`$

    * `nxy`: Section force $`n_{xy}`$

    * `mxx`: Section moment $`m_{x}`$

    * `myy`: Section moment $`m_{y}`$

    * `mxy`: Section moment $`m_{xy}`$

25. Information on mimimum total reserve factor over all CLT calculations of the laminate, organized columnwise:

    * `RF`: Value of minimum total reserve factor

    * `calculation`: Name of calculation with minimum total reserve factor

    * `layer`: Number of layer with minimum total reserve factor

    * `position`: Position of minimum total reserve factor on layer (possible values: upper/lower)

26. Group of effective stiffnesses (see [notes on engineering constants](Calculation-module#notes-on-the-engineering-constants)).

27. Effective stiffnesses with Poisson effect

28. Flexural effective stiffnesses with Poisson effect, organized columnwise:

    * `Exx`: Engineering constant $`E_{x}`$ with Poisson effect

    * `Eyy`: Engineering constant $`E_{y}`$ with Poisson effect

    * `Gxy`: Engineering constant $`G_{xy}`$ with Poisson effect

    * `vxy`: Engineering constant $`\nu_{xy}`$ with Poisson effect

    * `vyx`: Engineering constant $`\nu_{yx}`$ with Poisson effect

29. Membrane effective stiffnesses with Poisson effect, organized columnwise:

    * `Exx`: Engineering constant $`E_{x}`$ with Poisson effect

    * `Eyy`: Engineering constant $`E_{y}`$ with Poisson effect

    * `Gxy`: Engineering constant $`G_{xy}`$ with Poisson effect

    * `vxy`: Engineering constant $`\nu_{xy}`$ with Poisson effect

    * `vyx`: Engineering constant $`\nu_{yx}`$ with Poisson effect

30. Effective stiffnesses without Poisson effect

31. Flexural effective stiffnesses without Poisson effect, organized columnwise:

    * `Exx`: Engineering constant $`E_{x}`$ without Poisson effect

    * `Eyy`: Engineering constant $`E_{y}`$ without Poisson effect

    * `Gxy`: Engineering constant $`G_{xy}`$ without Poisson effect

32. Membrane effective stiffnesses without Poisson effect, organized columnwise:

    * `Exx`: Engineering constant $`E_{x}`$ without Poisson effect

    * `Eyy`: Engineering constant $`E_{y}`$ without Poisson effect

    * `Gxy`: Engineering constant $`G_{xy}`$ without Poisson effect

33. Group of last ply failure analysis results

34. Name of first last ply failure analysis as defined in input

35. Results of total reserve factors

36. Flag if fiber failure occurde before inter-fiber failure (boolean value: false/true)

37. Information on reserve factor of first fiber failure, organized columnwise:

    * `RF`: Value of reserve factor of first fiber failure

    * `iteration`: Number of iteration in which first fiber failure occured

38. Information on reserve factor of first inter-fiber failure, organized columnwise:

    * `RF`: Value of reserve factor of first inter-fiber failure

    * `iteration`: Number of iteration in which first inter-fiber failure occured

39. Information on exceedance factor, organized columnwise:

    * `RF`: Value of exceedance factor

    * `iteration`: Number of iteration in which exceedance factor was set

40. Group of input data for last ply failure analysis

41. Value of degradation factor

42. Boolean value (`true` or `false`) specifiying if all stiffness values are reduced in case of a fiber failure

43. Maximum allowable strain $`\varepsilon_{Allow}`$

44. Mechanical loads, organized columnwise:

    * `nxx`: Section force $`n_{x}`$

    * `nyy`: Section force $`n_{y}`$

    * `nxy`: Section force $`n_{xy}`$

    * `mxx`: Section moment $`m_{x}`$

    * `myy`: Section moment $`m_{y}`$

    * `mxy`: Section moment $`m_{xy}`$

    * `jA`: Ultimate load factor $`j_{A}`$

45. Group of iteration results

46. Group of results of first iteration

47. Summary of results of iteration, organized columnwise:

    * `layer of failure`: Number of layer with minimum reserve factor

    * `RF iteration`: Number of layer with minimum reserve factor

    * `failure type`: Code of failure type (relevant for minimum reserve factor) in iteration (1 - fiber failure, 2 - inter-fiber failure)

    * `failure type short`: Verbosed code of failure type (relevant for minimum reserve factor) in iteration (FF - fiber failure, IFF - inter-fiber failure)

48. Group of local layer results

49. Local stresses, strains and reserve factors on the lower side of each layer (rowwise), organized columnwise as:

    * `number`: Number of layer

    * `zmi`: z-position of midsurface of layer
    
    * `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
    
    * `s22`: local layerwise transverse stress $`\sigma_{22}`$,
    
    * `s12`: local layerwise shear stress $`\tau_{12}`$,
    
    * `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
    
    * `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
    
    * `e12`: local layerwise shear strain $`\gamma_{12}`$,
    
    * `RF`: layerwise reserve factor according to the failure criterion defined
    
    * `FF`: flag, if fiber failure occured (true) or not (false),
    
    * `IFF`: flag, if fiber failure occured (true) or not (false).

50. Local stresses, strains and reserve factors on the upper side of each layer (rowwise), organized columnwise as:

    * `number`: Number of layer

    * `zmi`: z-position of midsurface of layer
    
    * `s11`: local layerwise longitudinal stress $`\sigma_{11}`$,
    
    * `s22`: local layerwise transverse stress $`\sigma_{22}`$,
    
    * `s12`: local layerwise shear stress $`\tau_{12}`$,
    
    * `e11`: local layerwise longitudinal strain $`\varepsilon_{11}`$,
    
    * `e22`: local layerwise transverse stress $`\varepsilon_{22}`$,
    
    * `e12`: local layerwise shear strain $`\gamma_{12}`$,
    
    * `RF`: layerwise reserve factor according to the failure criterion defined,
    
    * `FF`: flag, if fiber failure occured (true) or not (false),
    
    * `IFF`: flag, if fiber failure occured (true) or not (false).

51. Group of stacking information of laminate

52. Angle in degrees of each layer (layers organized rowwise)

53. Defined failure criterion of each layer (layers organized rowwise)

54. Material name of each layer (layers organized rowwise)

55. Names of each layer (layers organized rowwise)

56. Thicknesses of each layer (layers organized rowwise)

57. Non-dimensional parameters (see [non-dimensional parameters](Calculation-module#5---non-dimensional-parameters)), organized columnwise:

    * `beta_D`: Seydel's orthotropy parameter $`\beta_{D}`$,

    * `nu_D`: Transverse contraction parameter $`\nu_{D}`$,

    * `gamma_D`: Anisotropy parameter $`\gamma_{D}`$,

    * `delta_D`: Anisotropy parameter $`\delta_{D}`$.

58. Group of materials´

59. Name of first material as defined in input

60. Material properties, organized columnwise:

    * `E11`: Stiffness of the layer in fiber direction $`E_{\parallel}`$

    * `E22`: Stiffness of the layer orthogonal to fiber direction $`E_{\perp}`$

    * `v12`: Poisson's ratio $`\nu_{\parallel\perp}`$

    * `G12`: Shear modulus $`\G_{\parallel\perp}`$

    * `rho`: Density $`\rho`$

    * `a11`: Longitudinal coefficient of thermal expansion $`\alpha_{\parallel}`$

    * `a22`: Transverse coefficient of thermal expansion $`\alpha_{\perp}`$

    * `b11`: Longitudinal coefficient of hygral expansion $`\beta_{\parallel}`$

    * `b22`: Transverse coefficient of hygral expansion $`\beta_{\perp}`$

    * `S11T`: Longitudinal tensile strength $`X_{t}`$

    * `S22T`: Transverse tensile strength $`Y_{t}`$

    * `S11C`: Longitudinal compressive strength $`X_{c}`$

    * `S22C`: Transverse compressive strength $`Y_{c}`$

    * `S12`: Shear strength $`SC`$

    * `alpha (Autodesk Helius Hashin)`: Additional value for Autodesk Helius Hashin failure criterion $`\alpha`$

    * `G1c(LS-DYNA Daimler-Camanho)`: Additional value for Daimler-Camanho LS-DYNA failure criterion $`G_{Ic(L)}`$

    * `lambda_min (Puck)`: Additional value for Puck failure criterion $`\lambda_{min}`$

    * `F12_stern (TsaiWu)`: Additional value for Tsai-Wu failure criterion $`F_{12}^{\star}`$

    * `alpha_0 (LaRC03 ANSYS)`: Additional value for LaRC03 ANSYS failure criterion $`\alpha_{0}`$

    * `p_spd (Puck)`: Additional value for Puck failure criterion $`p_{\perp\parallel c}`$

    * `beta (Chang-Chang MAT054 LS-DYNA)`: Additional value for Chang-Chang MAT054 LS-DYNA failure criterion $`\beta`$

    * `F12_stern (ZTL)`: Additional value for ZTL failure criterion $`F_{12}^{\star}`$

    * `G1c(LaRC03ANSYS)`: Additional value for LaRC03 ANSYS failure criterion $`G_{Ic(L)}`$

    * `R_mt (Rotem)`: Additional value for Rotem failure criterion $`R_{mt}`$

    * `F12_stern (Tsai-Wu Autodesk Helius)`: Additional value for Tsai-Wu Autodesk Helius failure criterion $`F_{12}^{\star}`$

    * `eps_x (MaxStrain)`: Additional value for maximum strain failure criterion $`\varepsilon_{x}`$

    * `eps_y (MaxStrain)`: Additional value for maximum strain failure criterion $`\varepsilon_{y}`$

    * `F12_stern (Tsai-Wu Abaqus)`: Additional value for Tsai-Wu Abaqus failure criterion $`F_{12}^{\star}`$

    * `beta (TsaiWu MAT055 LS-DYNA)`: Additional value for Tsai-Wu MAT055 LS-DYNA failure criterion $`\beta`$

    * `R_mc (Rotem)`: Additional value for Rotem failure criterion $`R_{mc}`$

    * `gamma_xy (MaxStrain)`: Additional value for maximum strain failure criterion $`\gamma_{xy}`$

    * `G2c(LS-DYNA Daimler-Camanho)`: Additional value for Daimler-Camanho LS-DYNA failure criterion $`G_{IIc(L)}`$

    * `mue_sp (FMC)`: Additional value for [[FMC|Failure Mode Concept (FMC) criterion]] failure criterion $`\mu_{\perp\parallel}`$

    * `sigma_biax (Tsai-Wu Autodesk Helius)`: Additional value for Tsai-Wu Autodesk Helius) failure criterion $`\sigma_{biax}`$

    * `G2c(LaRC03 ANSYS)`: Additional value for LaRC03 ANSYS failure criterion $`G_{IIc(L)}`$

    * `Global (MaxStrain)`: Additional value for maximum strain failure criterion $`\text{use global strains (> 0.5)}`$

    * `p_spz (Puck)`: Additional value for Puck failure criterion $`p_{\perp\parallel t}`$

    * `E_m (Rotem)`: Additional value for Rotem failure criterion $`E_{m}`$

    * `alpha_0 (Daimler-Pinho)`: Additional value for Daimler-Pinho LS-DYNA failure criterion $`\alpha_{0}`$

    * `m (FMC)`: Additional value for [[FMC|Failure Mode Concept (FMC) criterion]] failure criterion $`m`$

    * `a0 (Puck)`: Additional value for Puck failure criterion $`\a_{0}`$

    * `R23 (Helius Hashin)`: Additional value for Autodesk Helius Hashin failure criterion $`R_{23}`$

    * `sigma_biax (TsaiWu Abaqus)`: Additional value for Tsai-Wu Abaqus failure criterion $`\sigma_{biax}`$

61. Timestamp of eLamX² execution generating this output file

## Running multiple instances in parallel

Multiple instances of eLamX² can be run parallel in batch mode when an application data directory is uniquely specified for each instance. This can be done by adding the option `--userdir`. With `$ELAMX_APP_DATA_1` and `$ELAMX_APP_DATA_2` defining two unique application data directories, two instances could be run for example as:

*First instance*

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --userdir $ELAMX_APP_DATA_1 --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt"

*Second instance*

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --userdir $ELAMX_APP_DATA_2 --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt"

The application data directories do not need to exist before. In this case, eLamX² is running with default settings which should not make any difference in batch mode.
