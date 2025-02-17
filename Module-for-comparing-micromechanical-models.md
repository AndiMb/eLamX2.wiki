## General

This module can be used to compare different micromechanical models implemented in eLamX² [[1]](#1). The representation is based on the fiber volume content of the resulting single layer material. This serves as a visual representation of the model differences, so that it can also be discussed why some models only have a limited range of validity with regard to the fiber volume content, such as the Puck model.

To use the module, the definition of at least one fiber material and at least one matrix material is mandatory.

The following micromechanical models are currently implemented in eLamX²:

* Abolin'sh [[2]](#2),
* Chamis [[3]](#3),
* HSB 37102-02,
* HalpinTsai [[4]](#4), [[5]](#5),
* Hopkins & Chamis [[6]](#6),
* Rule of mixture,
* Puck [[7]](#7).

## Structure

[[images/micromechanics.png|Micromechanics module]]

### 1 - Selection of the fiber and matrix material

In order to compare the models with each other, a matrix and a fiber material must be selected, which are then offset against each other using different fiber volume contents. 

This is done using the two combo boxes.

### 2 - Target value selection

The representation is always carried out for a stiffness property of the single layer material. The following properties are available for selection:

* Young's modulus in fiber direction $E_{\parallel}$,
* Young's modulus transverse to the fiber direction $E_{\perp}$,
* Transverse contraction number $\nu_{\parallel \perp}$,
* Shear modulus $G_{\parallel \perp}$.

### 3 - Selection of the micromechanical model

This table lists all available micromechanical models. At this point, you can use the checkbox to select which models should be displayed. In order to be able to quickly assign the models to the graphs, the legend is located under the graph and the colors are also displayed in the table.

### 4 - Representation

In this diagram, the target variable is displayed above the fiber volume content.

<a id="1">[1]</a> *D. Maslonka*.
**Mikromechanische Modellierungsansätze für die Berechnung von Faser-Kunststoff-Verbunden**.
ILR –LFT G 10-06, Technische Universität Dresden, März 2010.

<a id="2">[2]</a> *D.S. Abolin'sh*.
**Compliance tensor for an elastic material reinforced in one direction**.
Polymer Mechanics, 1(4):28-32, 1965. [![DOI:10.1007/BF00858888](https://zenodo.org/badge/DOI/10.1007/BF00858888.svg)](https://doi.org/10.1007/BF00858888)

<a id="3">[3]</a> *C.C. Chamis*.
**Simplified composite micromechanics equations for strength, fracture toughness and environmental effects**.
SAMPE Quart., 15:41–55, 1984.

<a id="4">[4]</a> *Stephen Tsai*.
**Introduction to composite materials**.
Technomic Pub, Westport, Conn, 1980.

<a id="5">[5]</a> *P. K. Mallick*.
**Fiber-reinforced composites materials, manufacturing, and design**.
M. Dekker, New York, N.Y, 1993.

<a id="6">[6]</a> *Ronald Gibson*.
**Principles of composite material mechanics**.
CRC Press, Boca Raton, FL, 2007.

<a id="7">[7]</a> *Kurt Moser*.
**Faser-Kunststoff-Verbund : Entwurfs- und Berechnungsgrundlagen**.
VDI-Verl, Düsseldorf, 1992.