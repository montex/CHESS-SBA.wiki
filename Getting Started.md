# PolarSys CHESS

[PolarSys CHESS](https://www.polarsys.org/projects/polarsys.chess/) provides a model-driven, component-based, methodology and tool support for the development of high-integrity systems for different domains, with a strong focus on the modeling and analysis of non-functional properties and constraints.

The PolarSys CHESS toolset is composed by: i) a custom modeling language based on UML, called CHESS ML; ii) extensions to the Papyrus UML graphical editor; iii) model validators; iv) a set of model transformations enabling the automated execution of different techniques for the analysis of non-functional properties; and v) a set of code generators toward multiple language targets.

# CHESS-SBA

The CHESS **State-Based Analysis** plugin (**CHESS-SBA**) performs quantitative dependability analysis using a variant of the [Stochastic Petri Nets (SPN)][1] formalism. It is not possible to run it as a standalone program (_yet!_), but can only be used as part of the [PolarSys CHESS](http://polarsys.org/chess/) framework.

## Transformation Chain

![CHESS-SBA Transformation Chain](images/transformation-chain.png "CHESS-SBA Transformation Chain")

## Backannotation

![CHESS-SBA Backannotation](images/backannotation.png "CHESS-SBA Backannotation")

[1]: http://ieeexplore.ieee.org/document/297939/

# Installation
