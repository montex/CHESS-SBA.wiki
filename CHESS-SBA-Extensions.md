# Overview

In order to execute the State-Based Analysis plugin, the system/software/hardware architecture needs to be extended with information about failure behavior of components, and failure propagation. This is done by means of the CHESS-SBA extensions, which are part of the **CHESS Dependability Profile**, i.e., a set of UML stereotypes to be attached to architecture elements.

## Views

CHESS-SBA can be executed at system, software, or hardware level, or a combination thereof. Information on [allocation](Modeling-the-Architecture#Allocation) allows the analysis to be extecuted on the software and hardware architectures together. Links between the system architecture and the software or hardware architectures are not taken into account at the moment.

The annotation of CHESS-SBA elements is done in specific views:
- **System View** for system elements.
- **Extra-Functional View** for software elements. This view is activated as sub-view of the **Component View**, by clicking the _Activate Extra-Functional View_ button in the toolbar.
- **Dependability View** for hardware elements. This view is activated as sub-view of the **Deployment View**, by clicking the _Activate Dependability View_ button in the toolbar.
- **Dependability Analysis View**, a sub-view of the **Analysis View**, for the specificaiton of analysis objectives and metrics.

# Components

# Propagation Paths

# Modeling Redundancy

# Maintenance

# Metrics
