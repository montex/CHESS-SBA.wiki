# Approach

PolarSys CHESS supports the modeling of the architecture at system, software, and hardware levels.
This is done using:
- _SysML Block Definition Diagrams_ and _SysML Internal Block Diagrams_ in the **System View** (system architecture)
- _UML Class Diagrams_ and _UML Composite Structure Diagrams_ in the **Functional View** (software architecture) and in the **Deployment View** (hardware architecture).

You don't need to define all the three architectures in order to execute CHESS-SBA. If you define one, two, or all of them, depends on the nature of your project and the current stage of its development.

Here we detail the minimal steps to model each of the three architectures. Real-life architectures can be more complex and organized in multiple hierarchical diagrams. Further examples can be found in the [examples section](Examples).

# System Architecture

The first step consists in creating a new `Block Definition Diagram` in the **System View**, which will hold the definition of all the blocks of the system architecture. In fact, system-level "components" are modeled using SysML `«Block»` elements. Add all the needed block in the diagram. Consider that the same block can be instantiated multiple times, therefore there is no need to create multiple copies of identical blocks.

Blocks can have _ports_, which are modeled using the `«FlowPort»` construct. 
A `«FlowPort»` is an interaction point through which input and/or output of items such as data, material, or energy may flow. The `direction` property of a `«FlowPort»` can be `in`, `out`, or `inout`, depending on the direction in which data/material/energy flow between elements.

![System Architecture - Block Definition Diagram](images/sys-example-bdd.png "System Architecture - Block Definition Diagram")

Then, after having defined which are the block that take part in the architecture, and which are their interaction points, the second step is to detail the internal structure of composite components, that is, how the components are arranged.

To do this, create an `Internal Block Diagram` for each block that you wish to detail, and add _instances_ of the previously defined blocks as _parts_ of the composite element.
In this simple example, _GasSensor_, _ManualGasDetection_, and _GasDetectionFunction_ are parts of the _GasDetectionSystem_ element.

![System Architecture - Internal Block Diagram](images/sys-example-ibd.png "System Architecture - Internal Block Diagram")

# Software Architecture

