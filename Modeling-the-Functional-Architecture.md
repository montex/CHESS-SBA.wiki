# Architecture Modeling

PolarSys CHESS supports the modeling of the architecture at system, software, and hardware levels.
This is done using:
- _SysML Block Definition Diagrams_ and _SysML Internal Block Diagrams_ in the **System View** (system architecture)
- _UML Class Diagrams_ and _UML Composite Structure Diagrams_ in the **Functional View** (software architecture) and in the **Deployment View** (hardware architecture).

You don't need to define all the three architectures in order to execute CHESS-SBA. If you define one, two, or all of them, depends on the nature of your project and the current stage of its development.

Here we detail the minimal steps to model each of the three architectures. Real-life architectures can be more complex and organized in multiple hierarchical diagrams. Further examples can be found in the [examples section](Examples).

## System Architecture

The first step consists in creating a new `Block Definition Diagram` in the System View, which will hold the definition of all blocks of the system architecture. In fact, system-level "components" are modeled using SysML `«Block»` elements. Add all the needed block in the diagram. Consider that the same block can be instantiated multiple times, therefore there is no need to create multiple copies of identical blocks.

Blocks can have _ports_, which are modeled using the `«FlowPort»` construct. 
A `«FlowPort»` is an interaction point through which input and/or output of items such as data, material, or energy may flow. The `direction` property of a `«FlowPort»` can be `in`, `out`, or `inout`, depending on the direction in which data/material/energy flow between elements.

> **Note:** Only blocks that have at least one port are considered in CHESS-SBA.

![Block Definition Diagram](images/system-example-bdd.png "Block Definition Diagram")

Then, after having defined which are the block that take part in the architecture, and which are their interaction points, the second step is to detail the internal structure of composite components, that is, how the components are arranged.

To do this, create an `Internal Block Diagram` for each block that you wish to detail, and add _instances_ of the previously defined bloks as _parts_ of the composite element.
In this simple example, _GasSensor_, _ManualGasDetection_, and _GasDetectionFunction_ are parts of the _GasDetectionSystem_ element.

> **Note:** In order for CHESS-SBA to correctly infer propagation paths, it is imporant that ports of the containing element are correctly delegated to its subcomponents.

![Internal Block Diagram](images/system-example-ibd.png "Internal Block Diagram")

## Software Architecture

## Hardware Architecture

# Generation of Instances
