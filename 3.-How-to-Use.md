# Overview

After all necessary packages have been successfully installed, the program will be initialized using the command:

`python application.py`

## Select an Instance
In total there are 44 instances of MaScLib (Manufacturing Scheduling Library), a set of problems to provide an industrial basis to test scheduling algorithms developed by ILOG (IBM). Instances with prefix STC have setup time and costs between jobs, and instances with the suffix "a" jobs don’t have penalty weights:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/select_instance.png" width="400">

### Detailed Information about the Selected Instance
For each selected instance, six Histograms are generated to indicate the complexity between the problems. A descriptive statistical analysis table is also generated:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/Instance_info.png" width="400">

A comparison of performance against other metaheuristics is also presented. The results of the proposed metaheuristic were obtained using the version developed in VBA in Microsoft Excel 32 bits, and run on an Intel i7 2.3 GHz quadcore with 8 Gb of memory. The results obtained were compared to those found by the 6 algorithms and a linear programming (PL) developed by Thevenin, Zufferey and Widmer (2015), implemented in C ++ and executed by these authors in an Intel i7 2.93 GHz quadcore with 8 GB of memory.

### Set the Parameters

The stopping criteria must be set choosing which solution should be destroyed at the beginning of each iteration as well as numbers of jobs to be destroyed.

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/setting_parameters.png" width="200">

### Results

After selecting the parameters and run the algorithm, the following results will be presented:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/results_1.png" width="200">

A table with more detailed values of the solution found is also available:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/results_spreadsheet.png" width="450">

All the historic solutions found during the runtime can be visualized through the following table:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/runtime_solutions.png" width="500">

A chart of solutions found by time will also be built:

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/runtime_chart.png" width="300">

At the end of the execution, a table containing all internal functions that compose the proposed algorithm is presented, informing the number of executions, total time, average time and percentage.

More detailed information of each function can be consulted with a double click over the names:
<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/algorithm_timer.png" width="400">