In general, the modeling of the software architecture follows a similar approach: UML Class Diagrams to model the set of available components, and UML Composite Structure Diagrams to model the internal sturcture of composite components. However, the CHESS methodology prescribes a stricter process for the definition of the software architecture, which is detailed in the [CHESS Toolset User Guide](https://www.polarsys.org/chess/publis/CHESSToolset_UserGuide.pdf). We summarize such process in the following. We recall that this process is performed in the **Functional View**.

## Interfaces

Interfaces of software components need to be defined first. This is done using a `Class Diagram`. Components will be allowed to communicate using such interfaces only.

![Interfaces](images/sw-example-interfaces.png "Interfaces")

## Component Types

Then, _component types_ should be defined. A component type defines the provided and required interfaces of a component, but not its actual implementation. Component types are added in the `Class Diagram` using the ad-hoc element in the CHESS palette, which creates a UML `«Component»` with the `«ComponentType»` stereotype.

![Component types](images/sw-example-ctypes.png "Component types")

After adding component types to the model, it is necessary to actually define which interfaces they provide/require. This is done by creating a new `Composite Structure Diagram` for each of them, where ports (`«ClientServerPort»` elements) can be added to the component type. By selecting a newly created port, a `Marte` tab appears in the properties page, where the provided or required interfaces can be selected, among those present in the model.
In this example, we also set the `type` of the port to the corresponding interfaces. This however is not required and was done only for the cosmetic effect of visualizing the interface alongside the port.

![Component type ports](images/sw-example-csd-simple.png "Component type ports")
![Specification of provided and required interfaces](images/sw-example-csd-provided-marte.png "Specification of provided and required interfaces")

Following the specification of provided and required interfaces in the `Marte` tab, the tool _automatically_ creates the corresponding `Dependency` and `Realization` relations between the component type and the involved interfaces, as well as the operations that the component need to implement.
Such relations are created in the of the Model Explorer only, and must be dragged onto the Class Diagram to visualize them. 

![Component types and their dependencies](images/sw-example-ctypes-dependencies.png "Component types and their dependencies")

## Component Implementations

The software elements that can be actually instantiated in the software architecture are _component implementations_. Component implementations need to be defined in a Class Diagram, still using the specific button in the CHESS palette. The button creates a UML `«Component»` with the `«ComponentImplementation»` stereotype. Each component implementation must reference its type, that is, it must have a `Realization` relation with a `«ComponentType»`. Based on these relations, the operations that the component must implement are automatically derived.

![Component implementations](images/sw-example-cimpl.png "Component implementations")

## Composites

A component can be implemented as an aggregation of sub-components. That is, a `«ComponentImplementation»` can be a composite element. In this case its `parts` are specified using a `Composite Structure Diagram`. Note that specifing the internal structure **is allowed for component implementations only**. Component types only define provided and required interfaces, and do not provide details on the internal implementation.

Even when no composite component implementation exists, we need to define how the top-level components are connected together.
For this purpose, a fictional UML `Component` (in our case _SwSystem_) is added to the Class Diagram, to represent the entire software system.

![Software Architecture - Final Class Diagram](images/sw-example-swsystem.png "Software Architecture - Final Class Diagram")

_Instances_ of the defined component implementations, modeled as UML `Part` elements, form its internal structure. The associated `Composite Structure Diagram` defines the
how component instances are connected together.
The same approach is used when defining the internal structure of a composite component implementation.

![SwSystem internal structure](images/sw-example-swsystem-csd.png "SwSystem internal structure")

# Hardware Architecture

The modeling of the hardware architecture is similar to the [modeling of the system architecture](#system-architecture), with the main differences of being performed in the Deployment View, and with UML constructs.

The first step consists in creating a new `Class Diagram` in the **Deployment View**, which will hold the definition of all the components of the hardware architecture. Hardware components are modeled as proper UML `«Component»` elements. Also in this case, consider that the same component can be instantiated multiple times.
Also hardware components can have ports, which are modeled using the `«FlowPort»` construct from MARTE. At the hardware level, a `«FlowPort»` models data flow-oriented communication between components, where messages that flow across ports represent data items.
The `direction` property of a `«FlowPort»` can be `in`, `out`, or `inout`, depending on the direction in which data flows between elements.

Ports at the hardware level do not need to have an explicit interface associated to them (the same applies to system-level modeling). Also, the notion of component implementation do not apply. Therefore, the modeling is simpler with respect to the software architecture.

![Hardware Architecture - Class Diagram](images/hw-example-cd.png "Hardware Architecture - Class Diagram")

Then, after having defined which are the block that take part in the architecture, the second step is to detail the internal structure of composite components, that is, how the components are arranged and connected.
To do this, create a `Composite Structure Diagram` for each component that you wish to detail, and add _instances_ of the previously defined components as _parts_ of the composite element. 

![Hardware Architecture - Composite Structure Diagram](images/hw-example-csd.png "Hardware Architecture - Composite Structure Diagram")

When modeling the hardware or the system architecture, ports can be defined either during the specification of components (`Class Diagram` or `Block Definition Diagram`), or during their instantiation as parts of a composite (`Composite Structure Diagram` or `Internal Block Diagram`). The two approaches are equivalent, and the resulting models are identical in terms of structure.

# Generation of Instances

You may have noticed that `Composite Structure Diagrams` only supports the specification of one level of composition.
That is, it is not possible to model, in the same diagram, a situation for which component `A` is a composition of `B` and `C` and, in turn, `C` is a composition of `D` and `E`.

To model this with the available UML diagrams, one would need to create two separate `Composite Structure Diagrams`, one in which `A` is modeled as a composition of `B` and `C`, and another in which `C` is modeled as a composition of `D` and `E`. The same applies to SysML `Internal Block Diagrams`.

The PolarSys CHESS framework contains a feature to **automatically generate the complete tree of instances** from a set of `Composite Structure Diagrams` or `Internal Block Diagrams`. This feature is called _Build Instances_ and it is available for `«Component»` and `«Block»` elements that have been assigned the `«CHGaResourcePlatform»` stereotype from CHESS ML.
Typically, the top-level elements of the system, software, and hardware architectures are assigned the `«CHGaResourcePlatform»` stereotype.

The feature is activated by right-clicking on the element in the model explorer, selecting _CHESS_, and then _Build Instances_.

![CHESS Build Instances](images/buildinstances-swsystem.png "CHESS Build Instances")

The tool generates, in the same model, a new UML `Package`, containing the tree of instances having the element with the `«CHGaResourcePlatform»` stereotype as root.
The package is composed of `InstanceSpecification` elements, obtained by the specification of composites given in `Composite Structure Diagrams` (or `Internal Block Diagrams`).
Note that instances are generated for components/blocks, as well as for connectors that connect them. The result of applying _Build Instances_ to the _SwSystem_ component previously defined is shown in the image below.

![Result of applying Build Instances on the SwSystem component](images/buildinstances-swsystem-package.png "Result of applying Build Instances on the SwSystem component")

This facility has several advantages. It allows the user to verify that the intended structure of the system/software/hardware architecture is correct; it permits to differentiate between component-level and instance-level properties, and simplifies the application of transformation algorithms.
Besides that, running the _Build Instances_ command is a **pre-requisite for running CHESS-SBA**, as well as other analysis techniques.
Further details will be provided when [detailing the CHESS-SBA workflow](CHESS-SBA-Workflow). Running the command multiple times simply overwrite what has been generated previously.

# Allocation
Finally, PolarSys CHESS allows the modeler to specify the allocation of software to hardware. This is used for several purposes in different analysis techniques. In CHESS-SBA, is one of the means used to derive propagation paths.

For each _software component instance_, allocation specifies the _hardware component instance_ on which it is allocated, thus creating links between the software and the hardware architectures. In CHESS ML, allocation is modeled by a UML `Comment` with the `«Assign»` stereotype, which is directly available in the CHESS palette. 
The `from` attribute accepts a set of software instances, while the `to` attribute accepts a single hardware instance. 
Typically, allocation comments are attached to the top-level component of the hardware architecture. 

![Modeling allocation with «Assign»](images/assign.png "Modeling allocation with «Assign»")

Note that **allocation works on component instances**. That is, the `from` and `to` fields should contain `InstanceSpecification` elements generated by the _Build Instances_ command. Therefore, the _Build Instance_ command should be executed before, both on the top-level software component, as well as on the top-level hardware component.

***

Now let's understand [how to attach CHESS-SBA dependability annotations to the defined architecture](CHESS-SBA-Extensions).
