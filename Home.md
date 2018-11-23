# About CAP-Benchmarks

CAP-Benchmarks is a benchmark suite for performance and energy evaluation of low-power many-core processors. To compose the benchmark, seven algorithms are proposed, aiming to cover a wide
range of characteristics. Kernels follow five different parallel patterns::

* Divide and Conquer, which starts with a division of the problem into small subproblems solvable in parallel, ending in a merging of the subsolutions
into a result.

* Map where operations are mostly uniform and applied individually over elements of a data structure.

* MapReduce which combines Map and a consolidation of results in a Reduce procedure.

* Workpool where the algorithm can be divided into independent tasks and distributed among the execution units in a balanced way.

* Stencil in which a function can access an element in a collection and its neighbors, given by relative offsets. 
