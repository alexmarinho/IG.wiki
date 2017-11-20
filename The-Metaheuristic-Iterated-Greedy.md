The Iterated Greedy metaheuristic proposed by Ruiz and Stützle has two phases working in an iterative way. In the phase of destruction, some tasks are eliminated from the current solution, obtaining a partial solution, and in the construction phase, the tasks are inserted in this partial solution until forming a new complete solution. Then the Algorithm goes into a loop until the stop criterion is satisfied. 

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/IG_ruiz_stutzle.png" width="500">

##### The Classic Iterated Greedy developed by Ruiz and Stutzle

## The Iterated Greedy Algorithm proposed
The following flowcharts illustrate the general structure of the proposed algorithm. The basic structure of the Iterated Greedy was expanded to solve problems of scheduling with rejection and tardiness penalty.

<img src="https://github.com/alexmarinho/IG/blob/master/images/ig.png" width="600">

#### The Iterated Greedy developed for MaScLib instances


### Destruction Phase
In this phase, the algorithm randomly selects performed jobs to be unperformed. The number of jobs to be selected can be a fixed or variable, defined by random values between a range or defined by a triangular statistical distribution, chosen by the user before the execution. After removing the jobs from the performed sequence, the algorithm will move the jobs to the right to be processed as soon as possible.

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/destruction_scheme.png" width="650">


The following flowchart illustrates the operation of this phase.
<img src="https://github.com/alexmarinho/IG/blob/master/images/destroy.png" width="650">

## Construction Phase
The construction phase is divided into two processes. The first one will try to insert all unperformed jobs in the performed jobs sequence. A second process can be executed after, with the objective of improving the solution looking for possibilities of swapping between the unperformed and performed jobs.

### Insert
The insert procedure tries to insert unperformed jobs in all possible positions inside the performed jobs sequence, inserting the job in the position that results in smaller costs. The following figure illustrates the operation of this procedure with a numerical example.

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/insert_scheme.png" width="400">

The following flowchart illustrates the operation of this procedure.

<img src="https://github.com/alexmarinho/IG/blob/master/images/insert.png" width="400">

### Swap
Initially, the algorithm will randomly choose an unperformed job, and then define whether is possible a performed job be swapped. The following figure illustrates the operation of this procedure with a numerical example.

<img src="https://github.com/alexmarinho/IG/blob/master/images/wiki/swap_scheme.png" width="400">

The following flowchart illustrates the operation of this procedure.

<img src="https://github.com/alexmarinho/IG/blob/master/images/swap.png" width="400">



## Acceptance and stopping criteria

After the construction phase, the algorithm can start a new iteration destroying the iterated solution or destroying the best solution found during the runtime. This acceptance criterion must be defined before the execution of the algorithm. Using the best solution during runtime can lead to a shorter execution time, however, in some cases, also lead to situations of stagnation of possibilities due to insufficient solution diversification. The algorithm is terminated if one of the stop criteria is satisfied, being them: the execution time exceeds the stipulated maximum time, or the algorithm obtains a solution with equal or lower result that defined before execution.