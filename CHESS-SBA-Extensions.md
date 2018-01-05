# Overview

In order to execute the State-Based Analysis plugin, the system/software/hardware architecture needs to be extended with information about failure behavior of components, and failure propagation. This is done by means of the CHESS-SBA extensions, which are part of the **CHESS Dependability Profile**, i.e., a set of UML stereotypes to be attached to architecture elements.

## Supported Views

CHESS-SBA can be executed at system, software, or hardware level, or a combination thereof. Information on [allocation](Modeling-the-Architecture#Allocation) allows the analysis to be extecuted on the software and hardware architectures together. 

The annotation with CHESS-SBA extensions can be performed on specific views only:
- **System View** for system elements.
- **Extra-Functional View** for software elements. This view is activated as sub-view of the _Component View_, by clicking the _Activate Extra-Functional View_ button in the toolbar.
![Activate Extra-Functional View](images/views-activate-extrafunctional.png "Activate Extra-Functional View")
- **Dependability View** for hardware elements. This view is activated as sub-view of the _Deployment View_, by clicking the _Activate Dependability View_ button in the toolbar.
![Activate Dependability View](images/views-activate-dependability.png "Activate Dependability View")
- **Dependability Analysis View**, for the specification of analysis objectives and metrics. This is a sub-view of the _Analysis View_, and can be reached vie the model explorer.

## Notation

### Numerical Values

- Scientific notation is supported. So, for example, the number `0.000001` can be written as `1.0E-6`.
- Although we use some time-related attributes, unit of measurements are never specified in CHESS-SBA models. 
It is assumed that **the same unit of measurement is used across the model** for time-related quantities.
For example, if fault ocurrence rates are specified in _1/hours, then also propagation delays should be specified in _hours_.

### Probability Distributions

### Failure Modes

# Components

# Propagation Paths

# Modeling Redundancy

# Maintenance

# Metrics
