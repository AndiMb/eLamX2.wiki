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

The file consists of two main blocks, the materials block

```xml
    <materials>
        ...
    </materials>
```

and the laminates block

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

Material properties which are not specified in the _buckling_ block are copied from the original material's definition.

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

* Regular output: output as an ASCII file with limited precision

* HDF5 output: output as a binary file in [[HDF5|https://www.hdfgroup.org/solutions/hdf5/]] format with machine precision

### Regular output

### HDF5 output

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt" -h"HDF5_OUTPUT.h5"

## Running multiple instances in parallel

Multiple instances of eLamX² can be run parallel in batch mode when an application data directory is uniquely specified for each instance. This can be done by adding the option `--userdir`. With `$ELAMX_APP_DATA_1` and `$ELAMX_APP_DATA_2` defining two unique application data directories, two instances could be run for example as:

*First instance*

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --userdir $ELAMX_APP_DATA_1 --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt"

*Second instance*

    $ELAMX_EXEC -J-Dnetbeans.logger.console=false --userdir $ELAMX_APP_DATA_2 --nosplash --nogui -J-Djava.awt.headless=true -i"INPUT.elamx" -o"OUTPUT.txt"

The application data directories do not need to exist before. In this case, eLamX² is running with default settings which should not make any difference in batch mode.
