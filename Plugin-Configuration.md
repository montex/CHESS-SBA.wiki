CHESS-SBA has a set of configuration parameters, which can be set from a property page under the CHESS group. To access it select **Window / Preferences / CHESS / StateBased Preferences** from the menu.

# DEEM Server

One of the main parameters for the analysis execution is the location of the DEEM Simulator server.

|Parameter|Default|Description|
|---|---|---|
|DEEM Server Host|`rclserver.dsi.unifi.it`|Address of the DEEM Server.|
|DEEM Server Port|`5903`|Port on which the DEEM Simulator server is listening.|
|Connection Timeout|`60`|Timeout for the connection to the DEEM Server, specified in seconds.|

# Simulator Configuration

The DEEM Simulator can be tuned to improve the accuracy of its results or to speedup the evaluation of a particularly complex model. This is done by altering the _stopping conditions_ of the simulation, that is, the conditions under which the simulator will consider the computed metrics good enough.

|Parameter|Default|Description|
|---|---|---|
|Minimum Batches|`1000`|Minimum number of measure samples that the simulator will collect.|
|Maximum Batches|`1000000`|Maximum number of measure samples that the simulator will collect.|
|Confidence Interval (Relative)|`0.1`|Interval (relative to the measure's computed mean) in which the real value of the measure is likely to fall.|
|Confidence Level|`0.99`|Requested probability that the real value of the measure will fall in the given confidence interval.|
|Display Update Interval|`100`|Number of samples after which the display is updated. Bigger values reduce the overhead in displaying the progress, but increase the interval at which progress display is updated.|
|Measure update interval|`100`|Number of samples after which the measure is updated. Typically, this is set to the same value as _Display Update Interval_ above.|
|Simulation Seed|`6657`|Seed used to initialize the simulation. Different seeds yield different simulation paths.|

# Parametric Execution

CHESS-SBA supports the [parametric execution of the analysis](Running-the-Analysis#parametric-execution), i.e., with some numerical values that are read from an external file. The following attributes in the property page are used to configure this feature. 

|Parameter|Default|Description|
|---|---|---|
|Parametric: Parameters File|`parameters.txt`|The input file for parametric execution, where parameters are stored.|
|Parametric: Results File|`results.txt`|The output file for parametric execution, where results are stored.|
|Parametric: Interval|`60`|The interval between two subsequent periodic runs, if periodic execution is enabled.|
|Parametric: Periodic Runs|`false`|Whether periodic execution is enabled or not.||
