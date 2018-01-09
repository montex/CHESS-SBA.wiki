# The CHESS-SBA Workflow

The typical workflow for executing CHESS-SBA is as follows:

1. Define the functional architecture at system, software, and/or hardware levels.
1. Generate instances with the _CHESS Build Instances_ command
1. Annotate system, software, and/or hardware elements with dependability information.
1. _(optional)_ Annotate connections between components, including allocations, with dependability information.
1. _(optional)_ Define additional maintenance policies.
1. Define the metrics for the analysis.
1. _(optional)_ Set the value for [model parameters](#parametric-execution).
1. Run the analysis.

The analysis is enabled in the **Dependability Analysis View** only. To actually run it, enter such view, and select **CHESS / Analysis / Dependability / State-Based** from the menu.

![Running the CHESS-SBA analysis](images/run-the-analysis.png "Running the CHESS-SBA analysis")

After the analysis is completed, each resulting metric will be **back-annotated** in the `«StateBasedAnalysis»` stereotype itself, in the `measureEvaluationResult` attribute. 

![CHESS-SBA Backannotation](images/backannotation.png "CHESS-SBA Backannotation")

Please note that the actual evaluation of the model can take some time, depending on the size of the model and other factors. Evaluation speed and quality of results are heavily affected by [plugin configuration](#plugin-configuration). A progress bar dialog will be displayed as soon as the analysis begin.

# DEEM Server

Evaluation of the generated Stochastic Petri Nets model is performed with the DEEM Simulator. [DEEM](http://dcl.isti.cnr.it/DEEM) is a software package for model-based evaluation of Multiple Phased Systems (MPS), using analytical methods. The _DEEM Simulator_ is a discrete-event simulator for models using the DEEM format. 

For several reasons, including licensing issues, we do not release the simulator together with the CHESS-SBA plugin. The CHESS-SBA plugin uses a client/server approach: it connects to a DEEM Simulator server, sends the DEEM model to be evaluated, and waits for results to be transmitted back by the simulator. Using thiss approach also improve portability, as the DEEM Simulator would run on the Linux platform only.

![CHESS-SBA Plugin Architecture](images/plugin-architecture.png "CHESS-SBA Plugin Architecture")

# Parametric Execution










