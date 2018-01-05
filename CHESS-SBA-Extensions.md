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

## Numerical Values

- Scientific notation is supported. So, for example, the number `0.000001` can be written as `1.0E-6`.
- Although we use some time-related attributes, unit of measurements are never specified in CHESS-SBA models. 
It is assumed that **the same unit of measurement is used across the model** for time-related quantities.
For example, if fault ocurrence rates are specified in _1/hours, then also propagation delays should be specified in _hours_.

## Probability Distributions

Time-related quantities, e.g., fault occurrence or delays, can be specified as probability distributions, using MARTE's Value Specification Language (VSL) syntax.

The following distributions are currently supported:
- _Exponential_, as `exp(lambda)` or `exponential(lambda)`.
- _Deterministic_, as `det(value)` or `deterministic(value)`
- _Uniform_, as `uni(a,b)` or `uniform(a,b)`
- _Normal_, as `norm(mean,var)` or `normal(mean,var)`
- _Gamma_, as `gam(alpha,beta)` or `gamma(alpha,beta)`
- _Weibull_, as `wei(alpha,beta)` or `weibull(alpha,beta)`

## Failure Modes

We use the dot notation to reference failure modes occurring on a specific port of a component/block. For example, `p1.omission` specifies the occurrence of the `omission` failure mode on port `p1`.

# Components

# Propagation Paths

# Modeling Redundancy

# Maintenance

# Metrics
